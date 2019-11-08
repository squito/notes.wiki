Running list of the new things I'm learning in vim, so I've got a handy reference

# New Tricks

* tab basics

`gt` or `gT` for next or previous.  `:tabs` to list tabs

* with taboo plugin, use `:TabooRename [name]` to rename current tab BUT doesn't work in terminal mode

* sessions

save tabs etc. in a session.  `:mksession <file-name>`.  I've already setup `svim` alias for `nvim -S ~/basic-tab-session.vim`
`:mks! ~/basic-tab-session.vim` to update saved session.

* search for word under cursor with `<leader>*`
 
* rebuild ctags with `ectags -R -f ./.git/tags .` (from root dir of project)
* with custom mapping, rebuild with Ctrl-F12 
* search ctags w/ `Ctrl-[` or `Ctrl-O` with CtrlP plugin (plus custom remapping)
* more suggestions here https://andrew.stwrt.ca/posts/vim-ctags/ (I should try tagbar)

* Read command into buffer


```
:read ![cmd]
```

useful in combo with `:new`, `:vnew`, or `:tabnew`.  Eg., show git some commit in a buffer:

```
:new
:read !git show [sha]
```

(maybe this could be done better with fugitive plugin?)

* Git blame w/ Fugitive plugin `:Gblame`

(probably lots more I could do with this ...)

* File Browsing
    * Ctrl-x Ctrl-f (in insert mode) to expand filename
    * gf (goto file), maybe with "new tab" first
* navigation from output of files
    * use `:read ![cmd]` eg
```
>vim
:read !git status
Ctrl-w gf
```

* vim for managing merges
```
git merge [whatever]
git status > merge_status.txt
vim merge_status.txt

# go to merge conflict lines
# Ctrl-w gf to open file
# edit, save
# :!git add %
# close, back to merge conflict lines
```


* copy selection into clipboard
    * more ways here, but involve setup: https://stackoverflow.com/questions/677986/vim-copy-selection-to-os-x-clipboard
    * select whatever, then `:w !pbcopy`

* Quick Search w/ Ack
 
search in current dir

```
:Ack DAGScheduler
```

search in other dirs (can but multiple)

```
:Ack kinit ~/vimwiki ~/vimwiki_work_md ~/private-notes.wiki
```

TODO: shortcut version of the above

Then hit `?` to see help on the quickfix menu


TODO: quickfix vs. location-list?

TODO: ack with selection:
https://stackoverflow.com/q/40867576/1442961




* Run command and put output in new buffer https://superuser.com/questions/157987/pipe-output-of-shell-command-into-a-new-buffer-in-vim

```
:new | r ! <cmd>
```

eg., run `ag-wiki kinit`  (a local script i have defined which runs `ag` across my wikis)

```
:new | r ! ag-wiki kinit
```

TODO make a shortcut version of the above


# To Learn

* Sessions -- saving layouts & tabs
* GV for browsing git history / msgs / diffs
* ag (silver searcher) + some vim plugin
    *  Setup vim grep to use it, then output can be easily browsed
* setup a "make" command to run scalastyle on one file
* use :copen to open list of errors
    * need to figure out how to get things to put data into list of errors!
* Attila's dein setup
* snippets for expansion (eg. jira markdown links)
* Many snippet engines, maybe Ultisnips, see http://bazaar.launchpad.net/~sirver/ultisnips/trunk/view/head:/doc/UltiSnips.txt section 4.6



Vim Tutorials To Read
===================
Stuff I've come across in random places, *might* be good tutorials to give me a more wholistic background

https://vim.fandom.com/wiki/Mapping_keys_in_Vim_-_Tutorial_(Part_1)



Read this one, should be a good reference
https://www.freecodecamp.org/news/learn-linux-vim-basic-features-19134461ab85/


https://www.freecodecamp.org/news/a-guide-to-modern-web-development-with-neo-vim-333f7efbf8e2/

