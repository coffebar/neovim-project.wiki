Neovim project supports to save and restore data from other plugins, such as neo-tree.nvim expanded directories and buffers order in barbar.nvim.

It's possible to extend this list.

When you enable this option `vim.opt.sessionoptions:append("globals")`, [Neovim project](https://github.com/coffebar/neovim-project/) saves useful data in the built-in session mechanism. It handles conversion [from Lua table to string](https://github.com/coffebar/neovim-project/blob/68a31ba10d1071906ebc942838f008db800431c9/lua/neovim-project/utils/neo-tree.lua#L50C1-L87C4) and vice versa. 

For Neo-Tree we have a quite complex implementation to restore saved state, but for some other plugins it may be much simpler - like save variable before session save and put its value back after session restore.

Please open a ticket if you want to add support for some other plugin, I'll help.

If you want to create a PR for this, search for `neotree_opened_directories` in `lua/neovim-project/payload.lua` to get where you should add your plugin's data. Then please create a new file `lua/neovim-project/utils/PLUGIN-NAME.lua` and require it into `lua/neovim-project/payload.lua`. That PLUGIN-NAME module will implement `get_state_as_lua_string()` and `restore_state(data)` functions.