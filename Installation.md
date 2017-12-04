Generally iptvx will work on all platforms and architectures supporting the required external libraries. All Unix-like systems capable of running VLC should also be able to run iptvx. The [[License]] page gives an overview of the required packages and libraries that iptvx needs to build and operate. There are three ways of installing iptvx on your local system.

* Obtain a package and install in your system
* Clone the git repository and compile yourself
* Download a released tarball and compile yourself

It is generally recommended to use a pre-built package for your operating system. You should only consider compiling yourself when there is no pre-built package available for your distribution or you are planning to deploy on rare or individual architectures.

## Installing a package

Pre-built packages can be found on the [[Packages]] page and the installation should be relatively straight forward. Packages are being built automatically. Although the master branch is always considered stable and built automatically it is recommended to use a stable version instead. For RPM-based systems like SUSE the installation is done with the following line.

`rpm -i iptvx-1512331642.6d24ffc-79.1.x86_64.rpm`

If you download an RPM- oder Deb-package with your browser, it may already provide your systems package manager as a suggestion to use for the installation of the package.

## Compiling yourself