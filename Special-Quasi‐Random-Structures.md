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

# Installing ATAT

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

2. Find the location where the installation is taking place using the `pwd` command. Use vim to change the first line of the makefile to point to the location of your build directory. Open the file using `vim makefile` and change the first line to: 

```
BINDIR=/home/path/to/my/directory/username/Code/atat/build/
```

Remember to save using `:wq`!


3. Make sure you are in the main folder (.../atat/), run the following commands to install ATAT:

```
make -j 10
```
```
make install
```

4. Now that the code is installed, we need to add it to your path. Open your bashrc file with `vim ~/.bashrc` and add the line: 

```
export PATH=/home/path/to/my/directory/username/Code/atat/build:$PATH
``` 

After you have saved and exited, reload bashrc using the command `source ~/.bashrc`.

5. Test your installation by running the command:

```
mcsqs
```

This should bring up a list of options.

# Installing sqs2poscar

1. Navigate back to the root of your `Code` directory, and run the following commands to download `sqs2poscar`

```
git clone https://github.com/c-niu/sqs2poscar.git
```
```
cd sqs2poscar
```

2. Now we need to modify the installation. Open the file with `vim sqs2poscar` and add the following two lines to the beginning:

```
#include <cstring>
#include <stdlib.h>
```

Make sure to save with `:wq`

3. Compile sqs2poscar. On Tinkercliffs you may need to load the appropriate module.

```
c++ ./sqs2poscar.cpp -o ./sqs2poscar
```

4. Open your bashrc file and add the following line to add sqs2poscar to your path:

```
export PATH=/home/path/to/my/directory/username/Code/sqs2poscar:$PATH
```

Remember to save using `:wq`!


# Generating Random Structures

Here as an example, we will generate SQS for a random alloy of FCC iron manganese (FeMn). We will create a 32-atom supercell with ~20% Mn (7 atoms) and ~80% Fe (25 atoms). Make a new directory which contains the file `rndstr.in` containing the structure:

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

The first three lines contain the unit cell vectors. It is not necessary to use the exact values of the lattice vectors in nanometers/Angstroms, this will be fixed later. In fact, it is better to use unit vectors since you will soon need to define a cutoff radius for nearest & next-nearest neighbors. The next three lines is the unit cell in terms of the unit cell vectors. The remaining lines are the positions of the atoms, as well as the concentrations of the atoms at each site. **IMPORTANT!! The concentration of each atom must be an integer when multiplied by the total number of atoms in the supercell we will create!**

You will also need to create the file `sqscell.out` which contains the supercell structure:

```
1
2 0 0
0 2 0
0 0 2
```

Here we are creating a 2 x 2 x 2 supercell structure, which will have 8 unit cells. Since each unit cell has 4 atoms, there will be a total of 32 atoms. Now we will use `mcsqs` to generate several different SQS for which we can perform calculations and then average the final results. First, generate the correlations:

```
corrdump -l=rndstr.in -ro -noe -nop -clus -2=1.1 -3=1.1 -4=1.1
```

This will compute the 2-atom, 3-atom, and 4-atom correlations up to third-nearest neighbors. Now you can run `mcsqs` to generate randomized structures. Use the `-sd` tag to pass a seed to the random number generator - this way the SQS you get will likely be unique. 

```
mcsqs -rc -ip=1 -sd=4 &
```
```
mcsqs -rc -ip=2 -sd=127 &
```
```
mcsqs -rc -ip=3 -sd=133 &
```
```
mcsqs -rc -ip=4 -sd=456 &
```

These calculations will keep running until they are terminated. You can check the progress of all of them simultaneously by checking the `bestcorr#.out` files:

The `Objective_function= ...` line in each file should be the same. If they are not the same, let them run longer. Once you are satisfied that all of the structures have converged, make sure to kill all of the running mcsqs instances using the `jobs` and `kill` commands:

```
jobs
```
```
kill %1
```

The `kill %` command should be run once for each mcsqs instance you launched before, with the corresponding number you see from the `jobs` command. You can now convert the structures to the VASP POSCAR format using `sqs2poscar bestsqs.out`. 

