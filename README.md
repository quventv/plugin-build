<p><img src="docs/assets/header.svg" alt="Television test card of the Quven Server plugin builds" width="100%"></p>

# Quven Server plugin builds

![.NET 11](https://img.shields.io/badge/.NET-11-512BD4?logo=dotnet&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/quventv/plugin-build)

This repository compiles the plugins that authors send to [Quven](https://quven.tv) for Quven Server. A build starts when a
version is sent from the developer area, and compiles the author's public repository at the commit named.

## What a run does

| Job | Work |
|---|---|
| `identify` | Reads the number GitHub gives the author's repository |
| `build` | Fetches the commit, checks the source, restores what `packages.lock.json` names and packs in a container without network |
| `attest` | Records, in a signed attestation, the repository, commit, folder, plugin and version that the package was built from |

A run keeps its files for 30 days. The attestation tells where a package comes from. Quven reads and signs each version
before a server installs it.

## Check a package

Download the `attested` artifact of a run, then ask GitHub what it was built from:

```
gh attestation verify example-tvmaze-1.0.0.zip --repo quventv/plugin-build --predicate-type https://quven.tv/plugin-build/v1 --format json --jq '.[0].verificationResult.statement.predicate'
```

```text
{"commit":"89dd42430fc6607af5322cdc7f8986b54c27b3cc","folder":"tvmaze","key":"example-tvmaze","protocol":"1","repository":"quventv/plugin-examples","repositoryId":"1512770241","submission":"999999999","version":"1.0.0"}
```

The attested file is the package as built, before Quven signs it.

## For authors

Start from the [examples and the project template](https://github.com/quventv/plugin-examples), and send your version from
the [developer area](https://accounts.quven.tv/account/developer) under the
[conditions for authors](https://quven.tv/legal/plugin-authors). Questions go to [quven.tv/support](https://quven.tv/support).

Quven Technologies S.R.L.
