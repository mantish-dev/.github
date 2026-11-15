# Mantish

**A semantic diff and code review tool.** Mantish labels every change in a pull request by what it
did to the code — moved, extracted, renamed, modified — and folds away the kinds you were never going
to read, so the changes worth thinking about stop hiding behind the ones that are not.

[Website](https://mantish.dev) · [Features](https://mantish.dev/features) ·
[Documentation](https://mantish.dev/docs) · [Changelog](https://mantish.dev/changelog) ·
[Join the waitlist](https://mantish.dev/signup)

## What it does

- **Names every change.** A moved method reads as moved, a renamed variable as a rename, an extracted
  function as an extraction — across files, not only inside one.
- **Mutes the noise.** Formatting, reordered imports and other mechanical edits are labelled and folded
  away. Every rule can be shown, muted, hidden or spotlighted, so your idea of noise wins over ours.
- **Groups identical changes.** The same edit made in many files is reviewed once.
- **Shows the structure.** A dependency diagram and the call flow of what the pull request touched.
- **Works where you review.** Pull requests on GitHub, GitLab, Bitbucket and Azure DevOps, and your own
  repository before you push.

## Semantic diff from the shell

`mantish diff` is the same engine with a command line in front of it:

```sh
mantish diff                       # the working tree, against HEAD
mantish diff Order.cs Order.new.cs # two files
mantish diff old/ new/             # two directories
mantish diff main...feature        # a branch, as a pull request would show it
```

[Mantish Diff documentation](https://mantish.dev/docs/diff/overview)

## Languages

Structural analysis — classes, methods, functions, and the move, extract and rename detection built on
them — for C#, TypeScript, JavaScript, Go, Python, Java, Kotlin, C / C++, Rust, Swift, PHP, Ruby,
Scala, Dart, Lua, GDScript, Shell, SQL, Terraform / HCL, CSS, JSON, YAML and Markdown. Every other file
still gets a line diff with word-level highlights.

## Where it runs

| Surface          | Status         |
| ---------------- | -------------- |
| Desktop app      | Beta           |
| Terminal client  | Alpha          |
| JetBrains plugin | In development |
| Claude Code mod  | In development |
| VS Code plugin   | Planned        |

One engine in all of them: the same classifier and the same rules.

## How it works

- **Your code stays on your machine.** Analysis runs locally in every surface. There is no upload step
  and no copy of your code on our side.
- **Deterministic.** Change types come from static analysis of the syntax tree, not from a model
  guessing. The same pair of files gets the same labels every time.
- **It does not review for you.** Mantish decides what deserves your attention; the approval is still
  yours.

Mantish is being tested ahead of its launch. [Join the waitlist](https://mantish.dev/signup) and you get
one email when it ships.

## In this organization

- [`playground`](https://github.com/mantish-dev/playground) — sample applications whose pull requests
  stay open on purpose, each showing how Mantish explains one kind of change.

## Contact

contact@mantish.dev · [mantish.dev/contact](https://mantish.dev/contact)
