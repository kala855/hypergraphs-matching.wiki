Welcome to the hypergraphs-matching wiki!
# Instalación de pycuda para paralelizacioón con python.

primero se debe descargar el paquete 

* [Download pycuda](https://pypi.python.org/pypi/pycuda).
```commands
$ tar xfz pycuda-VERSION.tar.gz
```

Instalar ****numpy****
```
$ cd pycuda-VERSION
$ su -c "python distribute_setup.py" # this will install distribute
$ su -c "easy_install numpy" # this will install numpy using distribute
```

****Build pycuda****
```
$ cd pycuda-VERSION # if you're not there already
$ python configure.py --cuda-root=/where/ever/you/installed/cuda
$ su -c "make install"
```
****test pycuda****

```
$ cd pycuda-VERSION/test
$ python test_driver.py
```

poner en las ultimas líneas del bashrc

* $ export PATH=/usr/local/cuda-7.5/bin:$PATH
* $ export LD_LIBRARY_PATH=/usr/local/cuda-7.5/lib64:$LD_LIBRARY_PATH



