# Introduction 

The aim of this tutorial is to simulate the ground and excited state of a Nitrogen-Vacancy center. To be more precise, when we talk about the Nitrogen-Vacancy center we are talking about the $NV^{-}$ in Diamond. Replacing a Carbon-Carbon pair in the crystal forms a $NV^{0}$ center which is neutral and we add an electron to get to the desired $NV^{-}$ configuration. 

To follow this tutorial you will need to be familiar with running a job on [VASP](https://github.com/vsevolod-ivanov/Ivanov-Group-Wiki/wiki/Your-First-VASP-Run). It may also be useful to set up [VASPKIT](https://vaspkit.com/installation.html) and [VESTA](https://jp-minerals.org/vesta/en/download.html) to be able to visualize the final defect state. 

Before we proceed with the steps it would be useful to visualize the end goal. Typically when you look up the band structure of Nitrogen you will see an image like this: 


<img width="379" height="320" alt="image" src="https://github.com/user-attachments/assets/16bfbce3-00b3-4c59-badc-bcccd9cc1d8b" />

Figure 1 

Our goal is the transition from $^3A_{2}$ to $^{3}E$ and we can check the accuracy of our calculation by checking if the band gap matches the required 5.5eV. The superscript of 3 denotes the spin (2S+1) and so we need triplet states where total spin is 1. For a neutral center there are 3 valence electrons in the gap and with our charged center there should be four in the following configuration: 

<img width="614" height="410" alt="image" src="https://github.com/user-attachments/assets/a05c2d70-7251-4a56-8487-7c2d00f95a0c" />

Figure 2 

The green spin down is the electron that we shift to be able to see the transition from ground to excited state. Both configurations of the excited state are equivalent. 

The way that you will be able to see this in VASP is that the OUTCAR will have a table showing band number, energy levels and spin occupation numbers for each band. You should be able to spot which bands correspond to the band gap and the state of electrons in each of the labelled levels. We will see this in more detail further on. 

In VASP band gap calculations are first done using a PBE functional which is more computationally efficient though it tends to underestimate the band gap. The output from this calculation is then used to do a HSE calculation which is more accurate and sped up by the input from the PBE calculation. A more detailed explanation of these functionals can be found at [https://www.vasp.at/wiki/Hybrid_functionals:_formalism](https://www.vasp.at/wiki/Hybrid_functionals:_formalism). 

# Perdew-Burke-Ernzerhof (PBE) Calculation 

To run a VASP calculation you need 4 input files: INCAR,POSCAR, POTCAR, KPOINTS. The tutorial folder should contain the INCAR, KPOINTS and POSCAR files but we will go through all of them. 

The [KPOINT](https://www.vasp.at/wiki/index.php/KPOINTS) file details the bloch vectors used to sample the Brillouin zone so no changes will need to be made to it throughout the calculation. 

The [POSCAR](https://www.vasp.at/wiki/index.php/POSCAR) file tells you the configuration of the crystal. The line 
```
N C
1 214
```
tells you that our structure has 215 atoms with 1 Nitrogen and 214 Carbon. For the first calculation this contains the atomic configuration for the unrelaxed state and we will use the output from this calculation to edit POSCAR for further calculations. 

The [POTCAR](https://www.vasp.at/wiki/index.php/POTCAR) file is needed to tell the system the pseudo potentials for each atom in the structure. To generate this file first download the folder called potentials from the group directory. (Useful link: [https://github.com/vsevolod-ivanov/Ivanov-Group-Wiki/wiki/Globus-for-File-Transfer-to-from-Tinkercliffs](https://github.com/vsevolod-ivanov/Ivanov-Group-Wiki/wiki/Globus-for-File-Transfer-to-from-Tinkercliffs)). Then since we have Nitrogen and Carbon those are the POTCAR files we will need to concatenate together to generate the POTCAR file for this calculation. So for example you could be inputting the following command in the terminal to generate your POTCAR 

```
cat ~/potentials/potpaw_PBE/N/POTCAR ~/potentials/potpaw_PBE/C/POTCAR > POTCAR
```
It is important to follow the same sequence as your structure so that VASP assigns the right potentials to the right atoms. In our case this would require first the Nitrogen file then the Carbon one. 

Finally the [INCAR](https://www.vasp.at/wiki/index.php/INCAR) is where you will see the set up for the calculation. I have included the structure of the file and comments explaining the purpose of most of the lines. If there are any that are still confusing or if you want more detail, it can always be found at the [VASP wiki](https://www.vasp.at/wiki/The_VASP_Manual).

```
! initialization

System = NV-center ! we are just titling our system

ISTART = 0       ! new calculation

ICHARG = 0 ! specifies initial charge density, 0 means start from initial wavefunctions

NCORE = 8 ! No of computer cores for each orbital 

ISPIN = 2 ! Spin polarization calculations are included 


! electronic optimization

ENCUT = 400 ! Energy cutoff for the POTCAR file

ISMEAR = 0; SIGMA = 0.01 ! Default gaussian smearing with width Sigma

EDIFF = 1E-8 ! Energy difference at which it will converge

  

! ionic relaxation

IBRION =  2      ! use conjugate gradient algorithm to optimize the structure 

NSW =  500 ! max number of ionic steps 

! POTIM = 0.1      ! Step size for lattice relaxation

ISIF = 2         ! specifies the degrees of freedom for the optimization 

ADDGRID = .TRUE.

PREC= Accurate

EDIFFG = -0.0010  ! forces smaller 0.02 A/eV

  
! the section below is commented out and will be used for the HSE calculation, do not remove comments currently

### HSE06

#ALGO = Damped

#ALGO = Normal

#LSUBROT = .TRUE.

#LHFCALC = .TRUE. ! basically the parameter that specifies that a hybrid functional is being used 

#HFSCREEN = 0.2

#AEXX = 0.25

#PRECFOCK = Normal
```

Once you have all the input files you should be able to run your first calculation. It should take 45 minutes to an hour for this first calculation to run. To learn more about the theory behind the optimization algorithm you can go through this [VASP Page](https://vasp.at/wiki/Structure_optimization). 

Once the calculation has run, what you now need to do is go through the OUTCAR file to determine the number of electrons in this system. This calculation is for the $NV^{0}$ system but as mentioned earlier we want $NV^{-}$. Once you have found this number we will manually add an electron to create a charged state. To do so add the following line to the INCAR file: 

```
NELECT = <your_number>
```

Considering that we have 1 Nitrogen atom with 5 valence electrons and 214 Carbon atoms with 4 valence electrons each we would expect $214*4 + 5 = 861$ electrons so we would want to have 862 electrons in our charged vacancy. Once you have made this change run the calculation again. As a result of this you should have the files necessary for our next calculation. 

An aside: While in this calculation we are focusing on starting with $NV^{0}$ , this is because we know that the 0 charge state is most stable. In materials where we do not know the charge state we need to perform calculations with multiple charge states and create a formation energy diagram but that is outside the scope of this tutorial. 

# Heyd-Scuseria-Ernzerhof (HSE) Calculation 

For this next step, the POTCAR and the KPOINTS files will remain unchanged. 

To create the POSCAR copy the CONTCAR from our last calculation, move it to the folder for this calculation and rename it as POSCAR. 

In the INCAR, remove the hashtags from the last section to run the HSE06 algorithm. Only comment out 

```
ALGO = Normal 
```

the damped calculation will take longer. This calculation should take 4 to 5 hours. To speed it up even further you can set ISTART = 1 in the INCAR and copy the WAVECAR file from the previous calculation. This will make sure the calculation does not start from scratch. 

Once this calculation has run successfully you should be able to see the following structure in your OUTCAR file. The left side is for spin 1 and the right hand side for spin 2 so that it is easier to see the structure 

<img width="1100" height="612" alt="image" src="https://github.com/user-attachments/assets/2ce80f1f-1269-4cbb-9b61-9981405acc6a" />

Figure 3 


By looking at where the bands stop being occupied we can identify that 431, the last filled band has to be $e_x$ since we know that the last bands to be filled would be on the $e$ level, using that we can also label $a$ and $e_y$ as has been done in the figure. It is also good practice to calculate the band gap and see that it matches our expectation, which it does in this case so all good so far. However,  if we compare it to the structure we talked about in the introduction this is what a visualization would look like:  

<img width="320" height="320" alt="image" src="https://github.com/user-attachments/assets/b8f809ba-4cf3-4bb2-ab1b-072b35b97e45" />

Figure 4 

You will notice that this is different from the ground state in [Figure 2](https://github.com/user-attachments/assets/a05c2d70-7251-4a56-8487-7c2d00f95a0c). This is because this is an intermediary singlet state. The four electrons in the vacancy center have been paired together for total spin 0. What we require is the triplet ground state where there should be two more up electrons than down electrons. To specify this in VASP add the following tag to the INCAR file 

```
NUPDOWN = 2
```

The tag just specifies the difference in the number of spin up and down electrons in the configuration. Once this change has been made you can run the calculation again to get the triplet ground state as required. The output should look something like this: 

<img width="1100" height="612" alt="image" src="https://github.com/user-attachments/assets/e1dc6595-4887-4255-b7f9-11d157005300" />

Figure 5 

By looking at the band structure we can identify that the band gap is from band 430 to 432 and 1-430 are in the valence band and 432 beyond are in the conduction band. We can get a 3D visualization of the differences between these by looking at the real space wavefunction using VASPKIT and VESTA. Once you have them set up, run VASPKIT and enter command 511 for real-space wavefunctions. Then enter 1 for K-point since we only have 1. For band number pick one from each region and generate the wavefunction files for each one. Then you can open the wavefunction files using VESTA. You should be able to see something like the figure below for the band in the bandgap showing how it is localized. This particular output is for band 431 and the real wavefunction for spin up. 

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/3d132717-5fd7-40e7-9d57-ff818bbf244a" />

Figure 6 

This is what VESTA will show you along the c-axis without any modifications. However, this looks a bit different to how you might have seen a nitrogen vacancy be represented and it is kind of crowded. In the section after this we will work on cleaning this up but for now let us return back to the calculation.  

Once you have verified that you have successfully generated the ground triplet state we can create the excited state. If you look at Figure 2 we can see that to do so we need to move the green electron from what has been labelled $a$ to either $e_x$ or $e_y$ . In our case $a$ is band 430 where as $e_x$ and $e_y$ are 431 and 432. To do this in VASP we will manually set the occupation levels in the files to the structure we want them to take. To do so we make use of the tags [FERWE](https://vasp.at/wiki/FERWE) and [FERDO](https://vasp.at/wiki/FERDO) which specify the occupation numbers for spin up and spin down respectively. Before we can use these tags we need to modify ISMEAR and set it to -2 so that VASP recognizes that we will be manually setting the occupation numbers. 

For FERWE and FERDO, if we wanted to have it be so that bands 1-5 have only spin downs and bands 6-10 have only spin ups we would set 

```
FERWE = 0*5 1*5 !no spin up in first 5, all of them in next five 
FERDO = 1*5 0*5 !same concept just opposite configuration
```

Additionally, to make sure that VASP does not adjust the number of bands you can manually specify using the tag:

```
NBANDS = 10
```

Thinking about this try and figure out the commands necessary to generate the excited triplet state. Once you have done so you can compare with the correct lines mentioned below: (but it is a good exercise to try and attempt it yourself first)

```
FERWE = 432*1 108*0

FERDO = 429*1 1*0 1*1 109*0

NBANDS = 540
```

Once you have successfully made these changes to the INCAR file you can run the calculation again and at the end of it you should have the files for the excited triplet state of a charged Nitrogen vacancy center in Diamond. The files from these states can be used for further calculations regarding the properties of this defect. To double check your work the OUTCAR should have the following band structure using a similar format as before:

<img width="1100" height="454" alt="image" src="https://github.com/user-attachments/assets/7fe265b7-d2de-407a-bae7-d33d456c2391" />

Figure 7 

## VESTA Figure Manipulation 

Going back to Figure 6. We can take some steps to make this look better. Our first goal is to isolate the vacancy instead of looking at the entire crystal and the projection beyond it.

To remove the projections beyond the boundaries of the crystal go to Edit > Bonds and set to Do not search beyond boundary for all atoms. Next it will be useful to go to Properties > Atoms and in the Radius and color window change the colors for the atoms. I tried to follow a scheme seen online where Carbon is Blue and Nitrogen is Red. You mostly just want them to be high contrast and that will also help you identify where the Nitrogen is better which helps in the next step. Starting from the orientation along one of the axes use a step size of 15 degrees to be able to look at the Nitrogen and Carbon atoms in such a way that makes the vacancy center more clear. This is what my screen looked like at this step:


<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/1efd8fec-95eb-44e6-92bf-12ec58407ff5" />

Figure 8 


This is where you need to made modifications based on your own judgment so go into boundary and change parameters until you are able to isolate the Nitrogen vacancy center that can be seen in the middle of the image above. The elements we care about are being able to see the 3 carbon bonds and 1 vacancy around the nitrogen. You can also modify the color of the iso-surfaces by going into Properties > Isosurfaces, it is common to have complimentary colors so if you pick Blue the software will pick Red for the other one and so on. These steps are very variable so I am including two examples of what the final image can look like and you can edit your figures depending on what is important to see for your project. 

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/db1f2ebf-07f0-4301-9c0e-c423755e04f5" />
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/77f33d19-4f11-4e96-a4f9-9b12254a7d79" />
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/56bd14a2-9a81-4265-a16d-ed79ff280d7d" />
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/9d4b5fe9-294b-4e27-bb6c-5ac037c242dc" />

Figure 9 

## Zero-Phonon Line (ZPL) and Transition Dipole Moment (TDM)

These are the two properties that we will be focusing on in this tutorial. The zero phonon line is the difference between the ground state and excited state energies and determines the wavelength of the photon that can be absorbed by the material. To calculate this find the final converged energies for both the ground and the excited state. You can find it in the OUTCAR as the free energy in the final iteration or by looking at the end of the slurm output and taking the value in the last E column at the end of the file. Once you have found the value for each state the difference will give you the ZPL in eV. 

When a system is making a transition from one state to another it can do so through coupling between electromagnetic waves and the transition dipole moment. So the magnitude of the transition dipole moment tells you the intensity of possible photon emission and how optically bright it is. To calculate this quantity you will work with VASPKIT in the folder with your excited state. Enter 71 to go to Optical Properties, then 713 for it to calculate using the WAVECAR file then 3 and it should generate files with the values separated by spin.

We can check our work by consulting a reference [https://www.degruyterbrill.com/document/doi/10.1515/nanoph-2019-0154/html?lang=en](https://www.degruyterbrill.com/document/doi/10.1515/nanoph-2019-0154/html?lang=en), the ZPL is expected to be 637 nm (1.945 eV) and the transition dipole moment should be close to 4.33 Debye. 

If you have any questions, corrections or suggestions regarding this tutorial feel free to reach out at: farihah@vt.edu