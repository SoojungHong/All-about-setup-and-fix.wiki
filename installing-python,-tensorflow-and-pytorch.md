It is super annoying when installing tensorflow throw many errors. 
The reason is that the version of python, tensorflow and pytorch should be compatible. 
And often 'pip install xxx' or selecting + button from PyCharm don't work. So, you need to use specific version's URL. 

1. current python is 3.6.2 

The installation of python is following : https://www.python.org/downloads/release/python-362/


2. Set the path of installed python directory 

Add the path : C:\Users\shong\AppData\Local\Programs\Python\Python36


3. For pip, set the path 

C:\Users\shong\AppData\Local\Programs\Python\Python36\Scripts


4. Install tensorflow 2.4.1 

(do check how to install specific version of tensorflow) 


5. Install pytorch with following command. 

pip install torch==1.8.1+cpu torchvision==0.9.1+cpu torchaudio===0.8.1 -f https://download.pytorch.org/whl/torch_stable.html


https://pytorch.org/get-started/locally/

