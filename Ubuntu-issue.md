### When the display resolution changes

우분투가 갑자기 큰 레졸루션으로 바뀌고 컴퓨터가 다운 되는 문제를 해결하려면. 

normal display distribution is 1920 x 1080 and it becomes smaller resolution

The reason was because of installing ubuntu update, it affected to graphics driver (i.e. NVIDIA driver) 
The best is installing the Nvidia graphic card driver newly. 
1. donwload the NVIDIA driver fit with my machine. 

my machine specification : 

Ubuntu 18.04.6 LTS, 

NVIDIA TITAN XP 

GP 102 ,

NVIDIA driver 525 is recommended. 

Download .run file from Nvidia site 

2. Install the .run file as following site. 

https://www.nvidia.in/Download/index.aspx?lang=en-in

https://gist.github.com/hangsong/c0c3839ebfea7b683287db539785bc10#install-nvidia-graphics-driver-via-runfile


cd ~

chmod +x NVIDIA-Linux-x86_64-367.44.run

sudo ./NVIDIA-Linux-x86_64-367.44.run --dkms -s



