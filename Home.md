# Welcome to the atom-slime developer wiki!

This wiki is aimed at developers who want to get their hands dirty and modify `atom-slime`.

## How it works

Atom slime behaves very much like it's Emacs-based counterpart, whom this project is greatful for and has built upon. There are two main pieces:

1. A Lisp server, called a swank server, which opens a socket and accepts commands to run
2. Slime, which are the bindings, GUI, etc. in the text editor. This part connects, via the socket, to the swank server and issues appropriately commands, runs queries, etc. to make an interactive Lisp development experience.

In the `atom-slime` project, we use a completely stock, unmodified swank server. This package contains only Atom bindings that emulate the slime plugin for Emacs, allowing the Lisp process to be transparently used in Atom.

## Code Architecture

Being Atom, this plugin is written in Coffeescript (a language that compiles down into Javascript), with a bit of Javascript, CSS, and HTML here and there. The main package is in this repository. For the backend, there is another repository called [swank-client-js](https://github.com/sjlevine/swank-client-js) that implements a socket-based client to the swank server, for Javascript. `atom-slime` uses this heavily.

There are also a few other Atom packages that are important to the development experience, but aren't actually part of atom-slime:

- `language-lisp` - provides highlighting for Lisp code
- `lisp-paredit` - provides proper idiomatic Lisp indentation, as well as (optional) enforced parenthesis balancing

## How to do development

To do development, it'd help if you're familiar with web technologies (especially Javascript, what node.js is [i.e., Javascript outside a browser], Coffeescript (which is a pretty pre-processor that outputs Javascript), and possibly the Atom API.

To start develop with these packages:
1. Check out the packages for use with development mode, as [detailed here](https://github.com/atom/atom/blob/master/docs/contributing-to-packages.md). You should check out this `atom-slim` repository, as well 

or

2. A bit more complicated, but useful if you're going to be working on `swank-client-js`. Perform the above step to check out in development mode, but once done, go into the `atom-slime/node_modules/` folder, remove the version of `swank-client-js` in there, and symlink to your repository of `swank-client-js` on your computer.

Let me know if you have trouble with any of these instructions!