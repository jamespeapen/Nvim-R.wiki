The installation process is described in four sections:

1. [Installation of dependencies](#installation-of-dependencies)
1. [Installation of the plugin](#installation-of-the-plugin)
1. [Troubleshooting](#troubleshooting)
1. [Optional steps](#optional-steps)

## Installation of dependencies

Before installing the plugin, you should install its dependencies:

**Main dependencies:**

- [Neovim](https://github.com/neovim/neovim/releases) >= `0.4.3`
  See also: https://github.com/neovim/neovim/wiki/Installing-Neovim

- [Vim](http://www.vim.org/download.php) >= `8.1.1705`:
  Vim must be compiled with `+channel`, `+job` and `+conceal` features.
  In Normal mode, do `:version` to check if your Vim has these features.

- [R](http://www.r-project.org/) >= `4.0.0`:

Notes about the R package `nvimcom`:

- The R package `nvimcom` is included in Nvim-R and is automatically
  installed and updated whenever necessary. The package requires
  compilation by a C compiler (e.g. `gcc` or `clang`).

- You do not need to load `nvimcom` in your `.Rprofile` because the Nvim-R
  plugin sets the environment variable `R_DEFAULT_PACKAGES`, including
  `nvimcom` in the list of packages to be loaded on R startup. However,
  if you set the option `defaultPackages` in a `.Rprofile`, you should
  include "nvimcom" among the packages to be loaded (see
  [nvimcom-not-loaded](#nvimcom-not-loaded)).

- On Windows, you have to install Rtools40 to be able to build the package:
  https://cran.r-project.org/bin/windows/Rtools/

**Additional dependencies for editing Rnoweb documents:**

- latexmk: Automate the compilation of LaTeX documents. See examples in
  [`R_latexcmd`](options#latex-options).

- PDF viewer with SyncTeX support and capable of automatically reloading
  documents. This is required only if you edit Rnoweb files.

  - On Linux and other Unix systems: Zathura (recommended), Evince or Okular.
  - On OS X: Skim.
  - On Windows: SumatraPDF.

- [wmctrl](http://tomas.styblo.name/wmctrl): Required for better SyncTeX support
  under X Server. (Not required on either Windows or OS X)

- Python 3 and python3-pybtex library: required for omni completion of citation
  keys (following [`R_cite_pattern`](options#latex-options)) in Rnoweb documents.

**Additional dependencies for editing Rmd documents:**

- xdotool: Required to reload the page on the web browser (Linux only).

- Python 3 and python3-pybtex library: required for omni completion of citation
  keys (following the `@` symbol) if
  [zotzite](https://github.com/jalvesaq/zotcite) is not installed.

**Additional suggestions for Unix (Linux, OS X, Cygwin, etc.):**

- [Tmux](http://tmux.sourceforge.net) >= 3.0: Tmux is required only if you want
  to run R in an external terminal emulator (see
  [`R_external_term`](options#terminal-emulator-linuxunix-only)).

- [colorout](https://github.com/jalvesaq/colorout/releases): Colorizes the R
  output in terminal emulators. (Mostly useful if running R in an external
  terminal emulator. See
  [`R_external_term`](options#terminal-emulator-linuxunix-only)). You should put
  in your `Rprofile`: `library(colorout)`

You may want to improve the configuration of your `vimrc` for a better use of
the plugin. Please, see
[Nvim-R-quick-setup](faq-and-tips#suggested-setup-for-nvim-r) for some
suggestions of configuration.

## Installation of the plugin

If you have a previous Vimball installation, you should uninstall it first:

```vim
:packadd vimball
:RmVimball Nvim-R
```

Either use a plugin manager to install Nvim-R or follow the instructions
on Vim `|packages|` to install the Nvim-R package (either the zip or the tar.gz
file) released at https://github.com/jalvesaq/Nvim-R/releases.

## Troubleshooting

Note: The `<LocalLeader>` is `\` by default.

The plugin is a `file-type` plugin. It will be active only if you are editing
a `.R`, `.Rnw`, `.Rd`, `Rmd`, or `Rrst` file. The menu items will not be visible
and the key bindings will not be active while editing either unnamed files or
files with name extensions other than the mentioned above (however, see
[Nvim-R-global](faq-and-tips#enable-the-plugin-when-editing-any-file-type)). If
the plugin is active, pressing `<LocalLeader>rf` should start R.

Did you see warning messages but they disappeared before you have had time to
read them? Type the command `:messages` in Normal mode to see them again.

If R does not start with the `<LocalLeader>rf` command and you get an error
message instead, you may want to set the path to the R executable (see
[`R_path`](options#r-path-and-application-names)).

### `nvimcom-not-loaded`

If you see the following message in the R console:

```
During startup - Warning messages:
1: In library(package, lib.loc = lib.loc, character.only = TRUE,
              logical.return = TRUE, : there is no package called ‘nvimcom’
2: package ‘nvimcom’ in options("defaultPackages") was not found
```

Try quiting both R and Vim/Neovim and starting them again.

If you still see the message "The package nvimcom wasn't loaded yet" after
starting R, then Nvim-R could not induce R to load nvimcom. Nvim-R sets the
environment variable `R_DEFAULT_PACKAGES` before starting R. If the variable
already exists, the string `,nvimcom` is appended to it.

However, if you set the option `defaultPackages` in your `.Rprofile` or in a
`.Rprofile` in the current directory, the environment variable will be
overridden. Thus, if you have to set the option `defaultPackages`, you should
include "nvimcom" among the packages to be loaded. You might want to include
"nvimcom" only if R was started by Nvim-R, as in the example below:

```r
if(Sys.getenv("NVIMR_TMPDIR") == ""){
    options(defaultPackages = c("utils", "grDevices", "graphics", "stats", "methods"))
} else {
    options(defaultPackages = c("utils", "grDevices", "graphics", "stats", "methods", "nvimcom"))
}
```

Finally, run the command `:RDebugInfo` after `<LocalLeader>rf` and check the
path where nvimcom was installed.

On Windows, nvimcom compilation will fail if your `.Rprofile` outputs anything
during R Startup. It will also fail with a message about `--slave` not being a
`gcc` option if either `make.exe` or `gcc.exe` from RTools40 are not the first
ones found in your systems's `PATH` (see
[`R_path`](optins#r-path-and-application-names) and
[`Rtools-path`](options#windows-specific-options)).

## Optional steps

The plugin should work without the need of any configuration right after
installation, but if you do not like how the plugin works, you could look at the
section [Nvim-R-options](options) to see if there is an option that could make
you happier.

You can also install additional plugins to get more useful functionality to
edit R code. Below are some suggestions.

### VOoM - Outliner

To use VOoM as outliner for Rmd documents, you should configure it to use the
`pandoc` engine for outlining the structure of Rmd documents, and `latex` for
Rnoweb ones. Example:

```vim
let voom_ft_modes = {'rmd': 'pandoc', 'rnoweb': 'latex'}
```

You can install VOoM from https://github.com/vim-voom/VOoM.

### Zotero - zotcite

If you use RMarkdown to write academic papers and Zotero for reference
management, you may want to try [zotcite](https://github.com/jalvesaq/zotcite).

### Auto omni completion

Nvim-R provides omni completion for R code, but it does not offer suggestions
of completion while you type. If you want to try auto completion, you should
install an additional plugin for this, for example:
[asyncomplete-omni.vim](https://github.com/yami-beta/asyncomplete-omni.vim) or
[coc-omni](https://github.com/neoclide/coc.nvim).

### Other plugins

You may be interested in installing additional general plugins such as
vim-signature. Please read [Nvim-R-tips](faq-and-tips) for more suggestions of
further customization.
