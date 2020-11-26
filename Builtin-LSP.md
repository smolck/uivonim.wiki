## Configuration

Using [nvim_lspconfig](https://github.com/neovim/nvim-lspconfig) and the builtin LSP (requires neovim built from the latest master):

```lua
  -- Only want to do this config when Uivonim is in use, so do a check for that.
  if vim.g.uivonim == 1 then
    -- Get the override callbacks.
    local lsp_callbacks = require'uivonim.lsp'.callbacks

    nvim_lsp.texlab.setup {
      -- Pass in the callbacks to override the defaults with Uivonim's.
      handlers = lsp_callbacks;
      
      -- Can still use other options, like this on_attach function
      -- from nvim-lua/completion-nvim (recommended).
      on_attach = require('completion').on_attach
    }

    nvim_lsp.tsserver.setup {
      callbacks = lsp_callbacks;
    }

    -- Etc.
  end
```

Commands such as `:lua vim.lsp.buf.code_action()`, `:lua vim.lsp.buf.hover()`, or `:lua vim.lsp.buf.references()` then use Uivonim GUI elements rather than neovim floats or quickfix lists.

## Screenshots

### Signature Help

![signature help](https://github.com/smolck/uivonim/blob/master/screenshots/signature_help.png)

### Code actions

![code actions](https://github.com/smolck/uivonim/blob/master/screenshots/code_action.png)

### Hover

![hover](https://github.com/smolck/uivonim/blob/master/screenshots/hover.png)

### References

![references](https://github.com/smolck/uivonim/blob/master/screenshots/references.png)