Welcome to the bin wiki!

- [VSCode](VSCode)
- [todo](todo)

# MacVim

~~~
$ open -a macvim
~~~

# Brackets

- http://brackets.io/
- [Troubleshooting](https://github.com/adobe/brackets/wiki/Troubleshooting)
- [Bracketsの機能紹介、使い方解説](http://qiita.com/assialiholic/items/c8137321c7599a168b16)

~~~bash
$ open -a brackets .
~~~

# Visual Studio Code

- https://code.visualstudio.com/ 
- [Setting up Visual Studio Code](https://code.visualstudio.com/Docs/setup)

~~~bash
$ open -b "com.microsoft.VSCode" .
~~~

# Atom

- https://atom.io/ ![Atom](https://atom.io/assets/logo@2x-c176b8eb889c898f7abc20c276b6cfac.png)
- [Open Atom editor from command line](https://stackoverflow.com/questions/22390709/open-atom-editor-from-command-line)
- "`Atom`" > "`Install Command Shell`" : `atom` and `apm` command 


# neobundle
~~~
[neobundle] neobundle#rc() is deprecated function.
[neobundle] It will be removed in the next version.
[neobundle] Please use neobundle#begin()/neobundle#end() instead.
~~~


# vimproc's DLL: "/root/.vim/bundle/vimproc/autoload/vimproc_linux64.so" is not found.

~~~
hdknr@ubuntu:~$ cd .vim/bundle/vimproc
hdknr@ubuntu:~/.vim/bundle/vimproc$ make
make -f make_unix.mak
make[1]: ディレクトリ `/home/hdknr/.vim/bundle/vimproc' に入ります
cc -W -O2 -Wall -Wno-unused -Wno-unused-parameter -std=gnu99 -pedantic -shared -fPIC -o autoload/vimproc_linux64.so autoload/proc.c -lutil
make[1]: ディレクトリ `/home/hdknr/.vim/bundle/vimproc' から出ます
~~~