# Vendoring dependencies

GD2 depends on (imports) various external Go packages. Using local copies of external dependencies to satisfy imports of those dependencies is often referred to as **vendoring**.

We use [glide](https://github.com/Masterminds/glide) which is a tool for managing the [vendor directory](https://golang.org/cmd/go/#hdr-Vendor_Directories).

## Installing Glide

Run `scripts/install-reqs.sh` to install the correct version of glide. This will install glide into `$GOPATH/bin`.

## Installing vendored packages
After cloning the GD2 repo, to install the vendored packages, run `make vendor-update`.

## Vendoring new packages

Simply do, `glide get <package>`.

If you need to add a specific commit, tag, version of the package,
do `glide get <package>#<commit/tag/version>`

For example,
`glide get github.com/Sirupsen/logrus#v0.8.7`

Commit both the updated `glide.yaml` and `glide.lock` files.

**Never commit** the `vendor/` directory.

## Removing vendored packages

Remove the package from `glide.yaml` and run `glide update`.

Commit both the updated `glide.yaml` and `glide.lock` files.
