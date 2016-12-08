# The Vim guide for the impatient

### What it is of ?

A simple, straightforward guide to understanding and configuring Vim to do routine jobs. Vim takes a bit of time to getting used to but is powerful once you are used to it.

### How to use this guide

I am writing this guide assuming that you have some knowledge of Vim. I am not a power Vim user either and I assume that this will help people who are like me, trying to get more productivity out of Vim and don't want to switch to Emacs.

I am presenting this guide in the form of concise recipes that you can use for various configurations/features.

Without much further ado, lets get started

#### Reload a file
```
normal mode
:edit
```

#### Remap the colon to semi-colon so that you don't have to do a Shift+semi-colon to start typing commands. By far, this is the most useful setting I have configured Vim with.
```:nnoremap ; :```

or in your ~/.vimrc

```set nnoremap ; :```

#### Case insensitive and omni directional search
```
set ignore case
set wrapscan
set incsearch
```