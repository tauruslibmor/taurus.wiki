## Trilinos bugfix in EpetraExt_HDF5.cpp

Modified file:

sources/packages/epetraext/src/inout/EpetraExt_HDF5.cpp

In Method:
```
     void EpetraExt::HDF5::Read(const std::string& GroupName, const Epetra_Map& DomainMap,
                               const Epetra_Map& RangeMap, Epetra_CrsMatrix*& A)
```
This
```
     Epetra_FECrsMatrix* A2 = new Epetra_FECrsMatrix(Copy, DomainMap, 0);
```
becomes
```
     Epetra_FECrsMatrix* A2 = new Epetra_FECrsMatrix(Copy, RangeMap, 0);
```

This
```
for (int i = 0; i < NumMyNonzeros; )
  {
    int count = 1;
    while (ROW[i + count] == ROW[i])
      ++count;

    A2->InsertGlobalValues(1, &ROW[i], count, &COL[i], &VAL[i]);
    i += count;
  }
```
becomes
```
  int i = 0;
  int read_nonzeros = 0;
  while ( i < NumMyNonzeros )
  {
        ++read_nonzeros;
        int count = 1;
        
        while (ROW[i + count] == ROW[i] && read_nonzeros < NumMyNonzeros)
        {
            ++count;
            ++read_nonzeros;
        }
        
        A2->InsertGlobalValues(1, &ROW[i], count, &COL[i], &VAL[i]);
        i += count;
  }
```

--------------------------

## Configuration file example

~~~
rm CMakeCache.txt 
rm -rf CMakeFiles
cmake \
    -D CMAKE_CXX_COMPILER:FILEPATH=mpicxx \
    -D CMAKE_C_COMPILER:FILEPATH=mpicc \
    -D CMAKE_Fortran_COMPILER:FILEPATH=mpif90 \
    -D CMAKE_BUILD_TYPE:STRING="RELEASE" \
    -D CMAKE_CXX_FLAGS="-O3" \
    -D Taurus_ENABLE_CPP11:BOOL=ON \
    -D Taurus_ENABLE_STRONG_CXX_COMPILE_WARNINGS:BOOL=OFF \
    -D Taurus_ENABLE_ALL_PACKAGES:BOOL=ON \
    -D Taurus_ENABLE_Core:BOOL=ON \
    -D Taurus_ENABLE_CSM:BOOL=ON \
    -D Taurus_ENABLE_TESTS:BOOL=ON \
    -D Taurus_ENABLE_EXAMPLES:BOOL=OFF \
    -D TPL_ENABLE_MPI:BOOL=ON \
    -D TPL_ENABLE_HDF5:BOOL=ON \
    -D TPL_MPI_INCLUDE_DIRS:STRING=/usr/lib/openmpi/include \
    -D TPL_MPI_LIBRARIES:STRING=/usr/lib/openmpi/lib \
    -D TPL_ENABLE_Boost:BOOL=ON \
    -D TPL_ENABLE_HDF5:BOOL=ON \
    -D Boost_INCLUDE_DIRS:PATH=/usr/include \
    -D TPL_Boost_INCLUDE_DIRS:PATH=/usr/include \
    -D Boost_LIBRARY_DIRS:PATH=/usr/lib \
    -D Trilinos_INCLUDE_DIRS:PATH=/usr/scratch/Libraries/Trilinos/trilinos-12-4.2-install/include \
    -D Trilinos_LIBRARY_DIRS:PATH=/usr/scratch/Libraries/Trilinos/trilinos-12-4.2-install/lib \
    -D ParMETIS_INCLUDE_DIRS:PATH=/usr/include/parmetis \
    -D ParMETIS_LIBRARY_DIRS:PATH=/usr/lib \
    -D TPL_ENABLE_HDF5:BOOL=ON \
    -D HDF5_INCLUDE_DIRS:PATH=/usr/scratch/Libraries/HDF5/hdf5-1.8.15-install/include \
    -D HDF5_LIBRARY_DIRS:PATH=/usr/scratch/Libraries/HDF5/hdf5-1.8.15-install/lib \
    -D TPL_ENABLE_LifeV:BOOL=ON \
    -D LifeV_INCLUDE_DIRS:PATH=/usr/scratch/Libraries/LifeV-dep_Test/install/include \
    -D LifeV_LIBRARY_DIRS:PATH=/usr/scratch/Libraries/LifeV-dep_Test/install/lib \
    -D TPL_ENABLE_libgp:BOOL=OFF \
    -D libgp_INCLUDE_DIRS:PATH=/usr/scratch/Libraries/libgp/install/include/gp \
    -D libgp_LIBRARY_DIRS:PATH=/usr/scratch/Libraries/libgp/install/lib \
    -D TPL_ENABLE_Eigen:BOOL=OFF \
    -D TPL_Eigen_INCLUDE_DIRS:PATH=/usr/scratch/Libraries/eigen3/install/include/eigen3 \
    /usr/scratch/Libraries/Taurus_Test/sources
~~~