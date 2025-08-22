_Written by Makena Kaiman ([makenakaiman@vt.edu](mailto:makenakaiman@vt.edu))_

# What is a virtual environment?

A virtual environment, more specifically a Python virtual environment, is essentially a separate space where you can install Python packages and run code without affecting your system as a whole or interfering with other projects. 

These environments become pretty useful as your tasks advance and we need to worry about separate calculations on VASP simulations.

Although a virtual environment lives in a directory, it’s different from just a regular folder. It contains its own copy of the Python interpreter along with an isolated location for installing packages. 

Another important thing about virtual environments is that they must be activated. This is good because it keeps things separate, and you will always know when you have an environment activated, but you will also always have to remember to activate it before running code or installing packages and to deactivate it when you’re done.

# Creating a virtual environment

1. Navigate to your project directory.
2. Create the environment using this command (replacing “myenv” with whatever name you want to call the environment): 

```
python3 -m venv myenv
```

This will create a folder called myenv with an isolated Python environment.

# Activating a virtual environment

Again, for either of these, you will replace “myenv” with whatever you named the environment you’d like to activate. Activation command for Linux/macOS:

```
source myenv/bin/activate
```
*OR*
```
source activate myenv
```

### Activation command for Windows (PowerShell)

.\myenv\Scripts\Activate.ps1

To know that the activation worked, your terminal prompt will change, and you will see something like (myenv) at the start of the command line. This means Python will now use packages from that environment only.

## Deactivating a virtual environment

Simply type *deactivate* to deactivate the environment. 😎