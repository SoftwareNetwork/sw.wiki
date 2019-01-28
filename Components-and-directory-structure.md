# Components

1. Support - small helper library.
1. Manager - does package managing: package paths, package ids, local databases, remote repository selector, package downloader etc.
1. Builder - controls executed commands, file timestamps, timestamp databases.
1. Driver.cpp - main program driver that implements high level build, solutions, targets representation, programs (compilers), source files, languages and generators.
1. Client - main executable.

## Directory structure

* doc - documentation
* include - some public headers; not well set up
* src - source code
* test - tests
* utils - all other misc. files: crosscompilation configs etc.
