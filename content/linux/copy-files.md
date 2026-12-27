---
title: Copy files
tags:
  - cli
  - linux
  - windows
created: 2026-12-26, 16:19:50
modified: 2026-12-27, 23:39:02
---

# Copy files

How to copy files with command-line tools.

## Windows

- [[robocopy]]
## tar

`tar` and pipes can copy file system trees directly, preserving permissions.

```sh
tar cf - $src | tar xvf - -C $dst
```

## rsync

```sh
rsync -avh --info=progress2 sourcefolder/ destinationfolder/
```

> [!NOTE]
> Without a trailing slash on the source (`sourcefolder`), `rsync` copies the entire source directory, including its name, into the destination. The result is `destinationfolder/sourcefolder`.
>
> With a trailing slash on the source (`sourcefolder/`), `rsync` copies the innards (content of the `sourcefolder`), into the destination. The result is `destinationfolder/README.txt` if there is `sourcefolder/README.txt`.

## Copy a directory tree with exclusions

How to exclude some files/folders while copying a folder tree.

### tar

A filter file `.tarignore` excludes stuff similar to `.gitignore`.[^2][^3]

```sh
tar -c -X .tarignore -f - srcfolder | tar xvf - -C dstfolder
```

The syntax is similar to `.gitignore`:

```txt {filename=".tarignore"}
.DS_Store
.git
.gitignore
```

### rsync

Use `--exclude` flag in `rsync` to exclude certain folder(s). [^4]

```sh
rsync -avh --progress sourcefolder /destinationfolder --exclude thefoldertoexclude --exclude anotherfoldertoexclude
```

> [!WARNING]
> The excluded directory paths are relative to the *sourcefolder*.

## Copy files over SSH

[[ssh#Transfer files over SSH]]

[^2]: https://stackoverflow.com/questions/39514510/exclude-directories-from-tar-archive-with-a-tarignore-file
[^3]: https://www.gnu.org/software/tar/manual/html_node/exclude.html#index-exclude_002dignore
[^4]: https://stackoverflow.com/questions/4585929/how-to-use-cp-command-to-exclude-a-specific-directory
