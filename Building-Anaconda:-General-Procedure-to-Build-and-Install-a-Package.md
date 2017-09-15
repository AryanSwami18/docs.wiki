# General Procedure to Build and Install a Package

Use the procedures provided in this page to build an Anaconda package. You must complete these procedures on each package that you want to build.

This page provides the general steps to build an Anaconda package on IBM Z for the following distribution:

*   Ubuntu (16.04)
*   RHEL (7.3)
*   SLES (12 SP2)

_**Notes:**_

* _The Python version must use `major.minor` (<x.y>) format. For example, 3.6, 3.5, or 2.7._

* _The procedures that are documented here use the basic conda-build functionality. For more information about advanced conda-builds, see the official documentation at https://conda.io/docs/building/build.html._

* _Complete the build procedures by using a user role with standard permissions, unless otherwise specified._

* _The `/<source_root>/` directory that is mentioned in the procedures is a temporary writable directory. You can place the directory at any location that you want._

## 1. Checking whether a package can be installed without building

Some packages can be installed with `conda install` directly without being rebuilt on IBM Z. To see if a specific Anaconda package needs rebuild, check the following package lists:

   * [Packages start with letters from A to G](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(A~G))
   * [Packages start with letters from H to P](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(H~P))
   * [Packages start with letters from Q to Z](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(Q~Z))

If an Anaconda package does not need a rebuild, you can install it into any virtual environment directly using the following commands.

```
conda install <package-name>=<version> -n <environment_name>
```

Then you can save the package in the local repository to avoid repeating the downloading process.

```shell
cp /<source_root>/miniconda3/pkgs/<package-name>-<version>_<build>.tar.bz2 /<source_root>/miniconda3/conda-bld/linux-64
conda index /<source_root>/miniconda3/conda-bld/
```

If an Anaconda package does not need a rebuild, skip the rebuild process, i.e., step 2, 3, 4 and 5, and verify the package in the [verifying the package installation](#6-verifying-the-package-installation) section.

Otherwise if the rebuild process is necessary, please continue to step 2, [acquiring the recipe of the package](#2-acquiring-the-recipe-of-the-package).

## 2. Acquiring the recipe of the package

To build a package from scratch, the first thing to do is to obtain its building recipe. In this section, we introduce four approaches to obtain a recipe for a package. In the the following package lists, we have summarized the effective approach of getting the recipe for each package. You can follow the instruction in the link and the section below the links to get the recipe of your desired package.

   * [Packages start with letters from A to G](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(A~G))
   * [Packages start with letters from H to P](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(H~P))
   * [Packages start with letters from Q to Z](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(Q~Z))

### 2.1 conda skeleton pypi recipe

   Run the following commands to get the recipe.
   *  Python 2.7, 3.5
      ```
      conda skeleton pypi <package-name> --python-version <x.y> --version <version>
      mv <package-name> <package-name-recipe>
      ```
   *  Python 3.6
      ```
      conda skeleton pypi <package-name> --version <version>
      mv <package-name> <package-name-recipe>
      ```

### 2.2 Anaconda tarball recipe

To create a recipe by using the Anaconda package tarball, complete the following steps:

1. To get the Anaconda package tarball, run the following commands to install the package in a temporary environment:

   ```
   conda create -n temp_env <package-name>=<version> python=<x.y>
   conda env remove -n temp_env -y
   ```

   The tarball is extracted automatically as an exploded packages in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory.

2. Search for the `info` folder in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory.
  
   Complete any one of the following steps:
  
   * If a `recipe` directory exists, you can use it as the recipe:
  
      ```
      ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
      cp -r /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe <package-name-recipe>
      ```
  
    * If a tarball `recipe.tar` exists in the `info` folder, you can extract it and use it as the recipe:
  
      ```
      ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
      tar xvf /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe.tar -C .
      mv recipe <package-name-recipe>
      ```

### 2.3 conda-forge tarball recipe

  [conda-forge](https://conda-forge.org/) is a community led collection of recipes, build infrastructure and distributions for the conda package manager. To create a recipe by using the conda-forge package tarball, complete the following steps:

1. To get the Anaconda package tarball, run the following commands to install the package in a temporary environment:

   ```
   conda create -n temp_env <package-name>=<version> python=<x.y> -c conda-forge
   conda env remove -n temp_env -y
   ```

   The tarball is extracted automatically in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory.

2. Search for the `info` folder in the `/<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/` directory.
  
*  If a `recipe` directory exists, you can use it as the recipe:
  
   ```
   ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
   cp -r /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe <package-name-recipe>
   ```
  
*  If a tarball `recipe.tar` exists in the `info` folder, you can extract it and use it as the recipe:
  
   ```
   ls /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info
   tar xvf /<source_root>/miniconda3/pkgs/<package-name>-<version>-py<xy>_<build>/info/recipe.tar -C .
   mv recipe <package-name-recipe>
   ```

### 2.4 conda-recipes recipe

  If the recipe exists at https://github.com/conda/conda-recipes, you can use the recipe:

  **Note:** If the repository has been cloned before, the cloning step can be skipped.

  ```
  git clone https://github.com/conda/conda-recipes
  cp -r conda-recipes/path/to/<package-name> <package-name-recipe>
  ```

## 3. Making changes to the recipe if needed

Follow the instructions in the package list bellow to make changes to the recipe of your desired package if needed:

   * [Packages start with letters from A to G](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(A~G))
   * [Packages start with letters from H to P](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(H~P))
   * [Packages start with letters from Q to Z](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-Packages-list-(Q~Z))

## 4. Building the package from the recipe

Run the following command to build the package.
```
conda build --python <x.y> <package-name-recipe>
```

If you encounter any error during the building process, please first refer to the [troubleshooting section in the Anaconda tutorial of building conda packages with conda skeleton](https://conda.io/docs/build_tutorials/pkgs.html#troubleshooting) or the [general conda-build troubleshooting page](https://conda.io/docs/troubleshooting.html).

## 5. Installing the package in virtual environments

Complete the following steps to install the package in a virtual environment:
1. Run the following command to search for the package in the local repository:
  
   ```
   conda search -c file://<source_root>/miniconda3/conda-bld --override-channels <package-name>
   ```

2. Run the following command to install the package into a virtual environment:
  
   ```
   conda install -n <environment-name> <package-name>=<version>
   ```

## 6. Verifying the package installation

Complete the following steps to verify the package in a virtual environment:
1. Activate that environment:

   ```
   source activate <environment-name>
   ```

2. Test your use case in that virtual environment.
