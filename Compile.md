# Compile from source
# To compile
libboost >= 1.50

gcc >= 4.8

# For ubuntu 12:
```bash
sudo apt-add-repository ppa:boost-latest -y

sudo apt-add-repository ppa:mapnik/boost-backports-1-54 -y

sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y

sudo apt-get clean -qq

sudo apt-get update -qq

sudo apt-get install -y libboost1.54-all-dev swig libc6-i386 lib32stdc++6 make git

sudo apt-get install -y python python-setuptools python-numpy python-pandas python-matplotlib python-cogent python-imaging python-qt4 python-pip python-lxml

sudo apt-get install g++-4.8

sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50

sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50

sudo easy_install ete2

sudo easy_install hcluster

git clone git@github.com:sauloal/cnidaria.git

cd cnidaria

sed -i 's/TIME_UTC/TIME_UTC_/' src/libs/threadpool/boost/./threadpool/./detail/../task_adaptors.hpp
```

### Minimum requirements:

**Ubuntu >= 13.4**
```bash
$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 14.04.2 LTS
Release:        14.04
Codename:       trusty
```

**libboost >= 1.50**

```bash
$ dpkg -s libboost-dev | grep 'Version'
Version: 1.54.0.1ubuntu1

$ cat /usr/include/boost/version.hpp | grep "BOOST_LIB_VERSION"
//  BOOST_LIB_VERSION must be defined to be the same as BOOST_VERSION
#define BOOST_LIB_VERSION "1_54"
```

**gcc >= 4.8**
```bash
$ gcc -v  
gcc version 4.8.2 (Ubuntu 4.8.2-19ubuntu1)
```

### <a name="compile"></a>To re-compile code:

```bash
$ bash INSTALL.2.compile
```

### To install the system requirements:

```bash
$ sudo bash INSTALL.1.requirements
```

The compilation creates a python library called _cnidariapy.so, a shared library for python.

