# What is a P5 archive entry handle?

[Overview](README.md) · [Capabilities](CAPABILITIES.md) · [Workflow and evidence](WORKFLOWS.md) · [API examples](P5_API_EXAMPLES.md)

Archiware P5 identifies an archived file or folder with an **ArchiveEntry handle**. A handle is the identifier used to read an archive entry, change supported entry metadata, add an entry to a restore selection, or refer to that entry in another P5 operation.

A handle commonly looks like this:

```text
Example-Archive#Lw==
│               │
│               └─ opaque entry identifier
└─ archive index/database name
```

The part before `#` identifies the archive index. The complete value is still an **opaque handle**: software should obtain it from P5 and preserve it exactly, rather than generate it by encoding a path or infer its meaning from the visible text.

Some P5 handles visibly contain Base64 text after `#`. That observation can be useful when explaining the format, but it is not a supported construction rule. The client, indexed path, index configuration, and P5 version remain the authority.

All hosts, paths, identifiers, and credentials in this guide are fictional or placeholders.

## Path, index path, and handle are different

These three values serve different purposes:

| Value | Example | Purpose |
| --- | --- | --- |
| Physical/source path | `/Users/example/Example_Project/Example_Clip.mov` | Identifies the file on a P5 client. |
| Archive index | `Example-Archive` | Selects the archive database to search. |
| ArchiveEntry handle | `Example-Archive#<opaque-identifier>` | Identifies the archived entry returned by P5. |

A path alone may not be enough because more than one client or archive index can contain the same path. Conversely, a handle is not a filesystem path and should not be used to open a local file.

## Obtain a handle with `nsdchat`

The P5 command-line syntax is:

```text
ArchiveEntry handle <client> <path> [<database>]
```

On a macOS or Linux P5 server, query the default archive index with:

```bash
/usr/local/aw/bin/nsdchat -c \
  ArchiveEntry handle localhost \
  '{/Users/example/Example_Project/Example_Clip.mov}'
```

To select a particular archive index, add its name as the last argument:

```bash
/usr/local/aw/bin/nsdchat -c \
  ArchiveEntry handle localhost \
  '{/Users/example/Example_Project/Example_Clip.mov}' \
  Example-Archive
```

The arguments mean:

- `localhost` is the P5 client on which the original path resides. It is not necessarily the hostname used to reach the P5 web service.
- The path is the absolute, platform-native source path. P5's command language uses braces to keep a path containing spaces together; single quotes keep those braces intact when invoking it from a shell.
- `Example-Archive` is the optional archive database. If it is omitted, P5 uses its standard default archive database.

A successful command returns the handle. According to the P5 CLI reference, an unsuccessful lookup returns an empty string. Check the entry's status before relying on other entry methods:

```bash
handle=$(
  /usr/local/aw/bin/nsdchat -c \
    ArchiveEntry handle localhost \
    '{/Users/example/Example_Project/Example_Clip.mov}' \
    Example-Archive
)

if [ -z "$handle" ]; then
  echo "P5 did not return an archive entry handle" >&2
  exit 1
fi

/usr/local/aw/bin/nsdchat -c ArchiveEntry "$handle" status
```

An `indexed` status means P5 found the entry in the archive index. An `unknown` status means it is not currently found there; subsequent entry queries will not return useful entry data.

## Obtain a handle with the REST API

The REST API can resolve a handle from the client, path, and optional archive database:

```bash
curl --fail-with-body --silent --show-error \
  --user '<username>:<password>' \
  --header 'Accept: application/json' \
  --header 'client: localhost' \
  --header 'database: Example-Archive' \
  --header 'path: /Users/example/Example_Project/Example_Clip.mov' \
  'https://p5.example.invalid:8000/rest/v1/archive/entries'
```

The request is:

```http
GET /rest/v1/archive/entries HTTP/1.1
Host: p5.example.invalid:8000
Authorization: Basic <base64-credentials>
Accept: application/json
client: localhost
database: Example-Archive
path: /Users/example/Example_Project/Example_Clip.mov
```

P5 returns an ArchiveEntry resource. Its `ID` is the handle to preserve:

