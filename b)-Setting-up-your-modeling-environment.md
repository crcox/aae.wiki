# Download all the code
Pick a directory on your computer where you want to store the code for this modeling project. Go there in the terminal. Once there, run the following commands:

```
git clone https://github.com/crcox/lens.git
git clone https://github.com/crcox/lensapi.git
git clone https://github.com/crcox/condortools.git
git clone https://github.com/crcox/aae.git
```

# Install the code (so that Python can find it from anywhere on your system)
The previous step will have created 4 new directories in your current directory: `lens`, `lensapi`, `condortools`, and `aae`. Go into `lensapi`, `condortools`, and `aae`, and within each run the following command:

```
python setup.py develop --user
```

# Troubleshooting
## I get errors with all of the first commands!
This probably means you do not have `git`. Try running:

```
git --version
```

If that returns an error, `git` is not installed, or is not installed properly. Go here [https://git-scm.com/download] and follow the link for your operating system. Download what ever is the latest version and try to install it. On Mac, that latest version may appear to be for Mavericks... but it will work with later versions (confirmed with Sierra).
