***NEW: We added Project Lombok as dependency to the project, so please configure
your IDE accordingly. Check out the
[Project Lombok section of this page](#Project-Lombok).***

This wiki page outlines the etiquette for making contributions to the project, including coding standards, style guides, and development tools used to enforce clean and well documented code for the `godzilla` project, as well as how to make PRs.

## Java

#### *For contributing to the Java parts of the codebase, please install SonarLint in your IDE*

The backend for the project uses Java Spring. There is one golden rule:

<p align=center>
  <h3>Write clean and easily understandeable code.</h3>
</p>

### [SonarLint](https://www.sonarlint.org/)

Other than the golden rule, code should ideally conform to the
[SonarSource Java static code analysis rules](https://rules.sonarsource.com/java).
These rules are implemented by the [SonarLint tool](https://www.sonarlint.org/),
which is a highly recommended IDE extension for working on Java (and many other
languages). Forcing your code to conform to SonarLint's rules will ensure that
you are always writing code backed by the most up-to-date coding practices. It
will make your code a lot cleaner and more correct.

### Indentation (4 spaces)

4 spaces is a pretty typical standard indentation for Java code, so let's stick to that.

### Style Guide

Other than the golden rule and using SonarLint, we will use as a general guide the
[*Google Java Style Guide*](https://google.github.io/styleguide/javaguide.html).
There isn't a strict enforcement of the rules in this style guide (the SonarLint
rules are more important), but we will refer to it from time to time for further
guidance.

## JavaScript

#### *For contributing to the JavaScript parts of the codebase, please install ESLint in your IDE*

The frontend for the project uses JavaScript. Once again the same golden rule
applies:

<p align=center>
  <h3>Write clean and easily understandeable code.</h3>
</p>

### [ESLint](https://eslint.org/)

ESLint is a linter for JavaScript. It is highly recommended to use ESLint with
your IDE for this project. The default config will do just fine - it will
enforce a sane JavaScript coding style.

### Indentation (2 spaces)

Because we are writing a lot of JSX (React markup-like syntax), there is a lot of nesting of elements. So in this case it is best to use 2-space tabs.

### Style Guide

Conforming to the golden rule as well as the ESLint rules will be more than
enough to ensure clean code. Still, as a reference style guide for JavaScript,
we may refer to the [Google JavaScript Style
Guide](https://google.github.io/styleguide/jsguide.html).

## Installing Linters

### VS Code

- Install the SonarLint extenstion:
  <https://www.sonarlint.org/vscode>
- Install the ESLint extension:
  <https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint>

### IntelliJ

- Install the SonarLint plugin:
  <https://www.sonarlint.org/intellij>
- Configure your IDE for use with ESLint:
  <https://www.jetbrains.com/help/idea/eslint.html#ws_js_eslint_activate>

## Pull Requests

The project contains a pull request template
([`pull_request_template.md`](https://github.com/Serum-390/godzilla/blob/main/.github/pull_request_template.md)).
The template is not strictly enforced, contributors are free to author their PRs
in the most effective way possible. The template suggests to have at least 3 items in
your PR:

1. Description
    - A description of the changes made.
2. Link to work items (GitHub issues)
    - A hyperlink to the work item(s) addressed by the PR (GitHub will render `#<NUMBER>` as a hyperlink, e.g.: `#1` for referencing issue #1)
    - If the PR is meant to close an issue, use a closing keyword like so:

        ```markdown
        ## Related work items

        Closes #78
        Closes #90
        ```
3. Steps for reviewers to test your code.

## Project Lombok

We added Project Lombok as a dependency to the project. This library uses
annotations to automatically create various methods in some of our classes. For
example, Lombok can be used for automatically creating getters and setters for
classes.

Your IDE will complain that it cannot find these getters - but Lombok is well
supported in all IDEs through an extension:

### Lombok: vscode

Please install the Lombok Annotations Support for VS Code extension:
<https://marketplace.visualstudio.com/items?itemName=GabrielBB.vscode-lombok>

### Lombok: IntelliJ

Please install the plugin according to these instructions:
<https://projectlombok.org/setup/intellij>