## Toggle faults

If you want to be able to see only unhealthy pods, you can set a keymap like so:

```lua
local group = vim.api.nvim_create_augroup("kubectl_mappings", { clear = false })
vim.api.nvim_create_autocmd("FileType", {
  group = group,
  pattern = "k8s_*",
  callback = function(ev)
    local k = vim.keymap.set
    local opts =
        k("n", "Z", function()
          local state = require 'kubectl.state'
          local current = state.getFilter()
          local faults_filter = '!1/1,!2/2,!3/3,!4/4,!5/5,!6/6,!7/7,!Completed,!Terminating'
          if current == faults_filter then
            state.setFilter ''
            return
          end
          state.setFilter(faults_filter)
        end, { buffer = ev.buf, desc = "Toggle Faults" })
  end,
})
```

With this filter you would still see pods with 8 or more containers but it gives you a general idea of how you can customize and add your own filters