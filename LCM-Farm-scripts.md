## Galileo
clean.sh:
```bash
#!/bin/bash
rm -i /lcm/home/hekhorn/eko/LHA-benchmark/assets/*
```

pull.sh:
```bash
#!/bin/bash
cp -r /lcm/home/hekhorn/eko/ .
```

push.sh:
```bash
#!/bin/bash
mv -i /home/hekhorn/EKO/eko/LHA-benchmark/assets/*  /lcm/home/hekhorn/eko/LHA-benchmark/assets/
```

## local
push.sh:
```bash
#!/bin/bash

cd ../eko/

scp setup.py hekhorn@lcm.mi.infn.it:~/eko/
scp README.md hekhorn@lcm.mi.infn.it:~/eko/
scp -r src/eko/*.py hekhorn@lcm.mi.infn.it:eko/src/eko/
scp -r src/eko/anomalous_dimensions/*.py hekhorn@lcm.mi.infn.it:eko/src/eko/anomalous_dimensions/
scp LHA-benchmark/runner.py hekhorn@lcm.mi.infn.it:~/eko/LHA-benchmark/
scp LHA-benchmark/data.yaml hekhorn@lcm.mi.infn.it:~/eko/LHA-benchmark/
scp LHA-benchmark/plots.py hekhorn@lcm.mi.infn.it:~/eko/LHA-benchmark/
```

pull.sh:
```bash
#!/bin/bash

cd ../eko/

scp hekhorn@lcm.mi.infn.it:~/eko/LHA-benchmark/assets/* LHA-benchmark/assets/
```

login.sh:
```bash
#!/bin/bash
ssh hekhorn@lcm.mi.infn.it
```