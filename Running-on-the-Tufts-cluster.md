Welcome to the whipping_star wiki! This page contains instructions for compiling on the Tufts Cluster

Note: access to the Tufts HPC is required. Email Taritree.wongjiradlab@tufts.edu for an account.

These instructions provide an interactive local environment on the tufts cluster. 

For instructions on using the code and what is included see [Osc Wiki](https://github.com/kmason03/NueAppearenceStudy/wiki)

1. login to the tufts cluster. Requires being on the Tufts wifi or vpn

```
ssh <username>@login.pax.tufts.edu
cd <workdir>
```

2. Get this branch of the repository.

```
git clone https://github.com/kmason03/whipping_star.git
cd whipping_star
git checkout kmason_3plus1
```

NOTE: there are two CMakeLists.txt versions because of different dependencies. For tufts: `scp CMakeLists_tufts.txt CMakeLists.txt`

3. Start an interactive job on the cluster (the login node does not have enough resources) I would specify wongjiradlab partition. Batch has a few nodes that the container won't work on. There is a work around when we submit jobs to the cluster eventually, but this is simpler for just one interactive node.
```
srun --pty -p wongjiradlab --mem-per-cpu=4000 --cpus-per-task=2 --time 8:00:00 bash
```

4. Load singularity and cvmfs.
```
module load singularity/3.5.3
cvmfs_config probe fermilab.opensciencegrid.org uboone.opensciencegrid.org
```

5. Start the singularity container.
```
singularity shell -B /cluster:/cluster,/cvmfs:/cvmfs /cluster/tufts/wongjiradlabnu/gen1_oscanalysis/ubdl_depsonly_py3.6.11_u16.04_cu11_pytorch1.7.1.simg
bash
```

6. Setup ROOT
```
source /usr/local/root/root-6.22.06/bin/thisroot.sh
```

7. Compile in the same way as standard whipping star.
```
cd build
cmake ..
make
```


