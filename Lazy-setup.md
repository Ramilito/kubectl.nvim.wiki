If you use [lazy.nvim](https://github.com/folke/lazy.nvim) as your package manager, your setup can look like this:

```lua
return {
  'Ramilito/kubectl.nvim',
  opts = {},
  cmd = { 'Kubectl', 'Kubectx', 'Kubens' },
  keys = {
    { '<leader>k', '<cmd>lua require("kubectl").toggle()<cr>' },
    { '<C-k>', '<Plug>(kubectl.kill)', ft = 'k8s_*' },
    { '7', '<Plug>(kubectl.view_nodes)', ft = 'k8s_*' },
    { '8', '<Plug>(kubectl.view_overview)', ft = 'k8s_*' },
    { '<C-t>', '<Plug>(kubectl.view_top)', ft = 'k8s_*' },
  },
}
```

This setup also sets up some keymaps:

- Open the `Kubectl.nvim` plugin with <kbd>\<Leader>k</kbd>
- Override the kill keymap (for pods and port-forwards) with <kbd>\<C-k></kbd>
- Set keymaps for views that don't have a default keymap (<kbd>7</kbd> for nodes view, <kbd>8</kbd> for overview, and <kbd>\<C-t></kbd> for top view)

You can change this configuration how you see fit.