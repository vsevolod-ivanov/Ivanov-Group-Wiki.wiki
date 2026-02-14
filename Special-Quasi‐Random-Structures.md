# About 

This is a tutorial that describes how to generate special quasirandom structures (SQS). SQS are supercell structures of a disordered compound that mimic the first few radial correlation functions of a truly random compound, better than one would get when simply choosing occupations of the lattice probabilistically. To learn more, please read the original paper on special quasirandom structures: [Phys. Rev. Lett. 65, 353 (1990)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.65.353) 

In this tutorial you will learn how to generate SQS structures using the ATAT code and port them into the VASP POSCAR format.

# Prerequisites

You will need tcsh. To install:

```
sudo apt-get upgrade
sudo apt-get install tcsh make g++
```

# Instructions 

1. Download the latest version of ATAT here: [https://axelvandewalle.github.io/www-avdw/atat/](https://axelvandewalle.github.io/www-avdw/atat/).

2. Navigate to your desired folder (ex: a "Code" folder in your TinkerCliffs home directory) and put the tar file you downloaded into this directory. Run the following commands : 

```
tar xvzf atat3_50.tar.gz
cd atat
mkdir build
```

2. Find the location where the installation is taking place using the `pwd` command. Use vim to change the first line of the makefile to point to the location of your build directory `-> BINDIR=/home/path/to/my/directory/username/Code/atat/build/`. Remember to save using `:wq`!

```
vim makefile
```

3. Make sure you are in the main folder (.../atat/), run the following commands to install ATAT:

```
make -j 10
make install
```

4. Now that the code is installed, we need to add it to your path. Open your bashrc file with `vim ~/.bashrc` and add the line: `export PATH=/home/path/to/my/directory/username/Code/atat/build:$PATH`. After you have saved and exited, reload bashrc using the command `source ~/.bashrc`.

5. 
