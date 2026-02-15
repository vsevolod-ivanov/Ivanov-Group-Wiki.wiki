# About 

This is a tutorial that describes how to generate special quasirandom structures (SQS). SQS are supercell structures of a disordered compound that mimic the first few radial correlation functions of a truly random compound, better than one would get when simply choosing occupations of the lattice probabilistically. To learn more, please read the original paper on special quasirandom structures: [Phys. Rev. Lett. 65, 353 (1990)](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.65.353) 

In this tutorial you will learn how to generate SQS structures using the ATAT code and port them into the VASP POSCAR format. Additional information can be found in this [Tutorial](https://implant.fs.cvut.cz/atat-mcsqs/) and this [Other Tutorial](https://github.com/CMSLabIITK/SQS_generation). The ATAT website also provides a [Manual](https://axelvandewalle.github.io/www-avdw//atat/manual/manual.html). More [Info](https://cniu.me/2017/08/05/SQS.html).

# Prerequisites

You will need tcsh. To install:

```
sudo apt-get upgrade
```
```
sudo apt-get install tcsh make g++
```

# Installation 

1. Download the latest version of ATAT here: [https://axelvandewalle.github.io/www-avdw/atat/](https://axelvandewalle.github.io/www-avdw/atat/).

2. Navigate to your desired folder (ex: a "Code" folder in your TinkerCliffs home directory) and put the tar file you downloaded into this directory. Run the following commands : 

```
tar xvzf atat3_50.tar.gz
```
```
cd atat
```
```
mkdir build
```

2. Find the location where the installation is taking place using the `pwd` command. Use vim to change the first line of the makefile to point to the location of your build directory `-> BINDIR=/home/path/to/my/directory/username/Code/atat/build/`. Remember to save using `:wq`!

```
vim makefile
```

3. Make sure you are in the main folder (.../atat/), run the following commands to install ATAT:

```
make -j 10
```
```
make install
```

4. Now that the code is installed, we need to add it to your path. Open your bashrc file with `vim ~/.bashrc` and add the line: `export PATH=/home/path/to/my/directory/username/Code/atat/build:$PATH`. After you have saved and exited, reload bashrc using the command `source ~/.bashrc`.

5. Test your installation by running the command:

```
mcsqs
```

This should bring up a list of options.

# Generating Random Structures

Here as an example, we will generate SQS for a random alloy of FCC iron manganese (FeMn). We will create a 64-atom supercell with ~20% Mn (14 atoms) and ~80% Fe (40 atoms). Make a new directory which contains the file `rndstr.in` containing the structure:

```
1.00000000 0.00000000 0.00000000
0.00000000 1.00000000 0.00000000
0.00000000 0.00000000 1.00000000
1 0 0
0 1 0
0 0 1
0.00000000 0.00000000 0.00000000 Mn=0.21875, Fe=0.78125
0.50000000 0.50000000 0.00000000 Mn=0.21875, Fe=0.78125
0.00000000 0.50000000 0.50000000 Mn=0.21875, Fe=0.78125
0.50000000 0.00000000 0.50000000 Mn=0.21875, Fe=0.78125
```

The first three lines contain the unit cell vectors. It is not necessary to use the exact values of the lattice vectors in nanometers/Angstroms, this will be fixed later. In fact, it is better to use unit vectors since you will soon need to define a cutoff radius for nearest & next-nearest neighbors. 
