I like vim a lot! I like it for 3 main reasons:
- It lets you move around quickly *and precisely*. I find it more cumbersome to move around in most GUI editors.
- It's composable. If you press `d` before *any* motion you can perform, it will delete that range instead of just moving the cursor. Many of the actions compose like this.
- It's on the command line. This means I can launch vim from scripts and such--but more importantly it means I can run shell commands from vim. I have all sorts of keybindings that run tests, build files, or refresh the browser right from vim. The instant feedback it gives me is awesome.

## Cheat-sheets
Here are some things I have to look up all the time

## Regex
### Non-greedy matching
In `"value": "hello"`, `".*e.*"` would match the whole string, because it prefers a longer match (it will prefer the e in hello to the one in value). Use `\{-}` instead of `*` for non-greedy match.

So, `".\{-}e.\{-}"` would match `"value"` instead of the whole string.

### Capture groups in replacements
Use escaped parentheses to create a backreference, and `\2` in replacements to drop in a backreference.
So, `:s/"\(.\{-}\)":/\1:/` would replace `"value":` with `value:`

### Word boundaries
- Beginning of a word: `\<`
- End of a word: `\>`

### Useful one-liners
- JSON -> single quoted POJO: `:%s/"\(.\{-}\)":/\1:/g`


## Snippets
I use the awesome [UltiSnips][ulti-snips] vim plugin. It lets you set up per-file-type tab-complete snippets with a pretty simple format. I use the following config:
```
" Snippets
let g:UltiSnipsExpandTrigger           = '<tab>'
let g:UltiSnipsJumpForwardTrigger      = '<tab>'
let g:UltiSnipsJumpBackwardTrigger     = '<s-tab>'
let g:UltiSnipsEditSplit               = 'vertical'

nmap <leader>u :UltiSnipsEdit<cr>
```

Since my leader is comma, this means `,u` opens up the snippets for whatever current filetype I'm on.

I do find the more advanced snippet options pretty hard to remember. The full documentation is [here](https://github.com/SirVer/ultisnips/blob/master/doc/UltiSnips.txt), but these are the features I look up all the time:

### Default values for tabstops
```
${1:DEFAULT}
```

### Nested tabstops
```
${1:http://www.${2:example.com}}
```
So start typing to replace whole url, or hit tab to leave protocol and replace domain

### Snippet options ([full list][snippet-options])

Option | Meaning
--- | ---
b | Only trigger at the beginning of the line
i | Allow in-word expansion
m | Trim whitespace at end of line. Without this, empty lines will have indentation
A | Snippet will trigger automatically, without hitting tab

[snippet-options]: https://github.com/SirVer/ultisnips/blob/master/doc/UltiSnips.txt#L670
[ulti-snips]: https://github.com/SirVer/ultisnips