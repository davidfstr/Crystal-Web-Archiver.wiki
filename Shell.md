Crystal can be launched with an interactive Python shell. This allows you to perform advanced manipulations on a project manually, and to manipulate projects with automated scripts.

## Quickstart

Tell Crystal to open a shell by passing the `--shell` [CLI](Command%20Line%20Interface) option:

```console
$ crystal --shell
Crystal 2.1.0 (Python 3.14.2)
Type "help" for more information.
Variables "project" and "window" are available.
Use exit() or Ctrl-D (i.e. EOF) to exit.
>>> 
```

The graphical Open/Create Project dialog will still appear and you can use it to open a project.

After a project is opened, you can manipulate it in the shell with the `project` variable:

```python
>>> project
<crystal.model.Project object at 0x115a61bb0>
>>> help(project)  # display interactive help

>>> list(project.root_resources)
[RootResource('Home Page','https://xkcd.com/')]

>>> list(project.resource_groups)
[ResourceGroup('Comic','https://xkcd.com/#/')]

>>> len(project.resources)
16313
>>> list(project.resources)[0]
Resource('https://xkcd.com/')

>>> first_comic = project.get_resource('https://xkcd.com/1/')
>>> first_comic
Resource('https://xkcd.com/1/')

>>> list(first_comic.revisions())
[<ResourceRevision 14 for 'https://xkcd.com/1/'>]
>>> first_comic.default_revision()
<ResourceRevision 14 for 'https://xkcd.com/1/'>

>>> project.get_resource('https://xkcd.com/99/')
>>> # not in project
>>> from crystal.model import Resource
>>> some_comic = Resource(project, 'https://xkcd.com/99/')
>>> some_comic
Resource('https://xkcd.com/99/')

>>> list(some_comic.revisions())
[]
>>> some_comic.default_revision()
>>> # no default revision
>>> revision_future = some_comic.download()
>>> revision = revision_future.result()  # keep result() separate from download(); will deadlock otherwise
>>> revision
<ResourceRevision 18 for 'https://xkcd.com/99/'>
>>> import pprint
>>> pprint.pprint(revision.metadata)
{'headers': [['Connection', 'keep-alive'],
             ['Content-Length', '8297'],
             ['Server', 'nginx'],
             ['Content-Type', 'text/html; charset=UTF-8'],
             ['Last-Modified', 'Sat, 16 Jul 2022 01:52:42 GMT'],
             ['ETag', '"62d219ea-2069"'],
             ['Expires', 'Mon, 18 Jul 2022 15:18:54 GMT'],
             ['Cache-Control', 'max-age=300'],
             ['Via', '1.1 varnish, 1.1 varnish'],
             ['Accept-Ranges', 'bytes'],
             ['Date', 'Mon, 18 Jul 2022 15:13:54 GMT'],
             ['Age', '0'],
             ['X-Served-By', 'cache-dfw18663-DFW, cache-bfi-krnt7300049-BFI'],
             ['X-Cache', 'MISS, MISS'],
             ['X-Cache-Hits', '0, 0'],
             ['X-Timer', 'S1658157234.020196,VS0,VE58'],
             ['Vary', 'Accept-Encoding']],
 'http_version': 11,
 'reason_phrase': 'OK',
 'status_code': 200}
>>> with revision.open() as f:
...     body = f.read()
>>> body[:141]
b'<!DOCTYPE html>\n<html>\n<head>\n<link rel="stylesheet" type="text/css" href="/s/7d94e0.css" title="Default"/>\n<title>xkcd: Binary Heart</title>'
```

When you're done, exit the shell by pressing Ctrl-D (on macOS and Linux), Ctrl-Z and Return (on Windows), or by running the `exit()` command:

```python
>>> ^D
now waiting for main window to close...
```

## Headless Shell

You can also open a project directly with a headless shell:

```console
$ crystal --shell --headless MyDownloadedWebsite.crystalproj
Crystal 2.1.0 (Python 3.14.2)
Type "help" for more information.
Variables "project" and "window" are available.
Use exit() or Ctrl-D (i.e. EOF) to exit.
>>> 
```

