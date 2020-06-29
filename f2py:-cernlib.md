From [cernlib](http://cernlib.web.cern.ch/cernlib/download/2006_source/tar/) we took the polygamma implementation over, using the following files

### f2py.sh
```bash
#!/bin/bash

MODE=2
FILES='mathlib/gen/c/wpsipg.F mathlib/gen/n/mtlprt.F mathlib/gen/n/mtlset.F packlib/kernlib/kerngen/tcgen/lenocc.F packlib/kernlib/kerngen/tcgenc/sungs/abend.F'


if [ "$MODE" -eq "1" ];
 then
  f2py3 --overwrite-signature -m cernlib -h cernlib.template.pyf $FILES \
   only: wpsipg : ;
fi;

if [ "$MODE" -eq "2" ];
 then
  f2py3 -m cernlib -c cernlib.pyf $FILES\
    -I./mathlib/gen/ -I./packlib/kernlib/kerngen/ ;
fi;
```

### cernlib.pyf
```
!    -*- f90 -*-
! Note: the context of this file is case sensitive.

python module cernlib ! in 
    interface  ! in :cernlib
        function wpsipg(z,k) ! in :cernlib:mathlib/gen/c/wpsipg.F
            complex*16 intent(in) :: z
            integer intent(in) :: k
            complex*16 intent(out) :: wpsipg
        end function wpsipg
    end interface 
end python module cernlib

! This file was auto-generated with f2py (version:2).
! See http://cens.ioc.ee/projects/f2py2e/
```

### cernlib.py
```python
#!/usr/bin/python3
import cernlib

zs = [1., 2., 3., 0+1j, -1+1j, -2+1j, -1+2j,-2+2j,-3+2j]
ks = range(5)
ref = []
for k in ks:
  fs = [cernlib.wpsipg(z,k) for z in zs]
  ref.append(fs)
print(ref)
```