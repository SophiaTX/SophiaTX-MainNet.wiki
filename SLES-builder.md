# Instructions for setting up building environment on SLES (12 SP3 specifically)
## Enabling extension
```
sudo SUSEConnect --list-extensions
sudo SUSEConnect -p sle-sdk/12.3/x86_6
sudo SUSEConnect -p sle-module-toolchain/12/x86_64
```

## Downloading required packages
```
sudo zypper install java-1_8_0-openjdk java-1_8_0-openjdk-devel gcc gcc-c++ gcc-fortran gcc7 gcc7-c++ gcc7-fortran libreadline6 readline-devel make cmake git-core libdb-4_8 python-devel libbz2-devel zlib-devel doxygen
```
### Adding additional repos
```
zypper addrepo https://download.opensuse.org/repositories/devel:languages:python/SLE_12_SP3/devel:languages:python.repo
zypper refresh
zypper install python-Jinja2 python3-Jinja2
```
## Download and build specific version of Boost and openssl
[Boost1.60](http://sourceforge.net/projects/boost/files/boost/1.60.0/boost_1_60_0.tar.gz)

[openssl1.0.2o](https://www.openssl.org/source/openssl-1.0.2o.tar.gz)
## Additional information for Jenkins node
Create folder /var/lib/jenkins/libs. Then start a slave and set up this env var:
* BOOST_160=/var/lib/jenkins/libs/boost_1_60_0
* OPENSSL_102=/var/lib/jenkins/libs/openssl-1.0.2o
* CC=/usr/bin/gcc-7
* CXX=/usr/bin/g++-7
* JAVA_HOME=/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0/

For RPM package creation you need to do this additional steps
```
sudo zypper install rpm-build
mkdir -p RPMBUILD/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
echo "%_topdir /home/username/RPMBUILD" >> .rpmmacros
```



