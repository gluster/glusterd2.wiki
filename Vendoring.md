# Vendoring dependencies

GD2 makes use of the [Go 1.5 vendoring experiment](https://golang.org/s/go15vendor).
We use [glide](//github.com/Masterminds/glide) to perform the actual package vendoring.


## Glide requirements

GD2 requires at least glide-0.9 to vendor packages.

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
Never commit the `vendor/` directory.

## Removing vendored packages

Remove the package from `glide.yaml` and run `glide update`.

Commit both the updated `glide.yaml` and `glide.lock` files.
