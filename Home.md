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