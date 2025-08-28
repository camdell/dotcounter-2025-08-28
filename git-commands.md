# Git Commands

## init

sets up version control on the current folder/repository

```sh
git init .
```

## status

what is the current state of all changes in the folder/repository

```sh
git status
```

## add

adds the file to the staging area of our version control system
kind of like a confirmatory "if you make snapshot NOW, this is what will be included"

```sh
git add {files/folder}
```

## commit

create a snapshot with whatever is in the staging area

```sh
git commit -m 'message to your future self'
```

## diff

what are the changes between the most recent commit/snapshot and the current state of the files

```sh
git diff
```

## restore

restores the state of the file to the most recent snapshot

```sh
git restore {filename/folder}
```

## log

view metadata associate with all commit/snapshots over time

```sh
git log
```
