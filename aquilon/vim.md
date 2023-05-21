# Configure Syntax Highlighting for Pan Code in Vim

- Login as root and install these files from the pan compiler repository:
```bash
# As 'root' user
cd /usr/share/vim/vimfiles/ftdetect/
wget https://raw.githubusercontent.com/quattor/pan/master/pan-vim/ftdetect/pan.vim
cd /usr/share/vim/vimfiles/syntax/
wget https://raw.githubusercontent.com/quattor/pan/master/pan-vim/syntax/pan.vim
cd ~
```

- Configure pan syntax highlighting for new users:
```bash
# As 'root' user
echo -e "syntax on\ncolorscheme default" > /etc/skel/.vimrc
```

- Configure pan syntax highlighting the existing `aquilon` user:
```bash
# Switch user to the 'aquilon' user
su -l aquilon

# Configure pan syntax highlighting
echo -e "syntax on\ncolorscheme default" >> ~/.vimrc
```
