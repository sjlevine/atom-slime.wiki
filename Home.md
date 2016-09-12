# Welcome to the atom-slime developer wiki!

This wiki is aimed at developers who want to get their hands dirty and modify `atom-slime`.

## How it works

Atom slime behaves very much like it's Emacs-based counterpart, whom this project is grateful for and has built upon. There are two main pieces:

1. A Lisp server, called a swank server, which opens a socket and accepts commands to run
2. Slime, which are the bindings, GUI, etc. in the text editor. This part connects, via the socket, to the swank server and issues appropriately commands, runs queries, etc. to make an interactive Lisp development experience.

In the `atom-slime` project, we use a completely stock, unmodified swank server. This package contains only Atom bindings that emulate the slime plugin for Emacs, allowing the Lisp process to be transparently used in Atom.

## Code Architecture

Being Atom, this plugin is written in CoffeeScript (a language that compiles down into Javascript), with a bit of Javascript, CSS, and HTML here and there. The main package is in this repository. For the backend, there is another repository called [swank-client-js](https://github.com/sjlevine/swank-client-js) that implements a socket-based client to the swank server, for Javascript. `atom-slime` uses this heavily.

There are also a few other Atom packages that are important to the development experience, but aren't actually part of atom-slime:

- `language-lisp` - provides highlighting for Lisp code
- `lisp-paredit` - provides proper idiomatic Lisp indentation, as well as (optional) enforced parenthesis balancing

## How to do development

To do development, it'd help if you're familiar with web technologies (especially Javascript, what node.js is [i.e., Javascript outside a browser], CoffeeScript (which is a pretty pre-processor that outputs Javascript), and possibly the Atom API.

To start, develop with these packages:

- Check out the packages for use with development mode, as [detailed here](https://github.com/atom/atom/blob/master/docs/contributing-to-packages.md). You should check out this `atom-slime` repository, as well 

or

- A bit more complicated, but useful if you're going to be working on `swank-client-js`. Perform the above step to check out in development mode, but once done, go into the `atom-slime/node_modules/` folder, remove the version of `swank-client-js` in there, and symlink to your repository of `swank-client-js` on your computer.

### Adding a new feature to atom-slime

If you'd like to port a new feature to atom-slime that Emacs supports, but isn't in Atom yet, here are some instructions for doing so. For example, suppose you want to add "jump to method definition" (even though that's already implemented!).

First, you'll need to figure out the communication protocol that implements your function. To do so, I recommend installing my fork of slime that adds additional useful print outs:
https://github.com/sjlevine/slime

You should then run a swank server using the swank located in that fork, via something like
```
sbcl --load start-swank.lisp
```

Then, fire up Emacs, and run the command of interest a few times (ex., jump to a few method definitions). You'll see the terminal window where the swank server is running printing out everything it receives from slime, and sends back. That should hopefully help you devise the protocol.

**Note**: If you need to connect to an existing swank server from Emacs, run `M-x slime-connect` and follow the prompts.

Next, add appropriate functions to `swank-client-js` to implement the functionality. Feel free to take other methods as examples. Then, adding the corresponding functionality to `atom-slime`.

Another useful tip for `swank-client-js`: You may turn on similar debug messages, akin to what swank prints out, by uncommenting out the print outs around line 47 of `swank-client-js/lib/client.js`.


Let me know if you have trouble with any of these instructions!