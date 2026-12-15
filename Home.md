# Arqueo documentation

Everything about how Arqueo works, why it is built the way it is, and how to extend it.

## Start here

- [Philosophy](Philosophy) — what Arqueo is for, and the principles every decision follows.
- [Architecture](Architecture) — the hexagonal layout, the modules, how data flows, how the pieces are wired.

## Plugins

Arqueo can be extended without touching its code: a plugin is a JAR you drop in a folder and approve.

- [Plugins overview](Plugins) — what a plugin can add, how it is loaded, the lifecycle.
- [Getting started](Plugins-Getting-Started) — build, install and approve your first plugin.
- [Cookbook](Plugins-Cookbook) — copy-paste recipes for the common cases.
- [Examples](Plugins-Examples) — working plugins of the repository, with a guided tour.
- [API reference](Plugins-Api-Reference) — every type of the plugin contract.
- [Statement parsers](Plugins-Parsers) — support a bank or format Arqueo does not know yet.
- [Colour themes](Plugins-Themes) — a palette, and CSS to restyle anything (think Obsidian themes).
- [Actions and shortcuts](Plugins-Actions-And-Shortcuts) — add commands the user can bind to keys.
- [Views](Plugins-Views) — add screens to the main window and read data through the granted ports.
- [Testing and debugging](Plugins-Testing-And-Debugging) — test the logic, try it safely, read the log.
- [Troubleshooting](Plugins-Troubleshooting) — statuses, symptoms and frequent questions.
- [Publishing](Plugins-Publishing) — release a plugin people can trust.
- [Security and approval](Plugins-Security) — what the approval protects, and what it does not.

## Contributing to Arqueo itself

See [CONTRIBUTING.md](https://github.com/GerarC/arqueo/blob/main/CONTRIBUTING.md) for the ground rules (privacy, language, architecture) and the
[main README](https://github.com/GerarC/arqueo/blob/main/README.md) for building the project.

## About this documentation

These pages live in the `documentation/` folder of the repository and are the single source: a workflow
publishes them to the repository wiki on every change to `main`, so edit them here, never in the wiki.
Pages are plain Markdown with relative links; diagrams use Mermaid, which GitHub renders.
