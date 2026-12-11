# Contributing

Thanks for helping. This guide applies to every sideroots repository that has none of its own.
Each project's README says how to build and test it.

- A bug fix or a small improvement: open a pull request.
- Anything larger, such as a new feature or a change in behavior: open an issue first, so the
  design can be agreed before you spend time on code.
- A security problem: report it privately, as [SECURITY.md](SECURITY.md) describes, never in a
  public issue.

## Proposing a change

1. Fork the repository and branch from `main`.
2. Make the change together with its tests, then run the project's tests and build, as its README
   describes.
3. Update the README when behavior or setup changes, and add a line to the project's changelog
   for anything a user will notice.
4. Open a pull request and fill in the template. CI builds and tests it on every platform the
   project supports.

Keep each pull request to one concern; two unrelated fixes are two pull requests.

## Code style

- Follow the style of the code around your change; each project's README lists anything special.
- Java: the release the project's README gives, without preview features, and nothing beyond the
  JDK and this organization's own libraries. Four-space indentation; code wraps at about 120
  columns, comments at about 100. `///` Markdown doc comments on anything another file calls,
  `//` for notes inside a method.
- Logic lives in the project's language. A shell script only finds paths and starts a program.
- Comments say why, in plain English, and leave the history to git.
- Name a constant when its value does not show its meaning, or when it is written twice. Braces
  on every `if`.
- A file copied from another project here, such as `tools/Requires.java`, is kept identical to
  its source. A fix goes to the source first, and the copy follows.

## Tests

Add a test for every change in behavior, and for every bug fix, so the bug cannot come back.
Cover the cases whose failure would go unnoticed: a limit, a fallback, malformed input. Pin the
clock and anything else that varies between runs. Then prove the test can fail: break the code or
the expectation once, see the test go red and undo the break. Test data is made up: no names of
real people, paths from your machine, tokens or data from real use.

## AI systems

You are welcome to use AI systems for your work here. An AI system cannot answer for what it
writes, so every change needs a person who does:

- A person submits it. The account an issue or a pull request comes from belongs to a person, and
  so does every name on a commit: its author, the name on its `Signed-off-by:` line and anyone
  else it credits. None of them is an AI system, a bot or an assistant, whatever it is called.
- That person has reviewed it. You have read every line, you understand it and you can explain it
  in review. A change nobody checked is declined, whoever or whatever wrote it.
- It reads like the rest of the project, with no generated boilerplate and no comments that only
  narrate the code.

## Commit messages

Write commit messages in the
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format:

```
<type>(<scope>): <summary>

<body: why the change was made, wrapped at 72 columns>

Signed-off-by: Your Name <you@example.com>
```

- **type**: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `style`, `build`, `ci` or `chore`.
- **scope**, optional: the part of the project touched.
- **summary**: imperative mood, lower case, no full stop. The whole first line is at most 72
  characters.

Every commit carries a `Signed-off-by:` line with the name and email you commit under;
`git commit -s` adds it. With it you certify what the
[Developer Certificate of Origin 1.1](https://developercertificate.org/) states: that you wrote the
change or otherwise have the right to submit it under the project's license, and that you
understand the contribution and your sign-off are public and kept on record.

## License

Your contribution is licensed under the same license as the repository you send it to. For a
code repository, that is the MIT License. There is no contributor license agreement to sign.
