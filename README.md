# A collection of `.gitignore` templates

This is GitHub’s collection of [`.gitignore`][man] file templates.
We use this list to populate the `.gitignore` template choosers available
in the GitHub.com interface when creating new repositories and files.

For more information about how `.gitignore` files work, and how to use them,
the following resources are a great place to start:

- The [Ignoring Files chapter][chapter] of the [Pro Git][progit] book.
- The [Ignoring Files article][help] on the GitHub Help site.
- The [gitignore(5)][man] manual page.

[man]: https://git-scm.com/docs/gitignore
[help]: https://help.github.com/articles/ignoring-files
[chapter]: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository#_ignoring
[progit]: https://git-scm.com/book

## Table of Contents

- [Setup / Usage](#setup--usage)
- [Folder structure](#folder-structure)
  - [Repository layout](#repository-layout)
- [Repository Map](#repository-map)
- [API Reference](#api-reference)
- [Deployment](#deployment)
- [What makes a good template?](#what-makes-a-good-template)
- [Contributing guidelines](#contributing-guidelines)
- [Versioned templates](#versioned-templates)
- [Specialized templates](#specialized-templates)
- [Contributing workflow](#contributing-workflow)
- [License](#license)

## Setup / Usage

This repository is a **static collection** of [`.gitignore`][man] templates —
there is **no build step, no runtime, and no installation**. You consume it by
**copying** the template you need into your own project; there is nothing here to
run or compile (Source: Submodule_01_Do_not_use_15Jun/README.md:1-5).

There are three common ways to use these templates:

1. **Let GitHub.com pick one for you.** When you create a new repository, GitHub
   offers a `.gitignore` template chooser that is populated from this collection;
   selecting a language or platform drops the matching template into your new
   repository automatically (Source: Submodule_01_Do_not_use_15Jun/README.md:3-5).
2. **Copy a root template into an existing project.** Grab one of the root-level
   language/technology templates — for example `Node.gitignore`,
   `Python.gitignore`, or `Java.gitignore` — and save it as your project's
   `.gitignore` (Source: Submodule_01_Do_not_use_15Jun/README.md:100-103). See the
   example below.
3. **Merge in `Global` and `community` templates.** Templates under
   [`Global`](./Global) are meant to be merged into your global ignore config (or
   your project template), while templates under [`community`](./community) are
   added to a project's `.gitignore` when you adopt that specific framework or
   tool (Source: Submodule_01_Do_not_use_15Jun/README.md:104-112).

For example, to use the root `Node.gitignore` template in your own project:

```sh
# Download the template to a DISTINCT filename (never straight onto an
# existing .gitignore). --fail: error out on HTTP errors instead of saving an
# error page; --location: follow redirects; --output: choose the output file.
curl --fail --location --output Node.gitignore \
  https://raw.githubusercontent.com/github/gitignore/main/Node.gitignore

# …or, if this repository is checked out locally, copy it to a distinct name:
cp path/to/gitignore/Node.gitignore ./Node.gitignore

# Adopt the download as-is ONLY if you have no .gitignore yet. The guard ensures
# an existing .gitignore is never overwritten:
if [ ! -e .gitignore ]; then
  mv Node.gitignore .gitignore
else
  echo ".gitignore already exists — review and merge selectively (see below)."
fi

# If you ALREADY have a .gitignore, do NOT append the whole template. Review the
# differences, then merge in only the entries you need — for example edit the
# download down to the wanted lines before appending that reviewed subset:
diff -u .gitignore Node.gitignore
$EDITOR Node.gitignore              # delete everything you do NOT want to add
cat Node.gitignore >> .gitignore    # append the reviewed subset, then dedupe by hand
```

> **Warning:** never write a downloaded template directly onto an existing
> `.gitignore` — download to a separate file and merge, so you never discard
> ignore rules your project already relies on.

> **Note:** the templates collection itself has no executable source code — no
> functions, classes, or scripts — that would require inline (code-level) API
> documentation (it does contain prose docs such as this README and
> `CONTRIBUTING.md`). The inline / code-level documentation for this project's
> _runnable_ code lives in the nested Node.js app — see the [Repository Map](#repository-map).

## Folder structure

We support a collection of templates, organized in this way:

- The root folder contains templates in common use, to help people get started
  with popular programming languages and technologies. These define a meaningful
  set of rules to help get started, and ensure you are not committing
  unimportant files into your repository.
- [`Global`](./Global) contains templates for various editors, tools and
  operating systems that can be used in different situations. It is recommended
  that you either [add these to your global template](https://docs.github.com/en/get-started/getting-started-with-git/ignoring-files#configuring-ignored-files-for-all-repositories-on-your-computer)
  or merge these rules into your project-specific templates if you want to use
  them permanently.
- [`community`](./community) contains specialized templates for other popular
  languages, tools, and projects that don't currently belong in the mainstream
  templates. These should be added to your project-specific templates when you
  decide to adopt the framework or tool.

### Repository layout

At a glance, the collection is organized into three tiers (this complements the
prose above — see [Folder structure](#folder-structure) for the full description):

```text
.                      # repository root — common, "evergreen" templates
├── Node.gitignore     #   e.g. language / technology templates in common use
├── Python.gitignore
├── Java.gitignore
├── …                  #   (many more root-level templates)
├── Global/            # editor / OS / tool templates (merge into your global config)
└── community/         # specialized / less-common framework & tool templates
```

- **Root** — common, evergreen language and technology templates
  (Source: Submodule_01_Do_not_use_15Jun/README.md:100-103).
- **[`Global`](./Global)** — globally useful templates for editors, tools, and
  operating systems (Source: Submodule_01_Do_not_use_15Jun/Global/README.md:1-4).
- **[`community`](./community)** — specialized templates adopted per project when
  you use the matching framework or tool
  (Source: Submodule_01_Do_not_use_15Jun/README.md:109-112).

## Repository Map

This repository does not stand alone — it is one link in a three-level chain of
nested Git submodules, and **every** repository in that chain is treated as a
first-class part of the project:

- **Parent — Python Koans.** This `.gitignore` templates collection is embedded
  as a Git submodule of the parent repository (Source: .gitmodules:1-3); that
  parent repository is **Python Koans**, a command-line tool for learning the
  Python language (Source: README.rst:1-3). A top-down README cross-link from
  the parent into this collection **is present** in the parent's `README.rst`,
  in its "Repository Map / Submodules" section (Source: README.rst:458-462).
- **This repository — `.gitignore` templates.** The static collection of
  templates you are reading now.
- **Nested child — Node.js/Express app.** This repository in turn **declares its
  own nested submodule**, `Submodule_02_Do_not_use_15Jun`, mounted at the path
  `Submodule_02_Do_not_use_15Jun`
  (Source: Submodule_01_Do_not_use_15Jun/.gitmodules:1-3). That nested submodule
  is the `nodejs-getting-started` sample application — a Node.js app built with
  Express (Source: Submodule_01_Do_not_use_15Jun/Submodule_02_Do_not_use_15Jun/package.json:2,4,13-15).

Continue _down_ the chain to the nested application's documentation:
**[Nested Node.js app — `Submodule_02_Do_not_use_15Jun`](./Submodule_02_Do_not_use_15Jun/README.md)**.

> **All submodules are in scope.** Despite the `Do_not_use` naming of the
> submodule directories, every submodule — this collection and the nested
> Node.js app alike — is documented and maintained as a first-class part of the
> project; the directory names exclude nothing.

```mermaid
graph TD
    P["Parent repo: Python Koans<br/>(command-line educational tool)"]
    S1["This repo:<br/>.gitignore templates collection"]
    S2["Nested: Submodule_02_Do_not_use_15Jun<br/>Node.js / Express app"]
    P -->|".gitmodules"| S1
    S1 -->|".gitmodules (nested)"| S2
    P -.->|"README link"| S1
    S1 -.->|"README link"| S2
```

> **Diagram sources.** Solid arrows are Git submodule links: parent → this repo
> (Source: .gitmodules:1-3) and this repo → the nested app
> (Source: Submodule_01_Do_not_use_15Jun/.gitmodules:1-3). Dashed arrows are
> README cross-links: this repo → the nested app **is present** (see the linked
> "Nested Node.js app" entry in the [Repository Map](#repository-map) above),
> and the parent → this repo link **is also present** in the parent's
> `README.rst` (Source: README.rst:458-462), shown as the matching dashed
> "README link" edge in the parent's own D-1 diagram (Source: README.rst:477).

## API Reference

_Not applicable._ This repository is a **static collection of `.gitignore`
templates** — it exposes no runtime, no HTTP endpoints, and no functions or
classes to document (Source: Submodule_01_Do_not_use_15Jun/README.md:1-5). For a
concrete API surface, see the API Reference of the nested Node.js/Express app in
[`Submodule_02_Do_not_use_15Jun`](./Submodule_02_Do_not_use_15Jun/README.md).

## Deployment

_Not applicable._ There is nothing to build or deploy here — templates are
consumed by copying them into your own project (see [Setup / Usage](#setup--usage))
(Source: Submodule_01_Do_not_use_15Jun/README.md:1-5). For a real deployment
walkthrough (Heroku Cedar/Fir), see the nested Node.js app's guide in
[`Submodule_02_Do_not_use_15Jun`](./Submodule_02_Do_not_use_15Jun/README.md).

## What makes a good template?

First and foremost, a template contribution must adhere to our
[Contributing Guidelines](CONTRIBUTING.md).

A template should contain a set of rules to help Git repositories work with a
specific programming language, framework, tool or environment.

If it's not possible to curate a small set of useful rules for this situation,
then the template is not a good fit for this collection.

If a template is mostly a list of files installed by a particular version of
some software (e.g. a PHP framework), it could live under the `community`
directory. See [versioned templates](#versioned-templates) for more details.

If you have a small set of rules, or want to support a technology that is not
widely in use, and still believe this will be helpful to others, please read the
section about [specialized templates](#specialized-templates) for more details.

Include details when opening a pull request if the template is important and visible. We
may not accept it immediately, but we can promote it to the root at a later date
based on interest.

Please also understand that we can’t list every tool that ever existed.
Our aim is to curate a collection of the _most common and helpful_ templates,
not to make sure we cover every project possible. If we choose not to
include your language, tool, or project, it’s not because it’s not awesome.

## Contributing guidelines

Please see our [Contributing Guidelines](CONTRIBUTING.md).

## Versioned templates

Some templates can change greatly between versions, and if you wish to contribute
to this repository we need to follow this specific flow:

- the template at the root should be the current supported version
- the template at the root should not have a version in the filename (i.e.
  "evergreen")
- previous versions of templates should live under `community/`
- previous versions of the template should embed the version in the filename,
  for readability

This helps ensure users get the latest version (because they'll use whatever is
at the root) but helps maintainers support older versions still in the wild.

## Specialized templates

If you have a template that you would like to contribute, but it isn't quite
mainstream, please consider adding this to the `community` directory under a
folder that best suits where it belongs.

The rules in your specialized template should be specific to the framework or
tool, and any additional templates should be mentioned in a comment in the
header of the template.

For example, this template might live at `community/DotNet/InforCRM.gitignore`:

```gitignore
# gitignore template for InforCRM (formerly SalesLogix)
# website: https://www.infor.com/product-summary/cx/infor-crm/
#
# Recommended: VisualStudio.gitignore

# Ignore model files that are auto-generated
ModelIndex.xml
ExportedFiles.xml

# Ignore deployment files
[Mm]odel/[Dd]eployment

# Force include portal SupportFiles
!Model/Portal/*/SupportFiles/[Bb]in/
!Model/Portal/PortalTemplates/*/SupportFiles/[Bb]in
```

## Contributing workflow

Here’s how we suggest you go about proposing a change to this project:

1. [Fork this project][fork] to your account.
2. [Create a branch][branch] for the change you intend to make.
3. Make your changes to your fork.
4. [Send a pull request][pr] from your fork’s branch to our `main` branch.

Using the web-based interface to make changes is fine too, and will help you
by automatically forking the project and prompting to send a pull request too.

[fork]: https://help.github.com/articles/fork-a-repo/
[branch]: https://help.github.com/articles/creating-and-deleting-branches-within-your-repository
[pr]: https://help.github.com/articles/using-pull-requests/

## License

[CC0-1.0](./LICENSE).

