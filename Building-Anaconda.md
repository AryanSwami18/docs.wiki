# Building Anaconda

**Note:** These build instructions are no longer maintained.

[Anaconda](https://anaconda.org/) is an easy-to-install free package manager, environment manager, Python distribution, and collection of various open source packages.

1. Since most packages contains x86_64 binaries, it is better to build and install Miniconda, a mini version of Anaconda that includes just conda, its dependencies, and Python.
   *  [Building Miniconda 3](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Building-Miniconda-3)

2. Then build the mandatory packages to get full functionalities of Anaconda.
   *  [Building Mandatory Packages](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Mandatory-Packages)

3. Finally please follow the general procedure to build individual packages.
   *  [General Procedure to Build and Install a Package](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package)