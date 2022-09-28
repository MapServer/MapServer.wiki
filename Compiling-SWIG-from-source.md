# Ubuntu

- follow the commands at https://github.com/MapServer/MapServer/blob/main/ci/travis/before_install.sh#L38-L47
- similar to:

```
git clone https://github.com/swig/swig.git swig-git-master
cd swig-git-master
wget https://github.com/PhilipHazel/pcre2/releases/download/pcre2-10.39/pcre2-10.39.tar.gz
./Tools/pcre-build.sh
./autogen.sh
./configure --prefix=/usr
make
sudo make install
sudo ldconfig
cd ../
# check SWIG version
swig -version
```

# macOS


### install Developer Tools
````
# open Terminal, execute:
xcode-select --install

# then install [Homebrew](https://brew.sh/) and then:
brew install autoconf automake libtool
````

````
# test
autoconf --version
gcc --version
````
### upgrade to recent SWIG
````
git clone https://github.com/swig/swig.git swig-git-master
cd swig-git-master
curl -L -O https://github.com/PhilipHazel/pcre2/releases/download/pcre2-10.39/pcre2-10.39.tar.gz
./Tools/pcre-build.sh
./autogen.sh
./configure
make
sudo make install
cd ..
````

### check SWIG version
````
swig -version
````