Running list of the new things I'm learning in vim, so I've got a handy reference

# New Tricks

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



