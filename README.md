# netmapper-extension-sdk

The future toolkit for people who write extensions for
[NETMapper](https://github.com/NX1X/NETMapper). One repository will hold
three parts: the SDK, a template for new extensions, and examples.

> [!NOTE]
> **Status: planned, no code yet.** This repository holds the plan only.
> Everything here is a plan and can change.

## What it will be

- **SDK:** a library that helps an extension talk to NETMapper safely.
- **Template:** a starting point for a new extension, with a container
  build, a manifest and a release workflow.
- **Examples:** small working extensions that show how the parts fit.

An extension adds features and options to NETMapper Core. It never replaces
or changes a Core feature. Extensions from other authors run in their own
container, apart from Core. Extensions are free.

## When

A first draft is planned to come with **NETMapper 0.6.0**, together with a
preview of extensions that run in their own container. The extension
interface is planned to become stable in 1.1. [docs/PLAN.md](docs/PLAN.md)
has the scope, the phases and the open questions.

## Links

- NETMapper Core: <https://github.com/NX1X/NETMapper>
- Website: <https://netmapper.nx1xlab.dev>
- How extensions will work: <https://netmapper.nx1xlab.dev/extensions>
- Roadmap: <https://netmapper.nx1xlab.dev/roadmap>

## Questions and ideas

Issues are off in this repository. For questions and ideas, open an issue in
[NX1X/NETMapper](https://github.com/NX1X/NETMapper/issues).

## License

[Apache-2.0](LICENSE), for the SDK, the template and the examples. Authors
can choose their own license for the extensions they build with it.
NETMapper Core itself stays AGPL-3.0-only.
