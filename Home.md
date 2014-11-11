Welcome to the bin wiki!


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