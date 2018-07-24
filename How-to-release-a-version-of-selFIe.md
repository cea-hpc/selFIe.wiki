This page explains how to release a version of selFIe.

Generate a clean source tarball:

```
$ git clone https://github.com/cea-hpc/selFIe.git
$ cd selFIe
$ git archive --format=tar --prefix=selFIe-1.0.0/ -o ../selFIe-1.0.0.tar master
$ cd ..
$ tar xvf selFIe-1.0.0.tar
$ cd selFIe-1.0.0
$ ./autogen.sh
$ cd ..
$ tar cvzf selFIe-1.0.0.tar.gz selFIe-1.0.0
```
Then upload this tarball.