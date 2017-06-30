## EC2 Configuration

### Building ATLAS with architecture-specific optimization

Build ATLAS from source
```
sudo apt-get source atlas
sudo apt-get build-dep atlas
sudo apt-get install devscripts
cd <latest-atlas-dir>
sudo fakeroot debian/rules custom
```

Delete any existing libraries
```
sudo apt-get purge libopenblas-{base, dev}
```

Specify links to new implementation from ATLAS
```
sudo update-alternatives libblas.so.3
sudo update-alternatives liblapack.so.3
```

Install FFT packages
```
sudo apt-get install libfftw libfftw3
```

Install Python packages
```

cd /path/to/libs
sudo apt-get source python-numpy
cd python-numpy-xxx
mv site.cfg.example site.cfg
echo "[atlas]\nlibrary_dirs=/usr/lib/atlas-base/lib\ninclude_dirs=/usr/lib/atlas-base/include\natlas_libs= lapack, f77blas, cblas, atlas" >> site.cfg
sudo pip install -U pip
sudo pip install .
```

Check that linked libraries are correct
```
python -c "import numpy; numpy.show_config()"
```

### Benchmarking
