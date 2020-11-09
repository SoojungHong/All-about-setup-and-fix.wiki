********************
error situation : Your code has 'import torch' but 'pip install torch' doesn't work with following error. 

when you install torch with 'pip install torch' and you have following error 
(error) 
 ModuleNotFoundError: No module named 'tools.nnwrap'
********************

(solution)
maybe you need to uninstall torch first. 
check the python version by >>python --version

first, go to here https://pytorch.org/get-started/locally/

second, do command like following 
>pip install torch===0.1.2 torchvision===0.5.0 -f https://download.pytorch.org/whl/torch_stable.html

---> If these steps don't work, go to project setting and project interpreter and manually install from this menu.
And check the python version and whether it is for 64bit or 32bit, it should be 64bit version python

