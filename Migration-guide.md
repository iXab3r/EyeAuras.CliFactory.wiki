# Migration guide

This page explains changes that need an action after upgrading AI CLI Factory.
It is written for both people and AI assistants. A migration here is a deliberate local task;
the CLI does not silently copy secrets from an old storage system.

## Windows: Credential Manager to DPAPI files

**Applies to:** existing Windows installations upgrading from **0.4.2 or earlier** to
**0.5.0 or later**. macOS and Linux keep their system keyring.

**First published DPAPI version: [0.5.0](https://github.com/iXab3r/EyeAuras.CliFactory/releases/tag/v0.5.0)**
for all three npm packages: `@eyeauras/cli-factory`, `@eyeauras/teamcity-cli` and
`@eyeauras/youtrack-cli`. The two CLIs depend on the matching Core version.
Development builds made before publication may still report `0.4.2`; use a published release
to establish this version boundary reliably.

### The five-year-old explanation

Your **profile** is an address card: it says which server to use and which local actions are allowed.
Your **token** is the key that lets the tool sign in.

Previously, Windows kept that key in Credential Manager. The new build keeps it in an encrypted
file next to the profile. Windows DPAPI encrypts it for your Windows user account.

The new tool looks in the new place. Your old key can still exist in the old place, but the
new tool does not automatically look there. That is why an upgrade can appear to log you out.
The server account itself has not changed.

### What stays, and what needs moving

| Item | What happens |
|---|---|
| Server URLs, named profiles and selected default | Kept |
| ReadOnly, Update and other local permissions | Kept |
| Login tokens | Sign in again, or explicitly copy them using a trusted local process |
| Saved auxiliary secrets, such as TeamCity input-secret aliases | Reimport or explicitly copy them too |
| Old Credential Manager entries | Left untouched |
| Declared browser sign-in state | Unchanged by this standalone-token storage change |

Profiles remain in `%APPDATA%\<cli-name>\profiles.json` when that file exists.
The virtual default profile may exist without a saved JSON file.
New secrets are ciphertext files in `%APPDATA%\<cli-name>\<profile>\secrets\`.
`%LOCALAPPDATA%`, the executable directory and the current working directory are not the
profile index location. Keep the same profile names and supported URL spelling.

### Easiest route: sign in again

1. Install the first DPAPI release of **both tools you use** (or a later published release):

   ```powershell
   npm install --global @eyeauras/youtrack-cli@0.5.0 @eyeauras/teamcity-cli@0.5.0
   ```

   npm installs the matching Core dependency automatically. For a local build,
   install its matching Core, TeamCity and YouTrack tarballs together so npm uses that Core.
   Check the resolved executable with `Get-Command youtrack-cli -All` or
   `Get-Command teamcity-cli -All`, then run its `--version`.
2. List existing profiles. Choose the name you already use:

   ```powershell
   youtrack-cli profile list --json
   teamcity-cli profile list --json
   ```

3. Sign in from an ordinary interactive terminal. In these examples, replace `work` with
   an existing profile name. Paste the token at the masked prompt:

   ```powershell
   youtrack-cli auth login --profile work
   teamcity-cli auth login --profile work
   ```

   Use `auth login --help` for the supported token source. Never put the token in a command
   argument, chat message, screenshot or plaintext profile file. Trusted automation can use
   the supported `--token-stdin` flow without printing the value.
4. Check the login from a terminal with network access:

   ```powershell
   youtrack-cli auth status --profile work --json
   teamcity-cli auth status --profile work --json
   ```

   `authenticated: true` means the saved credential was found and accepted by the configured
   server. Reimport any auxiliary secrets using their documented CLI commands, then verify
   the specific workflow that uses them.

Signing in again saves a token for the new store; it does not revoke the old server token.
Cleanup or revocation is a separate decision after verification.

### Keep the existing tokens: ask a trusted local AI assistant

This is useful when the tokens are still valid and you want to preserve auxiliary secrets too.
The transfer must run in a normal Windows user process that can read Credential Manager.
An AppContainer process may not see those old entries.

Copy this request to an assistant that can operate your local machine:

> Update my installed TeamCity and YouTrack CLIs to a verified DPAPI-enabled build. With my
> permission, copy the current credentials from only `ai-cli-factory:teamcity-cli` and
> `ai-cli-factory:youtrack-cli` in Windows Credential Manager into the new installed Core
> `PlatformSecretStore`. Preserve every known profile and secret name, including auxiliary
> aliases. Inspect the installed implementation and API first. Read and write values only
> in process memory; never print them or put them in argv, chat, logs, temporary plaintext
> files or Git. Stop on an unknown profile or a different existing destination value.
> Verify each destination value in memory, keep the source entries, and leave profile URLs,
> defaults and permission grants unchanged. Report only counts and verification results.
> Check local token visibility from sandbox separately from server validation with network
> access. Do not change the global sandbox policy. Do not add a migration fallback to the CLI.

For the assistant: credential identities are `service = ai-cli-factory:<cli-name>` and
`account = <exact-profile-name>:<secret-name>`. Discover known profiles from that CLI's actual
profile store; do not invent profiles from orphaned entries. Resolve the Core dependency from
each installed CLI and verify it exposes the new `PlatformSecretStore`. Core is ESM; use ESM
resolution/imports rather than CommonJS `require` for its import-only export.
Pass the current application's `AppArguments` to the store and let Core create the ciphertext.
Do not handcraft DPAPI files: Core binds the ciphertext to the application, profile and secret
identity. Make a small one-off local transfer, rather than adding old-store compatibility to
the production runtime. An interrupted transfer can be checked and resumed: matching destinations
are already done; differing destinations require investigation before any overwrite.

### If an agent still says it cannot sign in

Check these separately:

| Symptom | Check |
|---|---|
| Command not found | The global npm bin directory is on the **agent process** PATH; a running app may have an old PATH |
| Different profile or server | Same executable, same profile name and same AppData root |
| `authenticated: false` | No token is visible in the selected new store; check migration or sign in |
| `request.dns`, connection or TLS failure | Credentials may already be readable; active `auth status` also needs a working network |
| Encrypted-file/decryption error | Same Windows user, correct file access, and the original profile/secret identity |
| Python `yt.exe` reports a different login | It is a separate product; its profiles are unrelated to `youtrack-cli` |

In a network-restricted sandbox, reading the DPAPI token can succeed while active `auth status`
fails at DNS. Report those as separate results; a DNS error is not evidence that the token was lost.
For a full server check, use an authorized execution context with the required network access.

DPAPI normally ties these files to your Windows account and machine. Copying the encrypted
folder to another machine or user is not a portable login backup. If you lose access to the
old Windows account, sign in again or recover the token from its original trusted source.

## Before a later upgrade

Read that release's migration entry, identify the actual old and new builds, keep existing profile
configuration, and verify one named profile before updating the rest. Add future breaking changes
as separate entries on this page, with a release/build boundary and a simple verification command.
