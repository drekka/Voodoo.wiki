# Building

Build Voodoo is quite simple. The build and all of Voodoos dependencies are handled via the [Swift Package Manager (SPM)](https://www.swift.org/package-manager/) which makes it a relatively simple process.

## Xcode

If you are using Voodoo as a server in XCtests, just add it as a package dependency to you test targert.

## Command line

You probably already have them but if not, in order to build Voodoo you will need a Swift development environment and the [Git version control system](https://git-scm.com). The Swift development environment comes with [Xcode](https://apps.apple.com/au/app/xcode/id497799835) for Macs and via a [variety of install methods for other platforms](https://www.swift.org/download/) on the [Swift.org](https://www.swift.org) page.

Next you will need to check out the Voodoo source from this repository:

```bash
$ git clone https://github.com/drekka/Voodoo
```

The build itself could not be simpler:

```bash 
$ swift build --configuration release
```

This will download all of Voodoo's dependencies and then built Voodoo itself. The `--configuration` argument is not required, it's just telling Swift to do a release build of Voodoo rather than a developer's debug build.

When it's finished (it will take a few minutes) the `magic` command line program will be created in the `.build/release` directory. As it's fully self contained you can move it to wherever you like. `/usr/bin` for example.