```json
{
  "ID": "Example-Archive#<opaque-identifier>",
  "status": "indexed",
  "client": "localhost",
  "mtime": [1700000000],
  "btime": [1700000100],
  "size": [1048576],
  "volume": [1001]
}
```

The exact fields and array contents depend on the entry and P5 version. Treat a successful HTTP response and an `indexed` entry as lookup evidence; neither independently verifies the archived bytes.

If the `database` header is omitted, P5 uses its standard default archive database. Supply it when the entry belongs to a different index.

## Query an entry by handle with the REST API

After obtaining the handle, query the specific resource at:

```text
GET /rest/v1/archive/entries/{entryID}
```

Percent-encode the handle when it is inserted into a URL path. This is especially important for `#`: an unescaped `#` starts a URL fragment and is not sent to the server.

For example, the illustrative handle:

```text
Example-Archive#Lw==
```

becomes this URL path component:

```text
Example-Archive%23Lw%3D%3D
```

and can be queried with:

```bash
curl --fail-with-body --silent --show-error \
  --user '<username>:<password>' \
  --header 'Accept: application/json' \
  'https://p5.example.invalid:8000/rest/v1/archive/entries/Example-Archive%23Lw%3D%3D'
```

Encode the **entire handle as one URL path component**. Do not encode only the `#`, because an opaque identifier may contain other characters that are significant in a URL.

## Use a handle in a restore request

A restore selection accepts the exact handle returned by P5:

```http
POST /rest/v1/restore/restoreselections HTTP/1.1
Host: p5.example.invalid:8000
Authorization: Basic <base64-credentials>
Accept: application/json
Content-Type: application/json
client: localhost
relocate: /Volumes/Example_Restore
time: now

{
  "entries": [
    {
      "ID": "Example-Archive#<opaque-identifier>",
      "targetPath": "Example_Project/Example_Clip.mov"
    }
  ],
  "description": "Example restore selection"
}
```

Submitting a restore starts work; it does not prove completion. Preserve the returned job identifier, follow the job state and report, inspect the destination, and perform separate content verification where the workflow requires it.

## Preview the lookup in P5 Command Lab

[P5 Command Lab](https://github.com/macvfx/CommandLabP5) is an interactive macOS companion for demonstrating the CLI and REST forms in this guide. Its built-in **Is this file archived?** recipes construct either the `ArchiveEntry handle` command or the `GET /archive/entries` request from the same client, path, and optional archive index values.

The app also imports versioned JSON command packs. The included [P5 Read-only Comparisons pack](https://github.com/macvfx/CommandLabP5/blob/main/CommandPacks/P5-Read-Only-Comparisons.json) adds an `ArchiveEntry <handle> status` recipe for checking an exact opaque handle. Imported packs in P5 Command Lab 0.2 accept explicitly read-only commands only.

Previewing a command does not contact P5. Running it contacts only the configured server, and the result may contain operational paths, index names, volume identifiers, or handles. Keep credentials redacted and review exported transcripts before sharing them.

## Common mistakes

- **Constructing a handle manually.** Ask P5 to resolve it from the client, path, and archive index.
- **Using the wrong client.** The client identifies where the original path resided; it is not simply the REST server hostname.
- **Searching the wrong archive index.** Supply the database/index explicitly when it is not the standard default.
- **Using the current filesystem path after a move or rename.** P5 resolves the indexed archive path, which may differ from the file's current location.
- **Putting a raw `#` into a REST URL.** Percent-encode the complete handle as one URL path component.
- **Treating an accepted restore as completed or verified.** Follow the job and verify the result separately.
- **Logging credentials or full operational responses.** Keep secrets out of command history and redact responses before sharing them.

## Official Archiware references

- [P5 Command Line Interface](https://support.archiware.com/downloads/cli.pdf): see `ArchiveEntry`, especially the `handle` and `status` methods.
- [P5 REST API](https://www.archiware.com/blog/redoc/p5_rest_api/awp5api.html): see `ArchiveEntryNames`, `ArchiveEntryInfo`, and restore-selection resources.
- [Archiware manuals](https://www.archiware.com/manuals/): select documentation that matches the P5 version installed at the site.

The official documentation is the authority for the installed P5 version. This guide explains the integration pattern and does not replace Archiware's API contract.
