# AppEndO Packages

Public packages for the [AppEndO](https://github.com/mirshahreza/AppEndO-Release) platform.

No package has been published here yet.

## What will be here

- `catalog.json`: the list of public packages, their versions, and the sha256 of every file
- `catalog.json.sig`: the publisher's signature of that list
- `packages/`: the built package ZIPs and their images

The source code of the packages is not in this repository.

## How it is used

An AppEndO server reads the catalog from here. In the panel, an administrator finds a package in **Marketplace**, reviews it, and installs or updates it. The server refuses a file that does not match the signed catalog.

These files are written by a release tool. Please do not edit them by hand: any change breaks the signature.
