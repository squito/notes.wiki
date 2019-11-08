
* Works with neovim

## Setup
    
* 
* multiple wikis:https://opensource.com/article/18/6/vimwiki-gitlab-notes 
  * (eg., my managerial notes vs company notes vs. totally public notes)
  * in `~/.vimrc` (or `~/.config/nvim/init.vim`, I guess)

```

let wiki_1 = {}
let wiki_1.path = '~/vimwiki_work/'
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
ag "$@" ~/vimwiki_work ~/vimwiki ~/private-notes.wiki
```
* Add vim's `ack` plugin, and configure it to use `ag`: https://github.com/mileszs/ack.vim
  * Use it like `:Ack DAGScheduler`

## Sharing

A couple options depending on your goals.  Do you want others to see nicely formatted pages?  Do you want to give them search?  Do they need to edit?

### Github Project wikis

You can push your wiki to the special github repo for each's projects wiki.  Its also a git repo, so can edit locally, push and now its nicely formatted.

Pros:
* Easy for team to see in browser
* Easy for team to clone for local searching
* Others can edit using github's online editor
* Basic online search from github

Cons:
* Gets really messy with lots of files
* No hierarchical org of files
* Diary pages clutter TOC

### Github pages

Github also lets you host static content at github pages.  There are a few ways to configure (see their docs), but basically you just push your changes,
and it auto-publishes.  Note that if you are using github enterprise, the [hosted location is a bit different](https://help.github.com/en/enterprise/2.14/user/articles/user-organization-and-project-pages).

Pros:
* Easy for team to see in browser
* Easy for team to clone for local searching
* Organize pages however you want.

Cons:
* No online editing
* No online searching
* For public github, seems you can't combine a special domain for personal page w/ general location for private page

### Self-hosting

You could serve the static content yourself (even straight from markdown).  You could even create a searchbar which ran `ag` to search the content.

Wouldn't it be nice if somebody built a tool like this?  until then ...


## Useful Articles
  * https://www.smoothterminal.com/articles/vimwiki 
  * https://gist.github.com/drkarl/4c503bccb62558dc85e8b1bc0f29e9cb
