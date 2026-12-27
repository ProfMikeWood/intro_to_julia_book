# Installing Julia

## Download Miniconda
There are a few ways to install Julia for use on your machine. One convenient way is to use miniconda, a pared-down version of Anaconda that allows you to install new packages as you need them. Miniconda's base installation includes Python (the programming language) and conda (the package manager) but you can create conda environments for any programming language.

To download Miniconda, navigate to https://docs.conda.io/en/latest/miniconda.html and choose a Conda Installer that pertains to your system. For Windows machines, the majority of machines are 64-bit. For MacOS, choose the pkg file which pertains to your chip (see [HERE](https://support.apple.com/en-us/HT211814)).


## Set up a conda environment
After you have downloaded miniconda, set up a conda environment. Begin by opening up a terminal of your choice. On Windows, you can open the "Anaconda Prompt" application by searching for it in the start menu. On Mac, you can open a standard Terminal in the Applications/Utilities directory. 

With your terminal open, create a conda environment called `cs185c` using the following command:

```
conda create --name cs185c
```

By default, conda will automatically activate a "base" environment on your machine. To disable this behavior, you may want to run the following:
```
conda config --set auto_activate_base false
```

Now, activate your environment as follows:
```
conda activate cs185c
```

Every time you use your environment, you will need to activate it from the command line.

Next, download the pertinent modules required for this course:

```
conda install julia
conda install jupyterlab
```

## Prepare Julia for use in Jupyter Notebooks

Finally, configure your environment to use in a jupyter notebook. 

Open up the julia REPL (Read–Eval–Print Loop) using the following command:

```
julia
```

Then, hit `]` to enter package mode and run the following command:

```
]
add IJulia
```

Then, press `Backspace` or `Delete` to leave package mode.

```
using IJulia
IJulia.installkernel(
    "Julia cs185c",
    "--project=@."
)
```

Then, `exit()`.





