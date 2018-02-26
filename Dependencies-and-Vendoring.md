# Vendoring dependencies

GD2 depends on (imports) various external Go packages. Using local copies of external dependencies to satisfy imports of those dependencies is often referred to as **vendoring**.

We use [dep](https://github.com/golang/dep) which is a tool for managing the [vendor directory](https://golang.org/cmd/go/#hdr-Vendor_Directories). Refer to [dep usage guide](https://golang.github.io/dep/docs/daily-dep.html)