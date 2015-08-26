The Cruise Control Server used to build Umple is managed separately from this open-source repository. The information below is for committers with access to the server that need to reinstall it.

There is a chicken and egg issue here (you need access to git repo to download the git source).  Because we already have one instance installed, you can simply scp the file over

```
cd /h/ralph/umple_configs/src/ 
tar xjvf git-1.7.4.1.tar.bz2
cd git-1.7.4.1
./configure --without-tcltk
make
sudo make install
```

Once installed, you should see the git version 1.7.4.1
```
git --version
>> git version 1.7.4.1
```