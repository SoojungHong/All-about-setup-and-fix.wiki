### (solution) 

libmpich-dev and python3-dev packages should be installed. 

Do following commands.

sudo apt-get update -y

sudo apt-get install -y libmpich-dev

sudo apt-get install -y python3-dev 

sudo apt install python3-mpi4py

Then inside the PyCharm terminal : pip install mpi4py 


### (reference) 


1. Check this site 

https://askubuntu.com/questions/1288124/how-to-remove-conflicting-nvidia-packages-and-unmet-dependencies

2. 

https://pypi.org/project/mpi4py/

in this page, it specify how to install python3-mpi4py

On Ubuntu Linux and Debian Linux systems, binary packages are available for installation using the system package manager:

$ sudo apt install python3-mpi4py

Note that on Ubuntu/Debian systems, the mpi4py package uses Open MPI. To use MPICH, install the libmpich-dev and python3-dev packages (and any other required development tools). Afterwards, install mpi4py from sources using pip.

https://zoomadmin.com/HowToInstall/UbuntuPackage/libmpich-dev