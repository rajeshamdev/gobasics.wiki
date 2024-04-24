# Install Vim-plug 
`curl -fLo ~/.vim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim`

# Configure Vim-plug in your .vimrc file
Add the following lines to your Vim configuration file (usually `~/.vimrc` or `~/.config/nvim/init.vim` for Neovim):
```
" Vim-plug configuration
call plug#begin('~/.vim/plugged')
" List plugins here
Plug 'fatih/vim-go', { 'do': ':GoUpdateBinaries' }
call plug#end()
```
This configuration tells Vim-plug to manage plugins located in the `~/.vim/plugged` directory. The line `Plug 'fatih/vim-go', { 'do': ':GoUpdateBinaries' }` adds `fatih/vim-go` as a plugin and instructs Vim-plug to run `:GoUpdateBinaries` after installing the plugin to update necessary binaries.

# Install fatih/vim-go:
Open Vim and run the following command to install the plugins listed in your .vimrc file: `:PlugInstall`

Refer https://github.com/fatih/vim-go for additional info.
