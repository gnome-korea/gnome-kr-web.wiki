## Install Hugo on Linux

### Install brew
* https://brew.sh/
```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
$ echo 'eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)' >> /home/joone/.profile
$ eval $(/home/linuxbrew/.linuxbrew/bin/brew shellenv)
```
### Install hugo using brew command
```
$ brew install hugo
```

## new site

```
$ hugo new site gnome-kr-web
$ cd gnome-kr-web
$ git submodule add https://github.com/alex-shpak/hugo-book themes/book
```

```
$ git submodule update --recursive

```
* https://ialy1595.github.io/post/blog-construct-1/