No graphical dialogs or windows will be shown when Crystal is run as `--headless`.

The `project` variable can still be used to access the opened Project.

## Shell Features

### Multi-Line Editing, Copying and Pasting, Colors

Crystal's shell inherits most of the capabilities of [PyREPL from Python 3.13+](https://peps.python.org/pep-0762/), including:

- Multi-line Editing
    - Editing multi-line blocks provides automatic indentation using four spaces, which is consistent with PEP 8 recommendations. When a line ending with a colon is encountered, the following line is automatically indented utilizing the indentation pattern that is inferred from the first line that contains indentation. Lines are indented with four spaces, and tabs are converted into spaces.
- Copying and Pasting
    - In supported terminal emulators, bracketed pasting capability is discovered and used.
    - For terminal emulators that don’t support this mode, a dedicated paste mode is implemented to allow for easy insertion of multi-line code snippets without triggering immediate execution or indentation issues. Enter manual paste mode by hitting the F3 key. The prompt changes from `>>>` to `(paste)` where users can paste contents from their clipboard or manually type as desired. Once the content is ready, hitting F3 exits paste mode. Then, pressing Enter executes the block.
- Colors
    - Prompts are colored.
    - Typed code has syntax highlighting.
    - Colors can be disabled using the standard `NO_COLOR` environment variable, or forced by using the standard `FORCE_COLOR` environment variable. A Python-specific environment variable is also available called `PYTHON_COLORS`.

Users have the option to explicitly choose the old basic REPL by setting the environment variable `PYTHON_BASIC_REPL` to 1.

### AI Agent Assistance

Crystal's shell has special support for being controlled by AI coding agents like GitHub Copilot Agent and Claude Code. To signal to Crystal that it is being controlled by an AI agent, **configure/prompt your agent to set the `CRYSTAL_AI_AGENT=True` environment variable** when executing the `crystal` command.

When an AI agent is detected:
- UI changes are detected and printed automatically when caused by a command the agent ran
- Warnings are printed for common agent mistakes

There is additional special support for using [mako10k's mcp-shell-server](https://github.com/mako10k/mcp-shell-server) and its `terminal_operate` tool. Configure the MCP server to additionally set `CRYSTAL_MCP_SHELL_SERVER=True` to enable additional behaviors and warnings specific to this tool's limitations. In VS Code's `mcp.json`, use this configuration for mcp-shell-server:

```
"shell-server": {
    "type": "stdio",
    "command": "mcp-shell-server",
    "args": [],
    "env": {
        "CRYSTAL_AI_AGENT": "True",
        "CRYSTAL_MCP_SHELL_SERVER": "True"
    }
},
```

### $PYTHONSTARTUP

If you start Crystal with the PYTHONSTARTUP environment variable set to the filepath of a Python .py file, that file will be run in the shell when Crystal starts. That can be useful for automatically importing certain modules or defining certain variables.

For example, if the file `startup.py` exists in the current directory that looks like:

```python
# startup.py
from crystal.model import *
EXCLUDED_URLS = ['a', 'b', 'c']
```

And you start Crystal using:

```console
$ PYTHONSTARTUP=startup.py crystal --shell
```

You can access items imported from `crystal.model` and the `EXCLUDED_URLS` variable defined by `startup.py`:

```python
>>> Resource
<class 'crystal.model.Resource'>
>>> EXCLUDED_URLS
['a', 'b', 'c']
>>>
```

### Async Support

Crystal's shell supports top-level `await` expressions that use Crystal's internal awaitable testing utilities in the `crystal.tests.util` package. Example:

```python
from crystal.tests.util.wait import wait_for

await wait_for(lambda: len(T['cr-task-tree'].Tree.Children) == 0)
```

Awaitables that rely on the `asyncio` event loop are NOT supported.

## Shell API

There is no officially supported API on the shell at the moment. If you want to write automated scripts that run in the shell, avoid using methods/attributes whose name starts with an underscore (`_`) because those methods/attributes are private or unstable.
