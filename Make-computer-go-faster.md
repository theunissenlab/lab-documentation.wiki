## CPU

One way to improve your performance is to take advantage of multithreading. The default numpy backend is not multithreaded and can only take advantage of one core. You can try to install numpy with a different backend that supports multithreading but I haven't got this to work yet.

* Seems to be problematic sometimes. I will try to follow the steps here and report back: https://hunseblog.wordpress.com/2014/09/15/installing-numpy-and-openblas/

## GPU

Some of our computers are equipped with nice GPUs.

### Installing CUDA

TODO

### Python

Several options for taking advantage of the GPU through python

#### tensorflow-gpu

#### gnumpy

From inside your project directory (and virtualenv if you are using it)
```
git clone https://github.com/cudamat/cudamat.git
pip install ./cudamat
pip install gnumpy
```
```
$ python
>>> import numpy as np
>>> imporg gnumpy as gpu
>>> a = np.random.random(size=(100000, 100000))
>>> b = np.random.random(size=(100000, 100000))
>>> a_gpu = gpu.garray(a)
>>> b_gpu = gpu.garray(b)
>>> result = a_gpu.dot(b_gpu).as_numpy_array()
```

[http://www.cs.toronto.edu/~tijmen/gnumpyDoc.html](http://www.cs.toronto.edu/~tijmen/gnumpyDoc.html)

#### pycuda

