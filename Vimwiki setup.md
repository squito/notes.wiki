
* Works with neovim

* use the wiki on a github repo -- its also a git repo, so can edit locally, push and now its nicely formatted
* multiple wikis:https://opensource.com/article/18/6/vimwiki-gitlab-notes 
  * (eg., my managerial notes vs company notes vs. totally public notes)
  * in `~/.vimrc` (or `~/.config/nvim/init.vim`, I guess)

```

let wiki_1 = {}
let wiki_1.path = '~/vimwiki_work_md/'
let wiki_1.syntax = 'markdown'
let wiki_1.ext = '.md'

let wiki_2 = {}
let wiki_2.path = '~/vimwiki/'
...
let g:vimwiki_list = [wiki_1, wiki_2, wiki_3]
let g:vimwiki_ext2syntax = {'.md': 'markdown', '.markdown': 'markdown', '.mdown': 'markdown'}
```

  * Then vimwiki commands can be prefixed w/ wiki number.  Eg. `2\ww` will open wiki 2 (as `\ww` opens the default vimwiki)
* Setup a util to run `ag` across all wikis (eg. name this `ag-wiki` and put it in `~/bin`):

```
ag "$@" ~/vimwiki_work_md ~/vimwiki ~/private-notes.wiki
```
* Add vim's `ack` plugin, and configure it to use `ag`: https://github.com/mileszs/ack.vim
  * Use it like `:Ack DAGScheduler`


* useful Articles
  * https://www.smoothterminal.com/articles/vimwiki 
  * https://gist.github.com/drkarl/4c503bccb62558dc85e8b1bc0f29e9cb
