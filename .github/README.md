> [!IMPORTANT]
> 🧊 **This project is archived and no longer developed or maintained by Target.** 🧊
>
> Target has discontinued public investment in Vela and is no longer accepting contributions here.
>
> As free, open-source software, you're welcome to fork and continue development independently. To avoid confusion with Target's internal fork, please rename and rebrand any fork before publishing it.
>
> Questions can be directed to `#vela` on the Gophers Slack workspace, which will remain available during the transition.
>
> The README as of the archival date is preserved unchanged below for historical reference.

# vela-secret

[![license](https://img.shields.io/crates/l/gl.svg)](../LICENSE)
[![GoDoc](https://godoc.org/github.com/go-vela/vela-secret?status.svg)](https://godoc.org/github.com/go-vela/vela-secret)
[![Go Report Card](https://goreportcard.com/badge/go-vela/vela-secret)](https://goreportcard.com/report/go-vela/vela-secret)
[![codecov](https://codecov.io/gh/go-vela/vela-secret/branch/main/graph/badge.svg)](https://codecov.io/gh/go-vela/vela-secret)

> Vela is in active development and is a pre-release product.
>
> Feel free to send us feedback at https://github.com/go-vela/community/issues/new.

Vela is a Pipeline Automation (CI/CD) framework built on [Linux container](https://linuxcontainers.org/) technology written in [Golang](https://golang.org/).

Vela uses a syntax similar to [Docker Compose](https://docs.docker.com/compose/) to define its configuration. This structure for repeated use, within the application, is called a pipeline and a single execution of a pipeline is referenced as a build.

## Documentation

For installation and usage, please [visit our docs](https://go-vela.github.io/docs).

## Compatibility

This plugin is currently pinned to `hashicorp/vault/api:1.16.0`. See [this issue](https://github.com/go-vela/community/issues/1065).

## Contributing

We are always welcome to new pull requests!

Please see our [contributing](CONTRIBUTING.md) documentation for further instructions.

## Support

We are always here to help!

Please see our [support](SUPPORT.md) documentation for further instructions.

## Copyright and License

```
Copyright 2020 Target Brands, Inc.
```

[Apache License, Version 2.0](../LICENSE)
