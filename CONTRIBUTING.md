# Contributing

Thanks for helping. Bug fixes, clearer UI, tests and documentation are all welcome. By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

Open an issue first for anything large: a new feature, a new dependency or a new platform. Small fixes can go straight to a pull request.

## Workflow

1. Fork the repository and create a branch from `main`, for example `fix/search-crash`.
2. Make one focused change and add a test when behavior changes.
3. Run the project's checks. For Flutter projects:

   ```bash
   dart format lib test
   flutter analyze
   flutter test
   ```

   Other projects list their commands in the README.
4. Open a pull request. CI must pass before it is merged.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org), in the imperative:

```text
fix: keep the score hidden until the reveal
```

Common types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.

## Releases

Versions follow [Semantic Versioning](https://semver.org). Notable changes go in `CHANGELOG.md`.

## License

Your contribution is licensed under the license of the repository you send it to.
