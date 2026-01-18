Neovim + Flet Development Setup for Android (Termux)

This tutorial will guide you through setting up a complete development environment on Android using Termux for building web and mobile applications with Flet and editing code with Neovim.

What You'll Get:

· Neovim: A modern, extensible text editor for efficient coding
· Flet: A framework to build interactive web, desktop, and mobile apps in Python
· Python Virtual Environment: Isolated environment for your Flet projects
· Development Tools: Essential utilities for Python, Node.js, and Lua development

---
## 🚀 Quick Start

### Watch the tutorial first:
[![YouTube Thumbnail](https://img.youtube.com/vi/UMmvBoS6-U8/0.jpg)](https://youtu.be/UMmvBoS6-U8?si=CDQRz2PuLqSioBIP)

### Then follow these steps:

Step 1: Installation Commands

Run these commands in your Termux terminal:

```bash
# Install Node.js for JavaScript/TypeScript development
pkg install nodejs &&

# Install core development tools:
# - ruff: Python linter
# - python: Python interpreter
# - ripgrep: Fast file search
# - neovim: Modern Vim-based editor
# - fd: Alternative to find command
# - ruby, perl: Additional scripting languages
# - hererocks: LuaRocks installer
# - pynvim: Python client for Neovim
# - luarocks: Lua package manager
# - lua51: Lua 5.1 interpreter
# - coreutils, findutils: GNU core utilities
# - ssh: Secure Shell for remote access

# Install all packets 
pkg install ruff python ripgrep neovim fd ruby perl hererocks pynvim luarocks lua51 coreutils findutils ssh &&

# Install Python static type checker (for better code analysis)
npm install -g pyright &&

# Install Neovim Node.js client (for JavaScript/TypeScript support)
npm install -g neovim &&

# Install ssh and cmake
git clang make openssl-tool &&

# Install Python client for Neovim
pip install nvim &&

# Install Ruby client for Neovim
gem install neovim &&

# Create Neovim configuration directory
mkdir -p ~/.config/nvim &&

# Create initial Neovim configuration file
touch ~/.config/nvim/init.lua &&

# Create Python virtual environment (isolated environment for Flet projects)
python -m venv .venv &&

# Activate the virtual environment
source .venv/bin/activate &&

# Upgrade pip to latest version
pip install --upgrade pip &&

# Install all Python packages from requirements.txt WITHOUT automatic dependencies
# This ensures only explicitly listed packages are installed
pip install -r requeriments.txt --no-deps &&

# Confirm the virtual environment is active
echo "Virtual environment activated: $(which python)"
echo "You can now start developing with Flet and Neovim!"
```

---

Step 2: Create requeriments.txt File

Create this file in your Termux working directory:

```bash
nano requeriments.txt
```

Paste the following content and save (Ctrl+X, then Y, then Enter):

```txt
anyio==4.11.0
arrow==1.4.0
asyncio==4.0.0
binaryornot==0.4.4
certifi==2025.10.5
chardet==5.2.0
charset-normalizer==3.4.4
click==8.3.0
cookiecutter==2.6.0
fastapi==0.110.0
flet==0.28.3
flet-cli==0.28.3
flet-desktop==0.28.3
flet-web==0.28.3
greenlet==3.3.0
h11==0.16.0
hererocks==0.25.1
httpcore==1.0.9
httpx==0.28.1
idna==3.11
Jinja2==3.1.6
markdown-it-py==4.0.0
MarkupSafe==3.0.3
mdurl==0.1.2
msgpack==1.1.2
nodeenv==1.10.0
npm==0.1.1
oauthlib==3.3.1
optional-django==0.1.0
packaging==25.0
pydantic==1.10.24
Pygments==2.19.2
pynvim==0.6.0
pypng==0.20220715.0
pyright==1.1.407
python-dateutil==2.9.0.post0
python-slugify==8.0.4
PyYAML==6.0.3
qrcode==7.4.2
repath==0.9.0
requests==2.32.5
rich==14.2.0
setuptools==80.9.0
six==1.17.0
sniffio==1.3.1
starlette==0.36.3
text-unidecode==1.3
toml==0.10.2
typing_extensions==4.15.0
tzdata==2025.2
urllib3==2.5.0
uvicorn==0.38.0
watchdog==4.0.2
websockets==12.0
wheel==0.45.1
wsproto==1.3.2
```

---

Step 3: Running Your Flet Application

How to Run Flet Apps:

1. First, activate your virtual environment (if not already active):

```bash
source .venv/bin/activate
```

2. Create a simple Flet demo file:

```bash
nano demo_flet.py
```

Paste this basic Flet app:

```python
import flet as ft

def main(page: ft.Page):
    page.title = "Flet on Termux"
    page.vertical_alignment = ft.MainAxisAlignment.CENTER
    
    txt_number = ft.TextField(value="0", text_align=ft.TextAlign.RIGHT, width=100)
    
    def minus_click(e):
        txt_number.value = str(int(txt_number.value) - 1)
        page.update()
    
    def plus_click(e):
        txt_number.value = str(int(txt_number.value) + 1)
        page.update()
    
    page.add(
        ft.Row(
            [
                ft.IconButton(ft.icons.REMOVE, on_click=minus_click),
                txt_number,
                ft.IconButton(ft.icons.ADD, on_click=plus_click),
            ],
            alignment=ft.MainAxisAlignment.CENTER,
        )
    )

ft.app(target=main)
```

3. Run your Flet app with different options:

Option A: Web Mode (Access via Browser)

```bash
flet -w --host 0.0.0.0 --port 8080 demo_flet.py
```

· -w: Watch mode (auto-reload when files change)
· --host 0.0.0.0: Allow connections from any device on your network
· --port 8080: Use port 8080
· Access via: http://your-phone-ip:8080 from any device on the same WiFi

Option B: Mobile App (Flet Mobile App)

```bash
flet -w demo_flet.py
```

· Install Flet mobile app from Play Store
· The app will show a QR code or connection instructions
· Scan QR code with Flet app to view your app

Option C: Desktop Mode (Linux desktop on Termux)

```bash
flet -w --desktop demo_flet.py
```

· Requires Termux:X11 or similar X server setup
· Opens in a desktop window

4. To get your phone's IP address (for web access):

```bash
ifconfig | grep inet
```

Look for an address like 192.168.x.x or 10.x.x.x

---

Important Notes:

1. Virtual Environment Reactivation:

Every time you open a new Termux session, reactivate with:

```bash
source .venv/bin/activate
```

2. Create an alias (optional):

Add to ~/.bashrc:

```bash
alias fletdev="source .venv/bin/activate && echo 'Flet environment ready'"
```

3. Neovim Usage:

Start Neovim after installation:

```bash
nvim demo_flet.py
```

4. Troubleshooting:

· If flet command not found: Ensure virtual environment is active
· If port 8080 is busy: Change to another port (8000, 8001, etc.)
· If web page doesn't load: Check Termux firewall permissions or try different port

---

Quick Start Checklist:

1. ✅ Run Step 1 installation commands
2. ✅ Create requeriments.txt with Step 2 content
3. ✅ Activate environment: source .venv/bin/activate
4. ✅ Create demo_flet.py with sample code
5. ✅ Run: flet -w --host 0.0.0.0 --port 8080 demo_flet.py
6. ✅ Access from browser: http://your-phone-ip:8080

Your development environment is now ready for building web and mobile apps with Flet on Android!



🎨 Complete Neovim Configuration (init.lua)

Below is a professional, mobile-optimized Neovim configuration. Copy this entire content to ~/.config/nvim/init.lua:

```lua
-- =========================
-- 📌 Instrucciones previas
-- =========================

-- Clonar lazy.nvim (gestor de plugins)
-- git clone https://github.com/folke/lazy.nvim ~/.local/share/nvim/lazy/lazy.nvim

-- Instalar Node.js LTS (necesario para algunos LSP y plugins)
-- pkg install nodejs-lts

-- Instalar Pyright (LSP para Python)
-- npm install -g pyright

-- Instalar servidores LSP adicionales para Python
-- pip install python-lsp-server jedi-language-server
-- pip install ruff-lsp

-- =========================
-- Ejecutar estos comandos en la terminal antes de usar Neovim:
-- =========================

-- Cliente Neovim para Node.js
-- npm install -g neovim

-- Paquetes esenciales en Termux
-- pkg install ripgrep fd ruby perl neovim pynvim hererocks luarocks lua51 coreutils findutils

-- Cliente Ruby para Neovim
-- gem install neovim

-- Librería de expresiones regulares JS para Lua
-- luarocks install jsregexp

-- =========================
-- Dentro de Neovim:
-- =========================

-- Instalar parser de Treesitter para Python
-- :TSInstall python
-- (instala el parser de Treesitter para Python)

-- =========================
-- Instalación automática de lazy.nvim
-- =========================
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.loop.fs_stat(lazypath) then
    vim.fn.system({
        "git", "clone", "--filter=blob:none",
        "https://github.com/folke/lazy.nvim.git",
        "--branch=stable", lazypath,
    })
end
vim.opt.rtp:prepend(lazypath)

-- =========================
-- Opciones básicas
-- =========================
vim.opt.number = true
vim.opt.relativenumber = true
vim.opt.tabstop = 4
vim.opt.shiftwidth = 4
vim.opt.expandtab = true
vim.opt.wrap = false
vim.opt.ignorecase = true
vim.opt.smartcase = true
vim.opt.ttyfast = true
vim.opt.updatetime = 300
vim.opt.timeoutlen = 500
vim.opt.termguicolors = true
vim.opt.cursorline = true
vim.opt.signcolumn = "yes"
vim.opt.lazyredraw = false
-- Ajustar colores de variables builtin (incluye "self")
vim.api.nvim_set_hl(0, "TSVariableBuiltin", { fg = "#00FFFF", bold = true })

-- Desactivar netrw
vim.g.loaded_netrw = 1 
vim.g.loaded_netrwPlugin = 1

-- Guardar y formatear con Ruff al presionar Ctrl-s
vim.keymap.set({"n", "i", "v"}, "<C-s>", function()
  vim.cmd("stopinsert")
  vim.cmd("write")
  vim.cmd("silent !ruff check % --fix")
  vim.cmd("silent !ruff format %")
  vim.cmd("edit")
end, { noremap = true, silent = true })

-- ============================
-- Atajos estilo Sublime/VS Code
-- ============================
vim.g.mapleader = " "
vim.g.maplocalleader = " "

-- Mantener ":" nativo abajo
-- Usar <leader>: para abrir la paleta flotante
vim.keymap.set("n", "<leader>:", "<cmd>Telescope commands<cr>", { noremap = true, silent = true, desc = "Paleta de comandos flotante" })
vim.keymap.set("n", "<leader>x", ":!python %<cr>")
vim.keymap.set("n", "<C-d>", "<C-d>zz")
vim.keymap.set("n", "<C-u>", "<C-u>zz")
vim.keymap.set("n", "{", "{zz")
vim.keymap.set("n", "}", "}zz")
vim.keymap.set("n", "*", "*zz")
vim.keymap.set("n", "N", "Nzzzv")
vim.keymap.set("n", "n", "nzzzv")
vim.keymap.set("n", "<leader>p", "\"_dP")

vim.keymap.set("n", "<A-j>", ":m .+1<CR>==")
vim.keymap.set("n", "<A-k>", ":m .-2<CR>==")
vim.keymap.set("v", "<A-j>", ":m '>+1<CR>gv=gv")
vim.keymap.set("v", "<A-k>", ":m '<-2<CR>gv=gv")

vim.keymap.set("v", "<", "<gv")
vim.keymap.set("v", ">", ">gv")

vim.keymap.set("t", "<Esc>", [[<C-\><C-n>]], { noremap = true, silent = true })
vim.keymap.set("n", "<C-t>o", ":NvimTreeToggle<CR>", { noremap = true, silent = true })

-- ============================
-- Atajos para telescope
-- ============================
vim.keymap.set("n", "<leader>ff", "<cmd>Telescope find_files<cr>", { desc = "Buscar archivos" })
vim.keymap.set("n", "<leader>fg", "<cmd>Telescope live_grep<cr>", { desc = "Buscar texto" })
vim.keymap.set("n", "<leader>fb", "<cmd>Telescope buffers<cr>", { desc = "Buffers abiertos" })
vim.keymap.set("n", "<leader>fh", "<cmd>Telescope help_tags<cr>", { desc = "Ayuda de Neovim" })

-- Highlight al copiar
local augroup = vim.api.nvim_create_augroup("UserConfig",{})
vim.api.nvim_create_autocmd("TextYankPost",{
    group = augroup,
    callback = function()
        vim.highlight.on_yank()
    end,
})

-- ============================
-- Plugins
-- ============================
vim.cmd("syntax on")
require("lazy").setup({
    { "neovim/nvim-lspconfig" },
    { "hrsh7th/nvim-cmp" },
    { "hrsh7th/cmp-nvim-lsp" },
    { "L3MON4D3/LuaSnip" },
    { "saadparwaiz1/cmp_luasnip" },
    { "rafamadriz/friendly-snippets" },
    { "rmagatti/auto-session" },
    { "folke/tokyonight.nvim", lazy = false, priority = 1000 },
    { "windwp/nvim-autopairs" },
    {
        "folke/which-key.nvim",
        event = "VeryLazy",
        config = function()
            require("which-key").setup()
        end,
    },
    { "folke/noice.nvim",
      dependencies = {
        "MunifTanjim/nui.nvim",   -- interfaz flotante
        "rcarriga/nvim-notify",   -- notificaciones opcionales
      },
      config = function()
        require("noice").setup({
          cmdline = {
            enabled = true,        -- activa la línea de comandos flotante
            view = "cmdline_popup" -- usa popup central como input
          },
          messages = { enabled = false }, -- opcional: desactiva mensajes extra
          notify = { enabled = false },   -- opcional: desactiva notificaciones
        })
      end,
    },
    {
        "ThePrimeagen/harpoon",
        branch = "harpoon2",
        dependencies = { "nvim-lua/plenary.nvim" },
        config = function()
            local harpoon = require("harpoon")
            harpoon:setup()

            -- Agregar archivo actual
            vim.keymap.set("n", "<leader>a", function()
                harpoon:list():append()
            end, { desc = "Agregar archivo a Harpoon" })

            -- Eliminar archivo por índice (pregunta al usuario)
            vim.keymap.set("n", "<leader>d", function()
                local idx = tonumber(vim.fn.input("Eliminar índice: "))
                local lista = harpoon:list()
                if idx and lista.items[idx] then
                    print("Archivo eliminado: " .. lista.items[idx].value)
                    lista:remove_at(idx)
                else
                    print("No existe archivo en ese índice")
                end
            end, { desc = "Eliminar archivo de Harpoon por índice" })

            -- Mostrar menú
            vim.keymap.set("n", "<leader>h", function()
                harpoon.ui:toggle_quick_menu(harpoon:list())
            end, { desc = "Mostrar menú de Harpoon" })

            -- Saltar entre archivos anclados
            vim.keymap.set("n", "<leader>1", function() harpoon:list():select(1) end)
            vim.keymap.set("n", "<leader>2", function() harpoon:list():select(2) end)
            vim.keymap.set("n", "<leader>3", function() harpoon:list():select(3) end)
            vim.keymap.set("n", "<leader>4", function() harpoon:list():select(4) end)
        end,
    },
    {
        "nvim-tree/nvim-tree.lua",
        dependencies = { "nvim-tree/nvim-web-devicons" },
        config = function()
            require("nvim-tree").setup({
                disable_netrw = true,
                hijack_netrw = true,
                view = {
                    width = 30,
                    side = "right",
                },
                actions = {
                    open_file = { quit_on_open = false },
                    change_dir = { enable = true },
                },
                git = { enable = true },

              on_attach = function(bufnr)
                print("📂 Recuerda: 'a' crea, 'r' renombra, 'd' borra")
              end,
            })
        end,
    },
    { "nvim-telescope/telescope.nvim",
    tag = "0.1.6",
    dependencies = { "nvim-lua/plenary.nvim" },
    config = function()
        require("telescope").setup({
            defaults = {
                layout_strategy = "horizontal",
                layout_config = {
                    horizontal = { width = 0.9, height = 0.8 },
                },
                sorting_strategy = "ascending",
                prompt_prefix = "🔍 ",
                selection_caret = "➤ ",
            },
        })
    end,
    },
    {
        "lukas-reineke/indent-blankline.nvim",
        main = "ibl",
        opts = {
            indent = { char = "│" },
            scope = { enabled = true },
        },
    },
    { "numToStr/Comment.nvim" },
    { "nvim-treesitter/nvim-treesitter", build = ":TSUpdate" },
    { "nvim-lualine/lualine.nvim" },
    { "ellisonleao/gruvbox.nvim",
    priority = 1000,   -- se carga antes que otros temas
    config = function()
        require("gruvbox").setup({
            terminal_colors = true, -- aplica colores también al terminal
            undercurl = true,
            underline = true,
            bold = true,
            italic = {
                strings = true,
                emphasis = true,
                comments = true,
                operators = false,
                folds = true,
            },
            strikethrough = true,
            invert_selection = false,
            contrast = "soft", -- opciones: "hard", "soft", "medium"
        })
        vim.o.background = "dark" -- o "light" si prefieres la variante clara
        vim.cmd("colorscheme gruvbox")
    end,
}
})

-- =========================
-- Configuración de LSP (Python)
-- =========================
-- Capabilities para autocompletado con nvim-cmp
local capabilities = nil
pcall(function()
    capabilities = require("cmp_nvim_lsp").default_capabilities()
end)

-- Activar Pyright al abrir archivos Python
vim.api.nvim_create_autocmd("FileType", {
    pattern = { "python" },
    callback = function()
        vim.lsp.start({
            name = "pyright",
            cmd = { "pyright-langserver", "--stdio" }, -- asegúrate de tenerlo con: npm install -g pyright
            root_dir = vim.fs.dirname(vim.fs.find({ ".git", "pyproject.toml", "setup.cfg" }, { upward = true })[1]),
            settings = {
                python = {
                    analysis = {
                        typeCheckingMode = "basic",
                        autoImportCompletions = true,
                        autoSearchPaths = true,
                        useLibraryCodeForTypes = true,
                    },
                },
            },
            capabilities = capabilities,
        })
    end,
})
-- =========================
-- nvim-cmp + LuaSnip
-- =========================
local cmp = require("cmp")
local luasnip = require("luasnip")
require("luasnip.loaders.from_vscode").lazy_load()

cmp.setup({
    snippet = { expand = function(args) luasnip.lsp_expand(args.body) end },
    window = {
        completion = {
            border = "rounded",
            winhighlight = "Normal:CmpNormal,FloatBorder:CmpBorder,CursorLine:CmpCursorLine,Search:None",
            scrollbar = true,
        },
        documentation = {
            border = "rounded",
            winhighlight = "Normal:CmpDocNormal,FloatBorder:CmpD    ocBorder",
        },
    },
    mapping = {
        ["<Tab>"] = cmp.mapping(function(fallback)
            if cmp.visible() then
                cmp.select_next_item()
            elseif luasnip.expand_or_jumpable() then
                luasnip.expand_or_jump()
            else
                fallback()
            end
        end, { "i", "s" }),
        ["<S-Tab>"] = cmp.mapping(function(fallback)
            if cmp.visible() then
                cmp.select_prev_item()
            elseif luasnip.jumpable(-1) then
                luasnip.jump(-1)
            else
                fallback()
            end
        end, { "i", "s" }),
        ["<CR>"]  = cmp.mapping.confirm({ select = true }),
        ["<C-e>"] = cmp.mapping.abort(),
        ["<C-Space>"] = cmp.mapping.complete(),
    },
    sources = {
        { name = "nvim_lsp" },
        { name = "luasnip" },
    },
})

-- =========================
-- Plugins extra
-- =========================
require("nvim-autopairs").setup({})
require("auto-session").setup { auto_restore_enabled = true, auto_save_enabled = true }
require("nvim-web-devicons").setup { default = true }
require("Comment").setup({})
require("lualine").setup {
    options = {
        theme = "tokyonight",
        section_separators = { left = "", right = "" },
        component_separators = { left = "", right = "" },
    },
}
-- =========================
-- Colorscheme
-- =========================
vim.o.sessionoptions="blank,buffers,curdir,folds,help,tabpages,winsize,winpos,terminal,localoptions"
vim.cmd("colorscheme tokyonight-storm")

-- Colorear específicamente "self" en Python
-- Paleta Dracula aplicada a Python
vim.api.nvim_create_autocmd("FileType", {
    pattern = "python",
    callback = function()
        -- Palabras clave (def, class, return)
        vim.cmd("highlight Keyword guifg=#bd93f9 gui=bold")

        -- Funciones definidas
        vim.cmd("highlight Function guifg=#50fa7b gui=bold")

        -- Nombre del módulo flet
        vim.cmd("syntax keyword PythonFlet flet")
        vim.cmd("highlight PythonFlet guifg=#bd93f9 gui=bold")

        -- Llamadas a funciones (ej: flet.app())
        vim.cmd("highlight @function.call guifg=#8be9fd gui=bold")

        -- Clases de flet (ej: flet.Page, flet.Text)
        vim.cmd("highlight @type guifg=#50fa7b gui=bold")

        -- Variables especiales
        vim.cmd("syntax keyword PythonSelf self")
        vim.cmd("syntax keyword PythonCls cls")
        vim.cmd("highlight PythonSelf guifg=#8be9fd gui=bold")
        vim.cmd("highlight PythonCls guifg=#8be9fd gui=bold")

        -- Números
        vim.cmd("syntax match PythonNumber /\\d\\+/")
        vim.cmd("highlight PythonNumber guifg=#ff5555 gui=bold")

        -- Strings
        vim.cmd("highlight String guifg=#f1fa8c")

        -- Operadores (=)
        vim.cmd("syntax match PythonEqual /=/")
        vim.cmd("highlight PythonEqual guifg=#8be9fd gui=bold")

        -- super()
        vim.cmd("syntax keyword PythonSuper super")
        vim.cmd("highlight PythonSuper guifg=#f1fa8c gui=bold")
    end,
})

--  lspconfig = require("lspconfig")
--
-- -- Ruff LSP: linting y estilo
-- lspconfig.ruff_lsp.setup({
--   on_attach = function(client, bufnr)
--     print("Ruff LSP conectado: " .. client.name)
--     -- Opcional: mapeos de teclas para diagnósticos
--     local opts = { noremap=true, silent=true, buffer=bufnr }
--     vim.keymap.set("n", "<leader>e", vim.diagnostic.open_float, opts)
--     vim.keymap.set("n", "[d", vim.diagnostic.goto_prev, opts)
--     vim.keymap.set("n", "]d", vim.diagnostic.goto_next, opts)
--   end,
-- })
```
