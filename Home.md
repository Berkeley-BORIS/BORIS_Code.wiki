Welcome to the BerkeleyVisionStats wiki!

## General git commands

Note: navigate to repository local directory

git help: lists main git commands

git help xxx: man file for that command

git clone url: clone github repository

git status: tells you if you have anything to commit, and which branch you are on

git branch: lists all current branches

git branch xxx: create a branch

git branch -d xxx: delete a branch

git checkout xxx: check out that branch

git checkout -b xxx: creates and checks out new branch

git add xxx: add files to tracking

git commit -m "xxx": commit tracked changes with a message

git commit -a -m "xxx": adds all tracked and modified files automatically before commit
 
git push origin xxx: push edits in branch to repo

git pull: pull from repo

## Anaconda/Conda

Anaconda is the python distribution that we use, comes with most modules a scientist might want to use
Conda is a tool downloaded as part of the Anaconda distribution. It lets you set up virtual environments that are isolated from the rest of your system. It also makes it easy to install all of the dependencies you need on a new machine.


### commands

conda info: information about your installation

conda info -e: lists conda environments

conda list: lists the packages installed in the current environment

conda config --add channels bwsprague: add Bill's conda channel

conda create -n XXX ipython ipython-notebook ipython-qtconsole: example call to create a new environment (XXX) with the ipython stuff

conda create -n boris --file=conda_requirements.txt: do from BORIS code directory to create boris anaconda environment

source activate XXX: activate your new environment (must be in bash, run first in terminal)

conda install boris: installs boris and all dependencies to the current environment

python setup.py install: shouldn't need anymore once on binstar

if developing code, python setup.py develop

source deactivate: return to basic terminal

conda remove --all -n XXX: erasing that environment
## Usage

data for gaze positions is in the separate BerkeleyVisionStatsGazeData repo:
https://github.com/eacooper/BerkeleyVisionStatsGazeData