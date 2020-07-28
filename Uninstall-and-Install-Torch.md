When you see an error : OSError: [WinError 126] The specified module could not be found

1. Uninstall torch 
pip uninstall torch 

2. Install torch
pip install torch==1.5.0+cpu torchvision==0.6.0+cpu -f https://download.pytorch.org/whl/torch_stable.html

