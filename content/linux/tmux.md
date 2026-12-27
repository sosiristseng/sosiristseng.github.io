---
title: tmux
tags:
  - cli
  - ssh
created: 2026-12-26, 16:19:51
modified: 2026-12-27, 23:38:40
---

# tmux

- [Arch Wiki: tmux](https://wiki.archlinux.org/title/Tmux)
- [Linux Handbook: tmux](https://linuxhandbook.com/courses/tmux/why-tmux/)

[tmux](https://github.com/tmux/tmux) is a terminal multiplexer: it enables a number of terminals to be created, accessed, and controlled from a single screen. tmux may be detached from a screen and continue running in the background, then later reattached. For example, it enables programs run uninterrupted via ssh since ssh connects the screen while the program run in the background.

## Setup

The configuration file is `~/.tmux.conf`:

```txt {filename="~/.tmux.conf"}
# Enable mouse scroll
set -g mouse
# Multicolor terminal
set -g default-terminal "screen-256color"
```

See also [Oh my tmux](https://github.com/gpakosz/.tmux), a versatile tmux configuration tool.

## SSH + tmux

To connect a remote tmux session via [[ssh]]:

```bash
ssh -t user@host tmux new -A -s ssh_tmux
```

Or log in and then run `tmux`.
