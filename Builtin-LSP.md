## Screenshots (TODO)

## Configuration

Using [nvim_lspconfig](https://github.com/neovim/nvim-lspconfig):

```lua
  -- Only want to do this config when Uivonim is in use, so do a check for that.
  if vim.g.uivonim == 1 then
    -- Get the override callbacks.
    local lsp_callbacks = require'uivonim/lsp'.callbacks

    nvim_lsp.texlab.setup {
      -- Pass in the callbacks to override the defaults with Uivonim's.
      callbacks = lsp_callbacks;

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