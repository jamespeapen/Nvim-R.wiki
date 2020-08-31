
## How to start and quit R automatically

If you want that R is started automatically when you start editing an R
script, you should create in `vimrc` auto commands for each R file type that
you usually edit. However, you should try to start R only if it is not already
started. Examples for R and RMarkdown:

```vim
autocmd FileType r if string(g:SendCmdToR) == "function('SendCmdToR_fake')" | call StartR("R") | endif
autocmd FileType rmd if string(g:SendCmdToR) == "function('SendCmdToR_fake')" | call StartR("R") | endif
```

And if you want to quit automatically when quiting Vim, put in your `vimrc`
(replace `"nosave"` with `"save"` if you want to save R's workspace):

```vim
autocmd VimLeave * if exists("g:SendCmdToR") && string(g:SendCmdToR) != "function('SendCmdToR_fake')" | call RQuit("nosave") | endif
```

## Is it possible to stop R from within Vim

Yes. In Normal mode do `:RStop` and Vim will send SIGINT to R which is the
same signal sent when you press `CTRL-C` into R's Console.

If R does not quit, you can kill it with the `:RKill` command.

## Html help and custom pager

If you prefer to see help pages in an html browser, put in your `~/.Rprofile`:

```r
options(help_type = "html")
```

and in your `vimrc` (see [R_nvimpager](options#vim-as-pager-for-r)):

```vim
let R_nvimpager = 'no'
```

## How do marked blocks work

Vim allows you to put several marks (bookmarks) in buffers (see |mark|). The
most commonly used marks are the lowercase alphabet letters. If the cursor is
between any two marks, the plugin will send the lines between them to R if you
press `<LocalLeader>bb`. If the cursor is above the first mark, the plugin will
send from the beginning of the file to the mark. If the cursor is below the
last mark, the plugin will send from the mark to the end of the file. The mark
above the cursor is included and the mark below is excluded from the block to
be sent to R. To create a mark, press m<letter> in Normal mode.

We recommended the use of either ShowMarks or vim-signature which show what
lines have marks defined. The plugins are available at:

   <http://www.vim.org/scripts/script.php?script_id=152>
   <https://github.com/kshenoy/vim-signature>

## Use snipMate

You probably will want to use the snipMate plugin to insert snippets of code
in your R script. The plugin may be downloaded from:

   <http://www.vim.org/scripts/script.php?script_id=2540>

The snipMate plugin does not come with snippets for R, but you can copy the
files r.snippets and rmd.snippets that ship with Nvim-R (look at the R
directory) to the snippets directory. The files have only a few snippets, but
they will help you to get started. If you usually edit rnoweb files, you may
also want to create an rnoweb.snippets by concatenating both tex.snippets and
r.snippets. If you edit R documentation, you may want to create an
rhelp.snippets

## Easier key bindings for most used commands

The most used commands from Nvim-R probably are "Send line" and "Send
selection". You may find it a good idea to map them to the space bar in your
`vimrc` (suggestion made by Iago Mosqueira):

```vim
vmap <Space> <Plug>RDSendSelection
nmap <Space> <Plug>RDSendLine
```

If you want to press `<C-Enter>` to send lines to R, see:
   <https://github.com/jalvesaq/Nvim-R/issues/64>

You may also want to remap `<C-x><C-o>`:
   <http://stackoverflow.com/questions/2269005/how-can-i-change-the-keybinding-used-to-autocomplete-in-vim>

Note: Not all mappings work in all versions of Vim. Some mappings may not
work on GVim on Windows, and others may not work on Vim running in a
terminal emulator or in Linux Console. The use of `<Shift>`, `<Alt>` and `<Fn>` keys
in mappings are particularly problematic.

## Remap the `<LocalLeader>`

People writing Rnoweb documents may find it better to use a comma or other key
as the `<LocalLeader>` instead of the default backslash (see `maplocalleader`).
For example, to change the `<LocalLeader>` to a comma, put at the beginning of
your `vimrc` (before any mapping command):

```vim
let maplocalleader = ','
```

## Use a tags file to jump to function definitions

Vim can jump to a function definition if it finds a "tags" file with the
information about the place where the function is defined. To generate the
tags file, use the R function `rtags()`, which will build an Emacs tags file.
You can use the nvimcom function `etags2ctags()` to convert the Emacs tags
file into a Vim one. To jump to a function definition, put the cursor over
the function name and hit `CTRL-]`. Please, read `tagsrch.txt` for details on
how to use tags files, specially the section `tags-option`.

You could, for example, download and unpack R's source code, start R inside
the ~/.cache/Nvim-R directory and do the following commands:

```r
rtags(path = "/path/to/R/source/code", recursive = TRUE, ofile = "RTAGS")
etags2ctags("RTAGS", "Rtags")
```

Then, you would quit R and do the following command in the terminal emulator:

```vim
ctags --languages=C,Fortran,Java,Tcl -R -f RsrcTags /path/to/R/source/code
```

Finally, you would put the following in your `vimrc`, optionally inside an
`autocmd-group`:

```vim
autocmd FileType r set tags+=~/.cache/Nvim-R/Rtags,~/.cache/Nvim-R/RsrcTags
autocmd FileType rnoweb set tags+=~/.cache/Nvim-R/Rtags,~/.cache/Nvim-R/RsrcTags
```

Note: While defining the autocmd, the Rtags path must be put before RsrcTags.

Example on how to test whether your setup is ok:

   1. Type `mapply()` in an R script and save the buffer.
   2. Press `CTRL-]` over "mapply" (Vim should jump to "mapply.R").
   3. Locate the string "do_mapply", which is the name of a C function.
   4. Press `CTRL-]` over "do_mapply" (Vim sould jump to "mapply.c").

## Folding setup

Vim has several methods of folding text (see `fold-methods` and
`fold-commands`). To enable the syntax method of folding for R files, put in
your `vimrc`:

```vim
let r_syntax_folding = 1
```

With the above option, Vim will load R files with all folds closed. If you
prefer to start editing files with all folds open, put in your `vimrc`:

```vim
set nofoldenable
```

Notes: (1) Enabling folding may slow down Vim. (2) Folding is not a file
type plugin option. It is a feature defined in syntax/r.vim.

Note: Indentation of R code is very slow because the indentation algorithm
sometimes goes backwards looking for an opening parenthesis or brace or for
the beginning of a `for`, `if` or `while` statement. This is necessary because
the indentation level of a given line depends on the indentation level of the
previous line, but the previous line is not always the line above. It's the
line where the statement immediately above started. Of course someone may
develop a better algorithm in the future.

## Highlight chunk header as R code

By default, Vim will highlight chunk headers of RMarkdown and
RreStructuredText with a single color. When the code is processed by knitr,
chunk headers should contain valid R code and, thus, you may want to highlight
them as such. You can do this by putting in your `vimrc`:

```vim
let rrst_syn_hl_chunk = 1
let rmd_syn_hl_chunk = 1
```

## Automatically close parenthesis

Some people want Vim automatically inserting a closing parenthesis, bracket
or brace when an open one has being typed. The page below explains how to
achieve this goal:

   <http://vim.wikia.com/wiki/Automatically_append_closing_characters>

## Automatic line breaks

By default, while editing R code, Vim does not break lines when you are
typing if you reach the column defined by the 'textwidth' option. If you
prefer that Vim breaks the R code automatically put in your `vimrc`:

```vim
autocmd FileType r setlocal formatoptions+=t
```

## Run your Makefile from within R

Do you have many Rnoweb files included in a master tex or Rnoweb file and use
a Makefile to build the pdf? You may consider it useful to put the following
line in your `vimrc`:

```vim
nmap <LocalLeader>sm :update<CR>:call g:SendCmdToR('system("make")')<CR>
```

## Edit your ~/.Rprofile

You may want to edit your `~/.Rprofile` in addition to considering the
suggestions of [Nvim-R-R-setup](faq-and-tips#suggested-setup-for-nvim-r) you may also want to put the following
lines in your `~/.Rprofile` if you are using Linux:

```r
grDevices::X11.options(width = 4.5, height = 4, ypos = 0,
                          xpos = 1000, pointsize = 10)
```

The `X11.options()` is used to choose the position and dimensions of the X11
graphical device. You can also install the application wmctrl and create
shortcuts in your desktop environment to the command:

```sh
wmctrl -r "R Graphics" -b toggle,above
```

which will toggle the "always on top" state of the X11 device window.
Alternatively, you can right click on the X11 device window title bar and
choose "Always on top". This is useful to emulate a feature present in R IDEs
which can display R plots in a separate panel. Although we can not embed an R
graphical device in Vim, we can at least make it always visible over the
terminal emulator or the GVim window.

And add this to your `~/.Rprofile` if you want to use `w3m`, a text based web
browser, to navigate through R docs after `help.start()` when you cannot run a
graphical web browser (e.g. when you are in the Linux console):

```r
if(interactive() && Sys.info()[["sysname"]] == "Linux" && Sys.getenv("DISPLAY") == ""){
    if(Sys.getenv("TMUX") != "")
        options(browser = function(u) system(paste0("tmux new-window 'w3m ", u, "'")))
    else if(Sys.getenv("NVIMR_TMPDIR") != "")
        options(browser = function(u) .C("nvimcom_msg_to_nvim",
                                         paste0('StartTxtBrowser("w3m", "', u, '")')))
}
```

## Integration with LaTeX-Box

LaTeX-Box does not automatically recognize Rnoweb files as a valid LaTeX file.
You have to tell LaTeX-Box that the .tex file compiled by either `knitr()` or
`Sweave()` is the main LaTeX file. You can do this in two ways. Suppose that
your Rnoweb file is called report.Rnw... You can:

   (1) Create an empty file called "report.tex.latexmain".

   or

   (2) Put in the first 5 lines of report.Rnw:

```tex
% For LaTeX-Box: root = report.tex
```

   or

   (3) If you do not use child rnoweb documents, put in your `vimrc`:

```vim
autocmd FileType rnoweb let b:main_tex_file = substitute(expand("%"), "\....$", ".tex", "")
```

Of course you must run either `knitr()` or `Sweave()` before trying LaTeX-Box
omnicompletion. Please, read LaTeX-Box documentation for more information.

See also: [R_latexcmd](options#latex-options).

## Suggested setup for Nvim-R

Please, look at section [Nvim-R-options](options) if you want information about the
Nvim-R customization.

Here are some suggestions of configuration for Vim/Neovim. To understand what
you are doing, and change the configuration to your taste, please read this
document from the beginning.

   ~/.vimrc or ~/.config/nvim/init.vim or ~\AppData\Local\nvim\init.vim~

```vim
" Change Leader and LocalLeader keys:
let maplocalleader = ','
let mapleader = ';'

" Use Ctrl+Space to do omnicompletion:
if has('nvim') || has('gui_running')
    inoremap <C-Space> <C-x><C-o>
else
    inoremap <Nul> <C-x><C-o>
endif

" Press the space bar to send lines and selection to R:
vmap <Space> <Plug>RDSendSelection
nmap <Space> <Plug>RDSendLine
```

## Syntax highlight of .Rout files

You can set the both foreground background colors of R output in your `vimrc`.
The example below is for either a gui version of Vim or a terminal
interface of Neovim with 'termguicolors' (see |true-color|):

```vim
if has('gui_running') || &termguicolors
  let rout_color_input    = 'guifg=#9e9e9e'
  let rout_color_normal   = 'guifg=#ff5f00'
  let rout_color_number   = 'guifg=#ffaf00'
  let rout_color_integer  = 'guifg=#feaf00'
  let rout_color_float    = 'guifg=#fdaf00'
  let rout_color_complex  = 'guifg=#fcaf00'
  let rout_color_negnum   = 'guifg=#d7afff'
  let rout_color_negfloat = 'guifg=#d6afff'
  let rout_color_date     = 'guifg=#00d7af'
  let rout_color_true     = 'guifg=#5dd685'
  let rout_color_false    = 'guifg=#ff5d5e'
  let rout_color_inf      = 'guifg=#10aed7'
  let rout_color_constant = 'guifg=#5fafcf'
  let rout_color_string   = 'guifg=#5fd7af'
  let rout_color_error    = 'guifg=#ffffff guibg=#c40000'
  let rout_color_warn     = 'guifg=#d00000'
  let rout_color_index    = 'guifg=#d0d080'
endif
```

If you are running Vim with support for 256 colors, you could use lines like
these:

```vim
if &t_Co == 256
  let rout_color_input    = 'ctermfg=247'
  let rout_color_normal   = 'ctermfg=39'
  " etc.
endif
```

You can also set both true colors and 256 colors at the same time:

```vim
let rout_color_input    = 'ctermfg=247 guifg=#9e9e9e'
let rout_color_normal   = 'ctermfg=39 guifg=#ff5f00'
" etc.
```

To know what number corresponds to your preferred color (among the 256
possibilities), hover you mouse pointer over the table of colors built by:

```r
library("colorout")
show256Colors()
```

If you prefer that R output is highlighted using you current `:colorscheme`,
put in your `vimrc`:

```vim
let rout_follow_colorscheme = 1
```

## Enable the plugin when editing any file type

Nvim-R is a file-type plugin. This means that its functionalities will be
available only when an R file type is being edited (R, Rnoweb, Rhelp, Rmd,
etc). However, if you need to run R with other file types, you can put in your
`vimrc`:

```vim
command RStart let oldft=&ft | set ft=r | exe 'set ft='.oldft | let b:IsInRCode = function("DefaultIsInRCode") | normal <LocalLeader>rf
```

The above Vim line will create the Normal mode command `:RStart` which when
run will:

  1. Set the file-type of the buffer being edited as "r" and, consequently,
     enable Nvim-R.

  2. Set the file-type back to its original value.

  3. Avoid an internal error when you type "_".

  4. Start R.

## Auto refresh HTML page

Nvim-R gets the value of R's "browser" option (as returned by
`getOption("browser")` to open an HTML document. The problem is that most
browsers always open a new tab instead of refreshing a tab where the document
is already open. One solution for this issue is to create a script to refresh
the tab and set the value of the `browser` option to this script. For example,
on Linux, if you create the script at `~/bin/reload_html` and make it
executable, and if the `~/bin` directory is in your PATH, you could put in
your `~/.Rprofile`:

```r
options(browser = "reload_html")
```

The contents of `reload_html` could be:

```sh
#!/bin/sh

# Get the document title because Firefox use it in the window name
WINNAME=`grep '<title>.*</title>' "$1" | sed -e 's/.*<title>\(.*\)<\/title>.*/\1/'`

# If the title is empty, use the file name
if [ "x$WINNAME" = "x" ]
then
    WINNAME=$1
fi

# Check if the page is already open
xdotool search --name "$WINNAME" windowactivate --sync

if [ "$?" = "0" ]
then
    # The page is open; emulate the F5 key press to refresh it:
    xdotool search --name "$WINNAME" key --clearmodifiers F5
else
    # Start the browser
    firefox "$1" &
fi
```

The above script requires that `xdotool` is installed, and it works with
Firefox. If you prefer Google-Chrome, just replace `firefox` with
`google-chrome`. Other browsers might require further adjustments. The script
will not work on Mac OS X because both Firefox and Google-Chrome run on the
native OS X environment, and the `xdotool` application can manipulate only
applications running on the X Server.

For examples of Mac OS X scripts, please, see: <https://gist.github.com/itissid/0725fc55ae837dcb0b40ce1b65511d50>

and <https://gist.github.com/itissid/e167e079fddc07a5b528b6bf8dbea784>

## Remote access

The easiest way of running R in a remote machine is logging into the remote
machine through ssh, starting Neovim and running R in a Neovim's terminal (the
default). You will only need both Vim (or Neovim) and R configured as usual in
the remote machine.

However, if you need to start either Neovim or Vim in the local machine and
run R in the remote machine, then, a lot of additional configuration is
required to enable full communication between Vim and R because by default
both Nvim-R and nvimcom only accept TCP connections from the local host, and,
R saves temporary files in the `/tmp` directory of the machine where it is
running. To make the communication between local Vim and remote R possible,
each application have to know the IP addres of the other, and some remote
directories must be mounted locally. Here is an example of how to achieve this
goal (tested on April, 2017).

1. Setup the remote machine to accept ssh login from the local machine
      without password (search the Internet to discover how to do it).

2. At the remote machine:

    - You have to edit your `~/.Rprofile` to create the environment variable
    `R_IP_ADDRESS`. R will save this value in a file that Vim has to read
    to be able to send messages to R. If the remote machine is a Linux
    system, the following code might work:

    ```r
    # Only create the environment variable R_IP_ADDRESS if NVIM_IP_ADDRESS
    # exists, that is, if R is being controlled remotely:
    if(interactive() && Sys.getenv("NVIM_IP_ADDRESS") != ""){
        Sys.setenv("R_IP_ADDRESS" = trimws(system("hostname -I", intern = TRUE)))
    }
    ```

     If the code above does not work, you have to find a way of discovering
     the IP address of the remote machine (perhaps parsing the output of
     `ifconfig`).

3. At the local machine:

       - Make the directories `~/.remoteR/NvimR_cache` and `~/.remoteR/R_library`.

       - Create the shell script `~/bin/mountR` with the following contents,
 and make it executable (of course, replace `remotelogin`, `remotehost`
 and the path to R library with valid values for your case):

    ```sh
    #!/bin/sh
    sshfs remotelogin@remotehost:/home/remotelogin/.cache/Nvim-R ~/.remoteR/NvimR_cache
    sshfs remotelogin@remotehost:/home/remotelogin/R/x86_64-pc-linux-gnu-library/3.3 ~/.remoteR/R_library
    ```

       - Create the shell script `~/bin/sshR` with the following contents, and
     make it executable (replace `remotelogin` and `remotehost` with the
     real values):


    ```sh
    #!/bin/sh
    ssh -t remotelogin@remotehost "PATH=/home/remotelogin/bin:\$PATH \
    NVIMR_COMPLDIR=~/.cache/Nvim-R \
    NVIMR_TMPDIR=~/.cache/Nvim-R/tmp \
    NVIMR_ID=$NVIMR_ID \
    NVIMR_SECRET=$NVIMR_SECRET \
    R_DEFAULT_PACKAGES=$R_DEFAULT_PACKAGES \
    NVIM_IP_ADDRESS=$NVIM_IP_ADDRESS R $@"
    ```

      - Add the following lines to your `vimrc` (replace `hostname -I` with a
 command that works in your system):

    ```vim
    " Setup Vim to use the remote R only if the output of df includes
    " the string 'remoteR', that is, the remote file system is mounted:
    if system('df') =~ 'remoteR'
        let $NVIM_IP_ADDRESS = substitute(system("hostname -I"), " .*", "", "")
        let R_app = '/home/locallogin/bin/sshR'
        let R_cmd = '/home/locallogin/bin/sshR'
        let R_compldir = '/home/locallogin/.remoteR/NvimR_cache'
        let R_tmpdir = '/home/locallogin/.remoteR/NvimR_cache/tmp'
        let R_remote_tmpdir = '/home/remotelogin/.cache/NvimR_cache/tmp'
        let R_nvimcom_home = '/home/locallogin/.remoteR/R_library/nvimcom'
    endif
    ```
       - Mount the remote directories:

    ```sh
    ~/bin/mountR
    ```
       - Start Neovim (or Vim), and start R.

## Create custom mappings for viewing data.frames or matrices

Using the method described in [Nvim-R-key-bindings](custom-key-bindings), you can customize how
data.frames or matrices are viewed by passing a string of optional arguments
to `RAction`, starting with a comma. The accepted arguments are:

- `location` which should be a string like `"vsplit"` or `"above 10split"`,
     and determines where the data is opened (see |opening-window|).

- `nrows` which is the number of rows of the data to open.

Examples:

```vim
nmap <silent> <LocalLeader>vl :call RAction("viewdf", ", location='aboveleft vsp'")<CR>
nmap <silent> <LocalLeader>vt :call RAction("viewdf", ", location='topleft 11sp', nrows=10")<CR>
```

