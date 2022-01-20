setup 

1. Ubuntu 18.04 - don't install 19 since pycharm has a problem with it 

2. Pycharm installation works 

sudo snap install pycharm-community --classic

3. install GPU driver

3.1 check GPU type 

 $ sudo lshw -C display

 *-display                 

       description: VGA compatible controller
       product: GP102 [TITAN Xp]
       vendor: NVIDIA Corporation
       physical id: 0
       bus info: pci@0000:17:00.0
       version: a1
       width: 64 bits
       clock: 33MHz
       capabilities: pm msi pciexpress vga_controller bus_master cap_list rom
       configuration: driver=nouveau latency=0
       resources: irq:55 memory:b4000000-b4ffffff memory:a0000000-afffffff memory:b0000000-b1ffffff ioport:7000(size=128) memory:b5000000-b507ffff
 
 *-display

       description: VGA compatible controller
       product: GP102 [TITAN Xp]
       vendor: NVIDIA Corporation
       physical id: 0
       bus info: pci@0000:65:00.0
       version: a1
       width: 64 bits
       clock: 33MHz
       capabilities: pm msi pciexpress vga_controller bus_master cap_list rom
       configuration: driver=nouveau latency=0
       resources: irq:64 memory:d7000000-d7ffffff memory:c0000000-cfffffff memory:d0000000-d1ffffff ioport:b000(size=128) memory:c0000-dffff


4. from Software Update, choose Nvidia driver 390 


5. setup cuda toolkit 

sudo apt install nvidia-cuda-toolkit

soojung@soojung-X299-UD4:~$ nvcc --version

nvcc: NVIDIA (R) Cuda compiler driver

Copyright (c) 2005-2017 NVIDIA Corporation

Built on Fri_Nov__3_21:07:56_CDT_2017

Cuda compilation tools, release 9.1, V9.1.85


5.1 To uninstall, use following command 

sudo apt-get remove --auto-remove nvidia-cuda-toolkit


5.2 to install CUDA 9.2 or higher version such as 10.1 

Follow here > https://www.pugetsystems.com/labs/hpc/How-to-install-CUDA-9-2-on-Ubuntu-18-04-1184/

these are instructions to follow > 

wget http://developer.download.nvidia.com/compute/cuda/10.1/Prod/local_installers/cuda_10.1.243_418.87.00_linux.runsudo sh 

cuda_10.1.243_418.87.00_linux.run

Soojung Memo > installing cuda 10.1 failednvcc 


6. Installation of PyTorch 

If you install PyTorch, CuDNN and all other libraries will be installed. 


Problem Fix : 

problem 1 > pytorch-sparse problem

https://pytorch-geometric.readthedocs.io/en/latest/notes/installation.html


7. also need to install torch_scatter

8. Need to set path in .bashrc 

$sudo gedit .bashrc 

export PATH=/usr/local/cuda/bin:$PATH

export CPATH=/usr/local/cuda/include:$CPATH

export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH

export DYLD_LIBRARY_PATH=/usr/local/cuda/lib:$DYLD_LIBRARY_PATH


