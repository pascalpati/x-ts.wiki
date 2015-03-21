## Knowledge Base:
### How to change gvim font:

gvim configuration file is located in ./etc/vim/gvimrc

enable the following lines and change the font

    if has('gui_gtk2')
      set guifont=Bitstream\ Vera\ Sans\ Mono\ 8
      echo "ulas_if"
    else
      set guifont=-misc-fixed-medium-r-normal--14-130-75-75-c-70-iso8859-1
      echo "ulas_else"
    endif