Welcome to the whipping_star wiki! This page contains instructions for compiling on the Tufts Cluster

Note: access to the Tufts HPC is required. Email Taritree.wongjiradlab@tufts.edu for an account.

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

3. Start an screen so that scripts don't time out (~30 minutes for some)
```
screen -S <screenname>
```

4. Setup 
```
source setup.sh
```

5. Compile whipping star.
```
cd build
cmake ..
make
```