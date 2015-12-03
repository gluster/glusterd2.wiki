> This guide is based on Heketi's development guide

# New to Go?
GlusterD-2.0 is written in Go and if you are new to the language, it is *highly* encouraged you take [A Tour of Go](http://tour.golang.org/welcome/1) and [Effective Go](https://golang.org/doc/effective_go.html).

# Development

## Workspace Setup

1. Fork the GlusterD-2.0 Github project
1. Download latest Go to your system. Atleast Go1.5 is required.
1. Setup your [GOPATH](http://www.g33knotes.org/2014/07/60-second-count-down-to-go.html) environment.
1. Type: `go get -d github.com/gluster/glusterd2`. This will just download the source and not build it.

Now you need to setup your repo where you will be pushing your changes into:

1. `git remote add github <<your forked github repo information>>`
1. `git fetch github`

For more information about working with Github and Go please visit [blog.campoy.cat](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html).

## Editors
Our favorite editor is Vim using the vim-go plugin, but there are many others.  Please see [Geekmonkey.org](http://geekmonkey.org/2012/09/comparison-of-ides-for-google-go/) for an introduction to Go editors.

## Building GlusterD-2.0
GlusterD-2.0 uses vendored packages and requires Go1.5 as we use GO15VENDOREXPERIMENT.

We use [glide](https://github.com/Masterminds/glide) to vendor packages.
To install glide and other requirements, run the `scripts/install-reqs.sh` script.

Before building GlusterD-2.0, the vendored packages need to be synced.
To sync the vendored packages, run `make vendor-update`.

To build GlusterD-2.0 run `make` or to install run `make install`.

## Workflow
Here is a guide on how to work on a new patch.  In this example, we will work on a patch called *hellopatch*:

1. `git checkout master`
1. `git pull`
1. `git checkout -b hellopatch`

Do your work here and commit.  Make sure to add unit tests to test your work. To run the unit tests, you can type `go test -v ./...` from the top of the tree. Once you are ready to push, you will type the following:

1. `git push github hellopatch`

## Creating A Pull Request 
When you are satisfied with your changes, you will then need to go to your repo in GitHub.com create a pull request for your branch. 

> NOTE: You will need to provide unit tests for your changes. 

Automated tests will be run on the pull request which will verify if it can be merged.