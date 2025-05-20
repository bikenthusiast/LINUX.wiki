Lookup manual on Linux:

[Linux Manual](https://de.wikipedia.org/wiki/Manpage)

### For loops

***

`for
do
done`

while
do
done

case variable in
a)
esac

# Configuration of shell

### Install terminator

```
brew install terminator
```

### Install zsh

```
brew install zsh
```
set zsh as default shell

```
chsh -s $(which zsh)
```
Restart your terminal and populate your ~/.zshrc with the needed configuration. Don’t forget to move your configuration and aliases from .bashrc to .zshrc

## Install oh-my-zsh
Oh my zsh is a framework for managing your zsh. It adds a lot of helper functions, plugins, themes.

```
brew install oh-my-zsh
```