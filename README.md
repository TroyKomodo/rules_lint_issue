# Strange issue with env vars

For some reason when running a via the eslint_aspect the binary invoked has no PATH or any other variables set.

This is a minimal repro case.

## Repro

```sh
git clone https://github.com/troykomodo/rules_lint_issue.git
cd rules_lint_issue

bazel test //:lint
```

This also uses a custom fork of rules_lint to fix a bug related to the eslint aspect always accessing the `deps` attr even if not set.

https://github.com/aspect-build/rules_lint/pull/614
