Welcome to the BremertonRoundTrip wiki!

AJR Notes on getting the RoundTrip installed and running
### installation notes

1. Mac laptop
2. macports or pip installs of typical code: python, fftw, blas etc...

### randomfield

1. install randomfield with "pip install --user randomfield"
2. use GaussianRandomFieldGeneration ipython notebook
3. delta: is the Gaussian random field, but note that there is no growth of structure here
4. light cone physical density now includes the growth function
5. I have questions about the Newtonian potential - looks very smooth?

### fastcat

1. https://github.com/slosar/fastcat
2. need galsim!
3. need tmv:  
   https://github.com/rmjarvis/tmv/releases  get zip file of version 0.72 - doesn't work on Mac yet
   try old googlecode repo:  svn checkout http://tmv-cpp.googlecode.com/svn/tags/v0.72/ tmv
   port select --set gcc mp-gcc49
   scons CXX=/usr/bin/g++
   sudo scons install
4. note for scons - use /bin/rm -rf .scon*  to reset prior flags, which are cached
5. boost - boost installed by macports was compiled with clang, but am using gcc-49 with tmv and galsim - so do this: sudo port upgrade boost configure.compiler=mp-gcc-4.9
6. galsim -- scons    CXX=/usr/bin/g++ TMV_DIR=/usr/local FFTW_DIR=/opt/local BOOST_DIR=/opt/local
  and then scons install
7. success! - key was to use the same compiler for all of tmv,boost and galsim.  Since Macports boost uses the native Mac g++ ie. /usr/bin/g++ then you've got to use this for tmv and galsim too.  Did this by specifying CXX= flag above.





