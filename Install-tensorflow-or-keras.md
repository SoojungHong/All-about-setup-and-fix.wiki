## One way to install tensorflow 

> python3 -m pip install --upgrade https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-1.12.0-py3-none-any.whl

or 

> pip install --upgrade https://storage.googleapis.com/tensorflow/windows/cpu/tensorflow-0.12.0rc0-cp35-cp35m-win_amd64.whl


## When Keras and Tensorflow version don't match, you might need to downgrade keras version
> pip install keras==2.3.1

## when simple install (with pip install keras) doesn't work, do follow or maybe specify the version as well
> python -m pip install keras==2.3.1 



## launch tensorboard 
>  python -m tensorboard.main --logdir=<path to log file> --port=6006