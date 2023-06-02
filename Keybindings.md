Nvim:
Processing|Mode|Executing|Description|
----------|----|---------|-----------|
`,<Space>`|n|`:nohlsearch<CR>`|Clear finding elements|
`jk`|n|`<ESC>`|Entering in Normal mode|
`<C-[>`|n|`<C-w><Left>`|Switching to left side|
`<C-]>`|n|`<C-w><Right>`|Switching to right side|
`,rn`|n|`<cmd> lua vim.lsp.buf.rename()<CR>`|Rename elements|
`,tn`|n|`:tabnew<CR>`|Create new tab|
`,s`|n|`:%s/`|Launching substituting words|
`<C-b>`|n|`<C-^><CR>`|Switching between buffers|
`,bs`|n|`:buffers<CR>`|Showing NeoVim buffers|
`,bd`|n|`:%bd<CR>`|Deleting all NeoVim buffers|
`,bf`|n|`:bd `|Deleting defined NeoVim buffers|

***
LSP:
Processing|Mode|Executing|Description|
----------|----|---------|-----------|
`,e`|n|`<cmd>lua vim.diagnostic.open_float()`|Vim Diagnostic|
`<C-y>`|n|`<cmd>lua require('cmp').complete()<CR>`|LSP Complete|
`<C-e>`|n||Close preview LSP Complete|
`gd`|n|`<cmd>lua vim.lsp.buf.definition()<CR>`|LSP Definition|
`gD`|n|`<cmd>lua vim.lsp.buf.declaration()<CR>`|LSP Declaration|
`<S-k>`|n|`<cmd>lua vim.lsp.buf.hover()<CR>`|LSP Hover|
`<C-k>`|n|`<cmd>lua vim.lsp.buf.signature_help()<CR>`|LSP Signature help|
`,wa`|n|`<cmd>lua vim.lsp.buf.add_workspace_folder()<CR>`|Add workspace folder|
`,wr`|n|`<cmd>lua vim.lsp.buf.remove_workspace_folder()<CR>`|Remove workpace foler|
`,rn`|n|`<cmd>lua vim.lsp.buf.rename()<CR>`|Rename element|
`,ca`|n|`<cmd>lua vim.lsp.buf.code_action()<CR>`|LSP Code action|
`gr`|n|`<cmd>lua vim.lsp.buf.references()<CR>`|LSP References|
`,f`|n|`<cmd> lua vim.lsp.buf.format{ async = true }<CR>`|LSP Format code|


***
Git:
Processing|Mode|Executing|Description|
----------|----|---------|-----------|
`,g`|n|`:!git `|Launching git|
`,ga`|n|`:!git add `|Launching git add|
`,gcm`|n|`:!git commit `|Launching git comit|
`,gs`|n|`:!git status<CR>`|Showing git status|
`,gco`|n|`:!git checkout `|Launching git checkout|
`,gl`|n|`:!git log<CR>`|Showing git logs|
`,gp`|n|`:!git push<CR>`|Git pushing|
`,gb`|n|`:!git branch<CR>`|Showing git branch|
`,gm`|n|`:!git merge `|Launching git merge|
`,gg`|n|`<cmd>lua _lazygit_toggle()<CR>`|Launching lazygit|
`<S-b>`|n|`:Gitsigns blame_line<CR>`|Showing git commit info for currently line|
`<C-h>`|n|`:Gitsigns preview_hunk<CR>`|Preview git hunk|

***
Telescope:
Processing|Mode|Executing|Description|
----------|----|---------|-----------|
`ff`|n||Find files|
`fg`|n||Live grep|
`fb`|n||Showing buffers|
`fh`|n||Showing help tags|

***
Surround text:
Processing|Mode|Executing|Description|
----------|----|---------|-----------|
`yw"`|v|`c"<Esc>p`|Surround text with double quotes|
`yw'`|v|`c'<Esc>p`|Surround text with single quote|
`yw(`|v|`c(<Esc>p`|Surround text with brackets|
`yw<`|v|`c<<Esc>pa>`|Surround text with symbols greater and less|

***
Other:
Processing|Mode|Executing|Description|
----------|----|---------|-----------|
`<C-d>`|n||Select words with multicursor|
`,d`|n|`:Docstring<CR>`|Creating docstrings for function, class in Python file|
`<F8>`|n|`:TagberToggle<CR>`|Launching TagbarToggle|
`<C-\>`|n|`:ToggleTerm<CR>`|Launching terminal|
`gcc`|n||Commenting code|
`gc`|v||Commenting code|
`,hm`|n|`:lua require("harpoon.ui").toggle_quick_menu()`|Showing Harpoon menu|
`,ha`|n|`:lua require("harpoon.mark").add_file()`|Adding file to Harpoon menu|