# Examples

Working plugins live in the [`plugins/`](https://github.com/GerarC/arqueo/blob/main/plugins/README.md) folder of the repository. They are built with the
project, tested, and use **invented data only**. They are separate from the application: nothing depends on them and
they never end up in the installer.

| Plugin                                       | Kinds                                  | Permissions     | Read it to learn                                                                                                  |
|----------------------------------------------|----------------------------------------|-----------------|-------------------------------------------------------------------------------------------------------------------|
| [`example`](https://github.com/GerarC/arqueo/blob/main/plugins/example)           | parser, theme (with CSS), action, view | `READ_ACCOUNTS` | how every kind fits in one entry class; a parser written against the contract, with tests; a bundled CSS resource |
| [`theme-forest`](https://github.com/GerarC/arqueo/blob/main/plugins/theme-forest) | theme                                  | none            | the smallest useful plugin: a palette                                                                             |
| [`year-gaps`](https://github.com/GerarC/arqueo/blob/main/plugins/year-gaps)       | view                                   | `READ_ACCOUNTS` | reading two ports and filling a view from a background thread                                                     |
| [`copy-date`](https://github.com/GerarC/arqueo/blob/main/plugins/copy-date)       | action                                 | none            | an action with a default shortcut that talks to the system clipboard                                              |

## Build and try one

```bash
./gradlew :plugins:theme-forest:jar
# plugins/theme-forest/build/libs/arqueo-theme-forest.jar
```

Copy the JAR into the [plugins folder](Plugins#where-plugins-live), approve it in *Settings → Plugins* (press *Look again* if Arqueo was already running).
To experiment without touching your real data, use a [test database](Plugins-Testing-And-Debugging#a-safe-place-to-try-it).

## A guided tour of `example`

- [`ExamplePlugin`](https://github.com/GerarC/arqueo/blob/main/plugins/example/src/main/java/io/github/gerarc/arqueo/example/ExamplePlugin.java): the entry
  point. One `register` that contributes one of everything.
- [
  `ExampleStatementParser`](https://github.com/GerarC/arqueo/blob/main/plugins/example/src/main/java/io/github/gerarc/arqueo/example/parser/ExampleStatementParser.java):
  recognises a made-up format by content and reports what it read with the position of every figure. It does not
  decide whether the statement reconciles: Arqueo checks that and rejects the import when it does not. This is the shape
  every parser should have, and it uses nothing but the contract.
- [
  `ExampleStatementParserTest`](https://github.com/GerarC/arqueo/blob/main/plugins/example/src/test/java/io/github/gerarc/arqueo/example/ExampleStatementParserTest.java):
  three focused tests on a tiny synthetic `DocumentText`: happy path with positions, a layout failure, `supports`.
- [`ExampleThemes`](https://github.com/GerarC/arqueo/blob/main/plugins/example/src/main/java/io/github/gerarc/arqueo/example/theme/ExampleThemes.java) and
  [`example-dusk.css`](https://github.com/GerarC/arqueo/blob/main/plugins/example/src/main/resources/example-dusk.css): a palette plus a stylesheet bundled
  in
  the JAR.
- [`ExampleActions`](https://github.com/GerarC/arqueo/blob/main/plugins/example/src/main/java/io/github/gerarc/arqueo/example/action/ExampleActions.java)
  and [`ExampleViews`](https://github.com/GerarC/arqueo/blob/main/plugins/example/src/main/java/io/github/gerarc/arqueo/example/view/ExampleViews.java).

## Next

[Cookbook](Plugins-Cookbook) for snippets, [Getting started](Plugins-Getting-Started) to make your own.
