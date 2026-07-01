# mdsemble

Search codebases with [semble](https://github.com/MinishLab/semble) and display results as readable, syntax-highlighted markdown in your terminal via [mdcat](https://github.com/BIRSAx2/mdcat).

## Install

Requires [uv](https://docs.astral.sh/uv/) and (optionally) [mdcat](https://github.com/BIRSAx2/mdcat) for tui output.

```sh
brew install uv mdcat
```

## Usage

Search a local directory or git repo:

```sh
./mdsemble "authentication middleware" ./my-project
./mdsemble "error handling" https://github.com/org/repo
```

Filter by content type and result count:

```sh
./mdsemble "config parsing" . --content code docs -k 10
```

Pipe JSON from `semble search`:

```sh
semble search ... | ./mdsemble
```

When stdout is a TTY and mdcat is available, output is rendered with syntax highlighting and formatting. Otherwise plain markdown is emitted, making it safe to redirect or pipe.
