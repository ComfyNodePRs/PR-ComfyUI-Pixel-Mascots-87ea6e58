# Contributing

This repository holds the finished extension, for everybody who installs it from a Git link. Its code is in the folder [`comfyui`](https://github.com/DumiFlex/pixel-mascots/tree/main/comfyui) of [pixel-mascots](https://github.com/DumiFlex/pixel-mascots), and so are [the issues](https://github.com/DumiFlex/pixel-mascots/issues). Changes to the extension go there.

What is changed here: `README.md` and `.github/`. Everything else is replaced by the next release.

- Branch off `dev`, open a pull request into `dev`, squash-merge it. Its title is a [Conventional Commit](https://www.conventionalcommits.org).
- `dev` goes into `main` with a merge commit, when the maintainer says so.
- A release comes from pixel-mascots: its workflow [comfyui-release.yml](https://github.com/DumiFlex/pixel-mascots/blob/main/.github/workflows/comfyui-release.yml) puts the new files and the tag on `main` and brings them to `dev`. There is no version to raise here.

The rest is as in [Branches and releases in DumiFlex repositories](https://github.com/DumiFlex/pixel-mascots/blob/main/docs/RELEASING.md).
