# Welcome to the atom-slime developer wiki!

This wiki is aimed at developers who want to get their hands dirty and modify `atom-slime`.

## How it works

Atom slime behaves very much like it's Emacs-based counterpart, whom this project is greatful for and has built upon. There are two main pieces:

1. A Lisp server, called a swank server, which opens a socket and accepts commands to run
2. Slime, which are the bindings, GUI, etc. in the text editor. This part connects, via the socket, to the swank server and issues appropriately commands, runs queries, etc. to make an interactive Lisp development experience.

In the `atom-slime` project, we use a completely stock, unmodified swank server. This package contains only Atom bindings that emulate the slime plugin for Emacs, allowing the Lisp process to be transparently used in Atom.

## Code Architecture

Being Atom, this plugin is written in Coffeescript (a language that compiles down into Javascript), with a bit of Javascript, CSS, and HTML here and there. The main package is in this repository. For the backend, there is another repository called [swank-client-js](https://github.com/sjlevine/swank-client-js) that implements a socket-based client to the swank server, for Javascript. `atom-slime` uses this heavily.