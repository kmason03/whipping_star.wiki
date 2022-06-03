These instructions provide an interactive local environment on the fermilab grid.

For instructions on using the code and what is included see [Osc Wiki](https://github.com/kmason03/NueAppearenceStudy/wiki).

1. login to the fermilab cluster (gpvm). Requires an account
```
kinit <username>@FNAL.GOV
ssh <username>@uboonegpvm03.fnal.gov
cd <workdir>
```

2. Get this branch of the repository.

```
git clone https://github.com/kmason03/whipping_star.git
cd whipping_star
git checkout kmason_3plus1
```

NOTE: there are two CMakeLists.txt versions because of different dependencies. For fermilab: `scp CMakeLists_fermi.txt CMakeLists.txt`

3. Start an screen so that scripts don't time out (~30 minutes for some)
```
screen -S <screenname>
```

4a. Option 1: Setup for systematics 
```
source setup.sh
cd build
cmake ..
make
```

4b. Option 2: Setup to form root inputs - NOTE: THIS IS NOT THE SAME AS NORMAL WHIPPING STAR

```

source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v08_00_00_40 -q e17:prof
cd FormInputs/src
make
```