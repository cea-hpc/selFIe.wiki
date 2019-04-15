This page explains how to release a version of selFIe.

Tag a version:
```
git checkout master
git tag -a '1.0.3' -m "new version"
```

Generate a clean source tarball:

```
selfie_version=1.0.0
git clone https://github.com/cea-hpc/selFIe.git
cd selFIe
git archive --format=tar --prefix=selfie-${selfie_version}/ -o ../selfie-${selfie_version}.tar master
cd ..
tar xvf selfie-${selfie_version}.tar
cd selfie-${selfie_version}
./autogen.sh
cd ..
tar cvzf selfie-${selfie_version}.tar.gz selfie-${selfie_version}
```
Then upload this tarball.