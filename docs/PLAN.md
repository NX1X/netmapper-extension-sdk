# Plan: the NETMapper extension SDK

This is a plan, not a promise. No code exists yet. The design, the phases
and the versions can change before and during the work.

## Scope

This repository will hold everything an extension author needs, in one
place:

| Part | Planned contents |
|---|---|
| `sdk/` | A Python library first. A TypeScript library may follow if authors ask for it. |
| `template/` | A starting point: a container build, a manifest, a settings schema and a release workflow. |
| `examples/` | Small working extensions, for example a read-only export of the inventory to another tool. |

The SDK will help with these tasks (planned):

- Call the NETMapper API with a typed client, limited to what extensions may
  use.
- Receive events from NETMapper and check their signature and timestamp.
- Check a manifest before you publish it.
- Load the extension's own settings from NETMapper.

## What an extension is

An extension adds features and options to NETMapper Core. Some rules hold
for every extension:

1. **Extensions only add.** They never replace or change a Core feature,
   such as a built-in scanner, sign-in or scan scheduling.
2. **Security stays in Core.** Sign-in, permissions, the audit log and
   encryption are part of Core. No extension takes their place.
3. **First-party extensions run in process.** Extensions from NX1X LAB run
   inside the NETMapper backend.
4. **Third-party extensions run out of process.** An extension from another
   author runs in its own container. It talks to Core only through the API.
5. **Extensions are free.**

## Design principles

1. **Least privilege.** Each extension gets its own identity and its own
   token. The token can do only what the admin approved at install.
2. **No internet by default.** An extension reaches only the hosts it
   declares and the admin approves.
3. **No passwords.** An extension cannot see switch or firewall passwords.
4. **Declared permissions.** A manifest file lists the scopes, events and
   hosts an extension needs. NETMapper shows them to the admin before
   install.
5. **Signed builds.** The template will sign each release image and attach
   an SBOM (a list of the software inside the image).
6. **Pinned versions.** An install pins one image digest. Updates never
   happen on their own.
7. **Core draws the UI.** In the first phase, an extension describes a
   settings form, a menu link or a status card. Core draws them. Extensions
   ship no JavaScript into the main app.

## Extension types, in order

| Type | What it does | Planned for |
|---|---|---|
| Event subscriber | Receives signed events, such as "scan finished" or "new device" | Preview in 0.6.0 |
| Read-only integration | Reads the inventory through the API and sends it to another tool | Preview in 0.6.0 |
| Alert channel through events | Adds a new place to send alerts | Preview in 0.6.0 |
| Settings, menu links and cards | Declared in the manifest, drawn by Core | Preview in 0.6.0 |
| Panels in a sandboxed frame | Richer UI, isolated from the main app | 1.1, only if authors need it |
| Write access | For example, tag devices or import them from another tool | 1.2 or later |
| Vendor scanner packs | New switch vendors as data: read-only commands plus parsing templates, run by Core | 1.2 or later |

Some parts are never open to third-party extensions: secrets providers,
scan scheduling, sign-in and code that runs inside the backend.

## Phases

| Phase | What | Planned for |
|---|---|---|
| 1. Extension interface | A versioned interface. The first-party extensions become separate modules, and an admin page can turn them on and off. | NETMapper 0.5.0 |
| 2. Preview and first SDK draft | Extensions in their own container, signed events, declared UI, install snippets for Docker Compose and Helm. This repository gets the SDK, the template and one first-party example. | NETMapper 0.6.0 |
| 3. Stable interface | The out-of-process interface becomes stable. The catalog opens. | NETMapper 1.1 |
| 4. Deeper types | Write access and vendor scanner packs | NETMapper 1.2 or later |

Before 1.1, the out-of-process interface is a **preview**. It can still
change, also after NETMapper 1.0.

## What users can expect

- Nothing to install yet. This repository has no code.
- The first draft comes with the 0.6.0 preview. Expect changes until 1.1.
- Contract tests will run the examples against the newest NETMapper Core and
  the last release.
- Each interface version will follow the NETMapper versioning rules. A
  breaking change gets a clear note in the changelog.

## Open questions

- The license for the SDK, the template and the examples. The plan favours
  Apache-2.0, so authors can choose their own license for their extensions.
  It is decided before the first code lands.
- Whether the API client is generated from the OpenAPI schema or written by
  hand.
- When a TypeScript library makes sense.
- Which egress proxy limits the hosts an extension can reach.
- Whether panels in a sandboxed frame are needed at all.
