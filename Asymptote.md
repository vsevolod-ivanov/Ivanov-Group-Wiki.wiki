[Asymptote](https://asymptote.sourceforge.io/index.html) is a vector graphics language that is based on TeX, making it look extremely professional and clean! It can be used to generate 3D plots, and also has interactivity built into the images (as long as they're opened with the right software). 

# Installing Asymptote: Windows 

To install asymptote you need to have a TeX implementation working on your device first. If you don't have that already, one option is TeX Live, which you can download from [here](https://www.tug.org/texlive/). If you are on a Windows device, you should be able to download the .exe file from [here](https://sourceforge.net/projects/asymptote/). Running this file should install asymptote. There are a few other pieces that you will need to have everything running smoothly, and you can find all the requirements [here](https://asymptote.sourceforge.io/index.html). 

(Please note that I don't run on a Windows device, so there may be unanticipated issues) 

# Installing Asymptote: Mac 

Installing asymptote on a Mac is slightly less straightforward. You may follow [these directions](https://artofproblemsolving.com/wiki/index.php/Asymptote:_Macintosh) to get everything up and running, but here is the short version: 

1. Install homebrew (if you have not already). To download it, run the following command: 

```
$> cd /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

2. Install MacTeX (if you have not already). Installing MacTeX is easy if you use homebrew. Just run 

```
$> brew install --cask mactex
```

3. Install asymptote: 

```$> brew install asymptote```

# Using Asymptote: Hello World 

If everything went correctly, you should be able to read/run asymptote files now. Here are the steps to create a hello_world example to make sure everything is running smoothly: 

1. Create the file hello_world.asy using a text editor. 

2. In this file, type: label("Hello World!"); 

3. Save this file and run it using the command: asy hello_world 

4. This should run and output a file called hello_world.eps 

5. To save this as a pdf, simply add the following line to the hello_world.asy file: settings.outformat = "pdf"; 

6. Running "asy hello_world" should now output a file called hello_world.pdf. Open this with your pdf viewer, and it should have text that says "Hello World!" In Computer Modern. 

If everything is running smoothly, you can now create plots in asymptote. Note that asymptote functions similarly to the Tikz package for LaTeX. For example, every line ends with a semicolon, just like in Tikz. 

For lots of examples of how to create plots, including 3D ones, I recommend using [this tutorial](https://asymptote.sourceforge.io/asymptote_tutorial.pdf), which was used extensively to create this tutorial.