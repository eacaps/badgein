# badgein — Design

Status: design only. No code exists yet. Items marked **(unverified)** have not
been tested against a real cloud account. v1 targets AWS only. The structure
leaves room for other providers.

## Purpose

Log in to cloud accounts and roles with a key and certificate you hold, in the
style of ssh keys for git. You present your badge (a certificate), and the
account lets you in with short-lived credentials.

Goals:
- No long-lived access keys or passwords, and no external identity provider.
- Short-lived credentials, with the account and role chosen by a profile name.
- A single-user setup that is a few commands, and a team setup that follows the
  same shape.
- A provider-neutral core, with AWS first and GCP and Azure possible later.

## Scope

In scope:
- Creating and locating a CA.
- Issuing and installing certificates.
- A provider layer that creates the cloud-side trust and roles and writes the
  local credential configuration. v1 ships the AWS provider.
- Checking the setup (`doctor`).

Out of scope (separate projects):
- Environment loading and SOPS secrets: `awsflo`.
- Least-privilege CDK bootstrap: `awscdk-lpb`.
- IAM Identity Center. It is an alternative for teams or many accounts, and the
  profile names are chosen so a move would not change callers.

## Architecture: core and providers

**Core (provider-neutral):**
- The identity: a key and certificate per user.
- The CA: creation and location, for the `local` issuer.
- The issuer: how a CSR becomes a certificate. `local` (an `openssl` CA that
  badgein manages) in v1. See [Real CAs](#real-cas-future).
- Groups, carried as OU entries in the certificate subject.
- The commands `install`, `doctor`, `join` and `approve`, which act on every
  target recorded in the repo.

**Provider (one module per cloud).** A provider supplies:
- `setup`: create the cloud-side trust and roles, and record the result.
- `pull`: re-read that result from the cloud into the repo's target file.
- How groups map to roles on that cloud.
- How credentials are written locally (for AWS, `credential_process` profiles).
- The provider's own `doctor` checks.
- Whether a CA and signing are needed at all (see "Other providers").

Some parts are AWS-specific on purpose: the Roles Anywhere trust anchor, the
`StringLike` OU patterns in trust policies, the CDK app, and the profile format.

## Why a CA (and not "register a public key")

On AWS, Roles Anywhere only accepts X.509 certificates signed by a CA that you
register as a trust anchor. It cannot register a bare public key the way
GitHub does. So the git-like flow has one extra step: someone holding the CA key
signs your public key. In the single-user case the same person does both and the
step collapses into one command.

AWS Private CA is not used. It costs about $400 per CA per month in
general-purpose mode, or $50 for short-lived mode (certificates valid up to 7
days). A self-managed CA registered with the `CERTIFICATE_BUNDLE` source type
costs nothing.

## Decisions

| Topic | Decision |
|-------|----------|
| Name | `badgein`. When checked: `badgein` and `badge-in` are free on npm, `badgein` is free on crates.io, PyPI and Homebrew, and no `badgein` binary is installed locally. GitHub has three repositories named `BadgeIn` or `badgein` (Keenan240, stevecohenfr, M3LTY0), all with 0 stars |
| Language and distribution | TypeScript CLI on npm, run with `npx badgein`. It shells out to `openssl` for key and certificate work, so it needs no crypto library |
| AWS side | A CDK app bundled with the tool |
| Target data | Committed to the project repo under `.badgein/` |
| Identity | One key and certificate per user, shared by all targets and providers |
| CA location | `--ca <dir>`, then `BADGEIN_CA`, then `~/.badgein/ca` |
| Issuer | `local` in v1. The issuer is pluggable so a real CA can replace it later (see Real CAs) |
| Authorization (AWS) | OU groups in the certificate, with the role-to-group map per account |
| Solo base case | `setup`, then `install` with no certificate argument |
| CA mismatch in `approve` | Hard error |
| v1 providers | AWS only |

## File layout

In the project (committed):

```
<project>/.badgein/
  targets/aws/<account-id>/target.json
```

In the user's home (never committed):

```
~/.badgein/
  ca/              admin only: ca.key (mode 600), ca.crt. Location is overridable
  identity/        key (mode 600) and cert, shared by every target
```

The tool finds `.badgein/` by walking up from the current directory, like git.
Outside a project it fails, unless `--dir` is given. Target data lives only in
the repo, so there is one source of truth.

### `target.json` (AWS)

Holds no secrets. Fields:

- provider (`aws`), app name, account id, alias, region
- trust anchor ARN
- Roles Anywhere profile ARN
- role ARNs
- role-to-group map (for example `deploy` requires `dev-deploy`)
- group attribute: the certificate field that carries groups (default `OU`)
- SHA-256 fingerprint of the CA certificate the trust anchor holds
- whether CRL checking is enabled on the trust anchor

It contains account IDs and ARNs. They are not credentials, and an attacker
still needs a certificate from your CA. In a public repo they do publish your
account structure, so keep the repo private or gitignore these files and use
`pull` if that matters to you. Treat changes to these files as
security-relevant in review, because a changed ARN or fingerprint could point
someone's profile somewhere unintended.

## CA location

Resolution order for every command that touches the CA:

1. `--ca <dir>`
2. `BADGEIN_CA`
3. `~/.badgein/ca`

What each command needs:
- `setup` needs only the public `ca.crt`. It also accepts `--ca-cert <file>`,
  because whoever sets up an account may not hold the CA key.
- `install` (solo mode), `approve` and renewal need `ca.key` to sign.

Keeping `ca.key` on removable storage and pointing `--ca` at it is the
intended way to protect it.

## Commands

Proposed syntax. The provider is an argument to the commands that talk to a
cloud (final form is an open item).

| Command | Who | Purpose |
|---------|-----|---------|
| `setup aws <account>` | Admin | Creates the CA if none exists, bootstraps CDK if needed, deploys the stack, writes `target.json` |
| `pull aws <account>` | Admin | Refreshes `target.json` from the stack outputs, using any profile that can read the stack |
| `install [cert]` | Anyone | See below |
| `doctor` | Anyone | Checks certificate expiry, local credential config and reachability, for every target in the repo |
| `join` | Team user | Creates a key and CSR |
| `approve <csr>` | Team admin | Signs the CSR, with the checks below |

### `install`

One command with two modes, chosen by its argument.

- `install <cert>`: the team case. Stores the certificate the admin returned,
  and writes the local credential configuration for every target in the repo.
- `install` with no argument: the solo case. Creates the key, signs it with
  the local CA, stores the certificate, and writes the credential
  configuration. The certificate carries every group from the repo's target
  files by default. `--groups` narrows it.

In both modes `install` first checks that the certificate chains to a CA whose
fingerprint is recorded in the repo's target files, and refuses to install a
certificate that does not. `doctor` repeats the same check. That keeps the check
working with a real CA, where there is no `approve` step.

If no certificate is given and no CA key can be found, it fails with a message
such as: "no certificate given and no CA found: ask your admin for a
certificate, or create a CA." Re-running `install` also renews, reusing the
existing key. `renew` may be an alias.

### `approve`

Signs a CSR and prints the certificate. It fails and signs nothing if:
1. The signing CA's fingerprint matches no target in `.badgein/targets/`.
2. A requested group is not required by any role in a target that trusts that
   CA (this catches typos).

The error names the mismatch and the CAs that the known targets trust. This
check applies only to the `local` issuer. For other issuers the equivalent
check runs in `install` and `doctor`.

### `pull` and the repo

`pull` reads CloudFormation stack outputs (`cloudformation:DescribeStacks`).
It lets an admin on a new machine rebuild `target.json`, and shows drift in the
role-to-group map. It does not help a brand-new user, who has no certificate
yet and so no cloud access. For them, cloning the repo supplies the target
files, so no invite file is needed.

## AWS provider

### Authorization model

- **Groups are OUs in the certificate subject** by default. A user may hold
  several, for example `/OU=dev-deploy/OU=prod-readonly/CN=eacaps-laptop`. The
  attribute is configurable per target (see Real CAs), because a real CA may
  not let the requester choose subject fields.
- **Each role requires one group per account**, recorded in that account's
  role-to-group map and passed to the CDK app as context. A suggested naming
  convention is `<stage>-<role>`. Groups are global strings, so the names must
  be agreed across accounts.
- **Roles Anywhere joins several OUs into one tag value** separated by `/`, in
  certificate order (`aws:PrincipalTag/x509Subject/OU = "dev-deploy/prod-readonly"`,
  per the AWS trust-model docs). A plain `StringEquals` would only match a
  certificate with a single OU. The CDK app generates `StringLike` patterns:

  ```ts
  const ouPatterns = (g: string) => [g, `${g}/*`, `*/${g}`, `*/${g}/*`];
  ```

  This matches the group as a whole element and not as a substring
  (`predeploy` does not match `deploy`). Group names must not contain `/`.
- **Every trust policy also requires `aws:SourceArn`** to equal the trust
  anchor's ARN. This prevents a confused-deputy problem and is always set.
- **The CN is for auditing only.** Roles Anywhere sets the session's source
  identity from the CN and the session name from the certificate serial, so
  CloudTrail shows which certificate did what.
- **There is no implicit access.** A certificate with no matching OU cannot
  assume any role, including read-only.

Default roles (configurable through the role-to-group map):
- `deploy`: may assume the CDK bootstrap roles (`cdk-hnb659fds-*`).
- `readonly`: may assume the CDK lookup role only (`cdk-hnb659fds-lookup-role-*`).
  **(unverified)** Whether this is enough for `cdk diff` has not been checked.
  Adjust once tried.

### The CDK app

`setup aws <account>` runs a CDK app that is bundled with the tool. It creates:
- A Roles Anywhere trust anchor (source type `CERTIFICATE_BUNDLE`) from `ca.crt`.
- A Roles Anywhere profile that lists the roles.
- The IAM roles, with trust policies as above and permission policies for the
  CDK roles.

The CDK app receives the CA certificate, the app name, the role-to-group map
and the region as context. It reads `ca.crt` only. It never sees any private
key.

Notes:
- Roles Anywhere resources are regional (their ARNs include the region).
- Each account and region must be CDK-bootstrapped first. `setup` should detect
  a missing bootstrap and run the standard one. That needs an admin credential
  and leaves a CloudFormation execution role with `AdministratorAccess`, the
  exposure `awscdk-lpb` is meant to narrow later.
- Roles Anywhere cannot create itself, so the first `setup` in an account uses
  an existing admin credential (`--profile`). After that, everything uses the
  certificate profiles.
- The stack emits outputs (trust anchor ARN, profile ARN, role ARNs, region,
  role-to-group map as compact JSON, CA fingerprint). `pull` reads them.
  CloudFormation limits output size, so keep the group map small.

### Profiles

One profile per account and role, named `<app>-<account-id>-<role>`
(for example `strandship-453783973744-deploy`). Each runs the Roles Anywhere
credential helper:

```ini
[profile strandship-453783973744-deploy]
credential_process = <helper> credential-process --certificate <cert> --private-key <key> --trust-anchor-arn <arn> --profile-arn <arn> --role-arn <arn>
region = us-east-1
```

The names match the profiles the strandship justfile already expects. Its
`login-*` recipes would become unnecessary, because these profiles need no
login step. Sessions last 15 minutes to 12 hours.

## Real CAs (future)

v1 uses a CA that badgein manages with `openssl`. A real CA (an HSM-backed
corporate CA, AWS Private CA, or a hosted PKI) fits the same flow, with these
differences. I have not tested any of this.

**What stays the same**
- `join` makes a key and CSR, and `install <cert>` stores whatever certificate
  the CA returns. The team flow already works this way, with the CA's own
  process in place of `approve`.
- `setup` needs only the trust material (`--ca-cert`). On AWS the trust anchor
  can be a root, an intermediate or an issuing CA, or it can reference an AWS
  Private CA by ARN (source type `AWS_ACM_PCA`) instead of an uploaded
  certificate.

**What a real CA gives you**
- **Key custody:** the CA key sits in an HSM or KMS, not on a laptop. This
  removes the "CA key is the crown jewel" limit.
- **Revocation:** Roles Anywhere supports CRLs, either imported or found
  automatically from the certificate's distribution points. It does not
  support OCSP. With CRLs on, a single certificate can be cut off and longer
  lifetimes become reasonable. Distribution points must be reachable over
  public HTTP or HTTPS, and a CRL can be at most 1 MB.
- **Automation:** CAs offer issuance APIs or enrollment protocols. AWS Private
  CA short-lived mode (certificates valid up to 7 days, $50 per CA per month)
  would need unattended renewal.

**Changes to make in the design**
1. **Pluggable issuer.** Separate "where the CA lives" from "how a CSR gets
   signed". Planned issuers: `local` (v1), `command` (run a user-supplied
   command that takes a CSR and returns a certificate, a generic escape
   hatch), and later specific ones such as ACM Private CA. I have not checked
   which enrollment protocols (ACME, SCEP, EST) suit client certificates, so
   the `command` issuer avoids committing to one.
2. **Configurable group attribute.** An enterprise CA usually decides the
   subject from policy, so the requester cannot add `OU` entries. The CA must
   be configured to emit them. Roles Anywhere also maps Issuer and SAN fields
   to tags, so each target records which attribute carries groups. SAN maps
   only the first value of each type, so it carries a single group.
3. **Chain checks move to `install` and `doctor`**, as described above.
4. **Intermediates.** If the trust anchor is not the certificate's immediate
   issuer, the credential helper needs the chain, through its `--intermediates`
   option.
5. **`setup` options** for enabling CRL checking on the trust anchor and for
   giving an ACM PCA ARN.

## Other providers (not designed yet)

What I know, from documentation summaries. I have not designed or tested either.

**Google Cloud: workload identity federation with X.509 certificates.** The
closest match to Roles Anywhere. You register a trust anchor and optional
intermediate CAs, and workloads present client certificates over mutual TLS to
get short-lived credentials
([docs](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-x509-certificates)).
Open: how groups would map (GCP uses attribute mappings, which I haven't
read), and how well it suits a person on a laptop.

**Azure (Microsoft Entra): service principal certificate credentials.** You
upload a public certificate to the app registration and sign in with the
matching private key using `az login --service-principal --certificate`.
Microsoft's docs show self-signed certificates working. This is the "register
your public key" model, so there is no CA and no `approve` step. The identity
is an application (service principal) with RBAC assignments, not a person. I also
recall Entra supporting certificate-based authentication for users, with CA
trust configured in the tenant, but have not verified that.

Consequences for the core:
- The CA and `approve` are needed for AWS and probably GCP, and not for Azure.
  The provider interface must say whether a provider needs signing.
- Groups may not be an OU concept everywhere. The core carries them as
  certificate attributes. How a provider turns them into access is the
  provider's business.

## Certificates

- EC P-256 keys.
- Default lifetime 30 days. Short lifetimes stand in for revocation. A longer
  lifetime is reasonable with a hardware key.
- Client certificate requirements (per the AWS docs): X.509v3, `Digital
  Signature` key usage, `CA:false`, SHA-256 or stronger signature.
- CA certificate requirements: `CA:true` and `Certificate Sign` key usage. The
  default CA lifetime is 10 years. After that date every certificate it issued
  stops working, and nothing warns you except a reminder you set up.
- `chmod 600` on every private key.

## Verified so far

On this machine's system `openssl` (LibreSSL 3.3.6), these ran successfully:
creating an EC CA with `-addext`, issuing a leaf certificate with an
`-extfile`, and a subject with three repeated `OU=` values. The leaf had
`CA:FALSE` and `Digital Signature`, the CA had `CA:TRUE` and `Certificate Sign`,
and `openssl verify` accepted the chain. So the commands work without OpenSSL 3.

Not verified: everything on the cloud side, the passphrase-protected `ca.key`
variant, the credential helper on macOS, the CDK app, and the `aws configure
set credential_process` profile writing.

## Known limits

- **No per-certificate removal and no revocation by default.** Trust policies
  match groups, not certificates, and revocation checking is off by default
  on a trust anchor. Short lifetimes stand in for both. Cutting someone off
  means waiting for expiry, enabling CRLs on the trust anchor, or replacing the
  CA. Issued sessions last until they expire (up to 12 hours).
- **Changing access means a new certificate** with different OUs.
- **The CA key is the crown jewel.** Anyone holding it can mint a certificate
  for any group. Protect it with a passphrase and `--ca` on removable storage.
  Losing it means a new CA and updating every trust anchor.
- **Solo case:** the CA key and your identity key are on the same machine, so a
  stolen laptop gives both. A passphrase on `ca.key` helps, since it is only
  prompted when issuing, roughly monthly.
- **The key is a file on disk** unless a hardware key is used (below).

## Prerequisites (AWS provider)

- Node.js (for `npx`).
- `openssl`.
- The Roles Anywhere credential helper (`aws_signing_helper`). The AWS docs
  say the macOS build is signed but not notarized, so macOS may block it the
  first time.
- An admin credential for the first `setup` in each account.

## Future work

- **Real CA issuers** (`command`, ACM Private CA), as described in Real CAs.
- **GCP and Azure providers**, once the provider interface is settled.
- **Hardware keys.** The AWS credential helper reads certificates and keys
  through PKCS#11 URIs, so a YubiKey (PIV) can hold the key. The profile would
  use something like `--certificate 'pkcs11:manufacturer=piv_II;id=%01'`. A
  single shared identity maps to a single slot. The helper README notes that PIV
  slots 9a and 9c also hold attestation certificates, so select the certificate
  by object label, or use the helper's `read-certificate-data` command to find
  the URI.
- **A `credential_process` wrapper** around the helper that prints a clear
  "certificate expired, run `install`" instead of the helper's raw error.
- **`awscdk-lpb`** to replace the standard bootstrap's `AdministratorAccess`
  execution role.
- **CRL support** on the trust anchor, for teams that need revocation.
- A `teardown` command.

## Open items

1. The exact command syntax for the provider argument (`setup aws <account>`
   versus `--provider aws`), and which defaults apply while only AWS exists.
2. The provider interface in detail, including whether a provider needs a CA
   and signing.
3. Whether the credential wrapper is in v1.
4. Whether hardware keys are in v1.
5. Default group names (`<stage>-<role>`?) and whether roles beyond `deploy`
   and `readonly` are supported in v1.
6. How AWS profiles are written: `aws configure set` or direct edits to
   `~/.aws/config`.
7. The CDK stack name convention, and how the tool runs the deploy: the `cdk`
   CLI through `npx`, or a programmatic toolkit.
8. Whether more than one CA per project is supported.
9. Whether to remind the user before the CA certificate expires.
10. What `doctor` checks, exactly.
11. Windows support.
12. Whether the `readonly` role is sufficient for `cdk diff` **(unverified)**.
13. How groups generalize beyond AWS.
14. The issuer interface: inputs, outputs, and how groups are requested from a
    CA that controls the subject.
15. The set of group attributes supported (`OU`, SAN URI or DNS, issuer-based).
16. Whether `install` should refuse, or only warn, when a certificate chains to
    an unrecorded CA.

## Prior art

- The Roles Anywhere credential helper and the AWS docs on trust anchors and
  trust policies.
- OpenSSH certificates ("SSH CA"), which has the same trust-the-CA model.
- `vireshsolanki/iam-roles-anywhere-automation` on GitHub, described as a free,
  KMS-backed CA for Roles Anywhere. I saw it in search results and have not
  reviewed it.
- No tool found that combines the ssh-key-like join, approve and install flow
  with per-account role and group setup.

## Relationship to other projects

- **awsflo** (`/Users/eacaps/workspace/awsflo`): an environment and secrets
  loader. It would use profiles that this tool creates. Its authentication
  section should shrink to a pointer to this project.
- **awscdk-lpb** (`/Users/eacaps/workspace/awscdk-lpb`): narrows the CDK
  bootstrap, and plugs into the AWS provider's `setup`.
- **strandship justfile:** already uses `<app>-<account-id>-<role>` profile
  names.