It is possible to automate these steps using scripts. For example, you can run 10 instances of mcsqs at a time using the command:

```
for i in {1..10}; do (mcsqs -rc -ip="$i" -sd="$i" &); done
```

Note that you will need to use the `ps` command to find the running processes and kill them each manually, since they won't terminate on their own. Once the SQS are ready, process all of the outputs into POSCAR form:

```
for i in {1..10}; do sqs2poscar bestsqs$i.out; done
```

Rename all of the files:

```
for i in {1..10}; do mv bestsqs$i.out-POSCAR myname_POSCAR$i.vasp; done
```

You can also replace the lattice parameter inside of each POSCAR file using the `sed` command:

```
sed -i 's/xxx/3.5/g' myname_POSCAR*.vasp
```

# VASP calculation details

When running a non-collinear magnetic calculation, you need to set the correct orientation for the spin of each atom. For example, for FeMn, this can be done with the following python script `makeMAGMOM.py` , which generates different magnetic configurations:

```
import sys
import numpy as np
import os

def readPOSCAR(datfile):
    with open(datfile, 'r') as f: data = f.readlines()

    natom = int(sum([float(x.strip()) for x in data[6].split()] ))
    lat = np.zeros((3,3))
    cords = np.zeros((natom,3))
    for i in range(3): lat[i,:] = [float(x.strip()) for x in data[i+2].split()]
    for i in range(natom): cords[i,:] = [float(x.strip()) for x in data[i+8].split()]

    return natom, lat, cords

n, gvec, a = readPOSCAR(sys.argv[1])
m = int(sys.argv[2]) #magtype
#magtypes: 0 = FF, 1 = 1Q, 2 = 2Q, 3 = 3Q

magtypes = np.array([
    ["    0.0    0.0    1.0 \ \n","    0.0    0.0    1.0 \ \n","    0.0    0.0    1.0 \ \n","    0.0    0.0    1.0 \ \n"],
    ["    0.0    0.0    1.0 \ \n","    0.0    0.0   -1.0 \ \n","    0.0    0.0   -1.0 \ \n","    0.0    0.0    1.0 \ \n"],
    ["    1.0    1.0    0.0 \ \n","    1.0   -1.0    0.0 \ \n","   -1.0    1.0    0.0 \ \n","   -1.0   -1.0    0.0 \ \n"],
    ["    1.0    1.0    1.0 \ \n","    1.0   -1.0   -1.0 \ \n","   -1.0    1.0   -1.0 \ \n","   -1.0   -1.0    1.0 \ \n"]])

ctypes = np.array([
    ["0  0  1   ","0  0  1   "," 0  0  1   "," 0  0  1   "],
    ["0  0  1   ","0  0 -1   "," 0  0 -1   "," 0  0  1   "],
    ["1  1  0   ","1 -1  0   ","-1  1  0   ","-1 -1  0   "],
    ["1  1  1   ","1 -1 -1   ","-1  1 -1   ","-1 -1  1   "]])


types = np.array([[0.0,0.0,0.0],[0.0,0.5,0.5],[0.5,0.0,0.5],[0.5,0.5,0.0]])

output = "\n\n MAGMOM = \ \n"
outputC = "M_CONSTR ="
for i in range(n):
    xyz = gvec[0,:]*a[i,0]+gvec[1,:]*a[i,1]+gvec[2,:]*a[i,2]

    for j in range(3):
        while xyz[j] >= 1.0: xyz[j]-=1.0

    atype = 4
    mindist = 1.0
    for j in range(4):
        if mindist > np.linalg.norm(xyz - types[j]):
            mindist = np.linalg.norm(xyz - types[j])
            atype = j
    output += magtypes[m,atype]
    outputC += ctypes[m,atype]

print(output + "\n\n" + outputC)
```

This script can be run using the following command, where the last number designates the magnetic phase (0=ferromagnetic, 1=1Q, 2=2Q, 3=3Q):

```
python makeMAGMOM.py POSCAR 1
```







