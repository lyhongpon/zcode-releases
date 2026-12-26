<img src="images/icon.svg" alt="" width="96">

# zcode

A terminal that opens files beside it. It is made for working next to an AI agent in the terminal: look at what the agent wrote, edit it, and run commands by hand, in one window.

This repository holds the downloads. zcode is in beta, and each version is on the [releases page](https://github.com/lyhongpon/zcode-releases/releases).

![zcode with a folder's files at the left, the terminal in the middle and a Python file open at the right](images/files-beside-terminal.png)

## Install

You need a Mac with Apple silicon (M1 or newer). There is no release for Intel Macs, Linux or Windows yet. Run this in Terminal:

```sh
curl -fsSL https://github.com/lyhongpon/zcode-releases/releases/latest/download/get.sh | sh
```

It checks the signature of the newest release and puts zcode in the `Applications` folder of your home folder (`~/Applications`). Open it from there.

Use this command rather than downloading the `.tar.gz` with a browser. The beta is not notarized by Apple, so macOS blocks a copy that came through a browser.

## First steps

zcode opens as a terminal with your own zsh or bash. Type these in it:

```sh
z notes.txt        # open a file on the right, or start a new one
z main.py:12       # open it at line 12
md README.md       # show a Markdown preview on the right
z --help           # all commands
```

Hold `⌘` and click a path in the terminal to open it too.

## What it does

### Shows Markdown as you write it

The preview follows the file as it changes on disk, for example while an agent writes it. One button switches between Edit and Preview.

![The terminal at the left and the preview of a README with a table at the right](images/markdown-preview.png)

### Puts two terminals side by side

Drag a terminal from the sidebar's list to the right panel. It keeps running when a file takes its place.

![Two terminals side by side, with the list of terminals in the sidebar](images/two-terminals.png)

### Finds files by name

`⌘P` searches the folder's files. Type `@` there to switch terminals, or `>` to run one of zcode's commands.

![The search box with two files that match "orb"](images/search.png)

### Shows you what you paste

Text from a web page can hold characters you do not see. zcode writes them out and asks before it pastes. Hidden characters in files and previews are written out as well.

![A question before a paste, which shows two hidden characters as U+200B](images/paste-question.png)

### And more

- **Web apps:** the button at the top right opens Gemini in the right panel. Add others in the settings by their `https://` address. Google may refuse to let you sign in there.
- **MCP servers:** the settings list, add, change and remove the servers Claude Code uses in every folder.
- **SSH for agents:** `z ssh` lets an agent work on a server that you added, with a key of its own that you unlock in zcode's window.
- **Command-line tools:** the sidebar lists the ones you installed. A click types one at the prompt without running it.
- **Agents can see what you see:** `z --status` tells an agent which file is open and what you selected.
- **Languages:** English and 中文.

## Keys

| | |
|---|---|
| Search files | `⌘P` |
| All commands | `⇧⌘P` |
| Sidebar on or off | `⌘B` |
| Right panel on or off | `⌘L` or `⌥⌘B` |
| Next terminal | `⌘T` |
| Switch between the terminal and the right panel | ``⌃` `` |
| Open, new, save, close file | `⌘O` `⌘N` `⌘S` `⌘W` |
| Markdown preview on or off | `⇧⌘V` |
| Settings | `⌘,` |

`⌘K ⌘S` lists every shortcut and lets you change them.

## Updates

zcode looks for a new release shortly after it starts and then every 6 hours. It checks the signature, and installs the update when you close zcode, or at once if you click Restart Now. You can turn this off in the settings, or look for an update yourself there with Check Now.

The version before is kept in `~/.config/zcode/previous`, in case a new one does not work for you.

## Safety

zcode opens no network port, and it takes only updates signed with its maker's key. It does not limit what your agent may do: an agent in the terminal can do what you can, so keep the agent's own permission prompts on.

## Remove

Close zcode, then delete `~/Applications/zcode.app`. Its settings are in `~/.config/zcode`; delete that folder as well if you do not want to keep them.

## Problems and ideas

[Open an issue](https://github.com/lyhongpon/zcode-releases/issues) and name your zcode version, which the settings show under Updates. Issues are public, so leave out passwords, keys and server names.

## License

Apache License 2.0. Parts are adapted from [RSCode](https://github.com/rokartur/rscode), a Rust port of Visual Studio Code. The license and notices are inside the app, in `Contents/Resources`.

<sub>The screenshots show a made-up project in a Linux test build of 0.1.0-beta.4. On a Mac the window has the usual three buttons at the top left, and the fonts differ.</sub>
