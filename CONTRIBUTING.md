# Contributing

Thanks for helping improve the Plane module for AWS. Bug reports and feature requests go in
[Issues](https://github.com/makeplane/terraform-aws-plane/issues); security issues go through [SECURITY.md](SECURITY.md).

## Making a change

1. Branch from `main` and open a pull request. `main` takes squash merges only, after one approval from the code owners
   and passing CI.
2. Run the checks locally before pushing. They are the same as CI:
   - `terraform fmt -recursive`
   - `terraform init -backend=false` and `terraform validate`, in the root and in `examples/complete`
   - `terraform test` (mock providers, no cloud credentials needed)
   - `tflint --init --config "$PWD/.tflint.hcl"` once, then `tflint --recursive --config "$PWD/.tflint.hcl"`
   - `checkov -d . --config-file .checkov.yml`
   - `terraform-docs --config .terraform-docs.yml .` (v0.24.x, as in CI) to regenerate the README inputs and outputs

   `pre-commit run --all-files` runs most of them.
3. A new input goes in `variables.tf` and in `examples/complete` under the same name, with a description.
4. Give the pull request a clear title: it becomes a line in the release notes. A change that needs action on upgrade (a
   `moved` block, a manual step, a new required input) says so in the description.
5. Keep secrets out of code, tests and examples: the module reads them from the cloud's secret store.

## Releases

Versions follow semver. The `v*` tag is the release: the Terraform Registry publishes from it, and git sources pin it
with `?ref=v<version>`. Tags are never moved or deleted: a bad release is fixed with a new version.

To release, a repository admin runs the `release` workflow from `main` with the version (`0.1.0`, `0.1.0-rc.1`). It checks
CI on `main`'s head, then creates the tag and the GitHub Release, with notes generated from the merged pull requests. Add
any upgrade note to the release afterwards. Don't push `v*` tags by hand: they skip those checks.
