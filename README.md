# ezcurl

A friendlier front end to `curl`, with an interactive mode.

`ezcurl` is a single bash script. It hides the flags you type on autopilot
(`-sSL`, `-H`, `-d`) behind short commands, pretty prints JSON, and summarises
HTML instead of dumping it into your terminal. Anything it does is shown as a
plain `curl` command by `ezcurl explain`, so the wrapper never hides what it is
sending.

```console
$ ezcurl status https://example.com
200

$ ezcurl json POST https://httpbin.org/post '{"a":1}'
{
  "json": {
    "a": 1
  }
}
```

## Requirements

- bash 4.4 or newer
- `curl`
- `jq` (optional, used to pretty print and colour JSON)

## Install

Copy the script somewhere on your `PATH` and make it executable:

```bash
install -m 755 ezcurl ~/.local/bin/ezcurl
```

Or link it, so edits take effect straight away:

```bash
ln -s "$PWD/ezcurl" ~/.local/bin/ezcurl
```

## Usage

```text
ezcurl <command> [arguments]   run a single command
ezcurl                         open the interactive shell
ezcurl <curl options>          pass everything straight to curl
```

### Commands

| Command | Does |
| --- | --- |
| `get <url>` | GET a URL, following redirects. JSON is pretty printed, plain text is printed, HTML and binary bodies are summarised. |
| `json [--raw] [method] <url> [data]` | JSON request with `Accept` and `Content-Type` set. Method defaults to GET, or POST when data is given. |
| `post <url> <data>` | Shorthand for `json POST`. |
| `headers <url>` | HEAD request, response headers only. |
| `status <url>` | Prints the status code and nothing else. Exits 0 for 2xx, 1 for anything else. |
| `save <url> [file]` | Download to the remote filename, or to the path you give. |
| `explain <curl args>` | Breaks a curl command line into its flags, one line each, and prints the equivalent `curl` command. |
| `shell` | Opens the interactive shell. |
| `help [command]` | Top level help, or help for one command. |
| `version` | Prints the version. |

### Examples

```bash
ezcurl headers example.com                 # HEAD, headers only
ezcurl status https://example.com && echo up
ezcurl get --raw https://example.com | head -40
ezcurl json GET https://api.example.com/me
ezcurl json PUT https://api.example.com/me @body.json
ezcurl explain -sSIL https://example.com
```

### Data arguments

`json` takes the body as a JSON string, `@file` to read one, or `-` to read
stdin:

```bash
echo '{"name":"bob"}' | ezcurl json POST https://api.example.com/people -
```

### Piping

When stdout is not a terminal, or you pass an output flag such as `-o` or `-w`,
`get` hands the request straight to `curl` with no formatting. `--raw` forces
the same behaviour on a terminal.

## Interactive mode

Running `ezcurl` with no arguments on a terminal opens a bash shell where the
commands above are available as bare words, a bare hostname is fetched over
HTTPS, and a URL typed on its own is fetched:

```console
$ ezcurl
ezcurl 2.0.0 interactive mode
  help   show the commands
  exit   leave the shell

ezcurl ~ example.com
```

History is kept in `$XDG_STATE_HOME/ezcurl/history` (by default
`~/.local/state/ezcurl/history`). The shell is a normal bash session with a
generated rcfile, so nothing in your own `.bashrc` is read.

## Colour

Colour follows your terminal, and can be controlled with the usual variables:

- `NO_COLOR` - set to any value to disable colour
- `EZCURL_COLOR` - `auto` (default), `always` or `never`

## Why

`curl` is fine, but most of the flags I type are muscle memory, and dumping a
whole HTML page into a terminal is rarely what I wanted. This gives me short
verbs, readable output, and a reminder of what the underlying `curl` call looks
like when I need it. If you want something more polished there is
[httpie](https://httpie.io/), [xh](https://github.com/ducaale/xh) and
[curlie](https://github.com/rs/curlie).

## Licence

MIT, see [LICENSE](LICENSE).
