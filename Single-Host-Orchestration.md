Single-Host Orchestration (using Docker Compose)
=============

## This is a modified version of another docker container and wiki. Which can be found at the following hyperlinks:
1. https://github.com/NLKNguyen/alpine-mpich/wiki/Single-Host-Orchestration
2. https://github.com/NLKNguyen/alpine-mpich

This docker container is comprised of four Frequent Subnetwork Minining Algorithms. Two of them mine in serial: Gspan and Grami, the other two mine in parallel: ScaleMine and ParGraph. Their links to their repositories can be found below.
* gSpan: https://github.com/timtadh/parsemis
* GraMi: https://github.com/ehab-abdelhamid/GraMi
* ScaleMine: https://github.com/ehab-abdelhamid/ScaleMine
* DistGraph: https://github.com/zakimjz/DistGraph 

# Architecture

![mpi cluster](https://cloud.githubusercontent.com/assets/4667129/19843876/c5b77c78-9ee3-11e6-8068-20e37f5e8655.png)

# Project structure

```
├── README.md
├── TSV_to_LG
│   ├── ETL-Cytoscape.jar
│   ├── brachypodium-correlation-cutoff-0.98-parsed.tsv
│   ├── otu_table_ITS_Soil_Fungi-cleaned-sorenson-0.760000.tsv
│   └── src
├── base
│   ├── Dockerfile
│   └── mpich-test
│       ├── mpi_hello_world.c
│       └── test.sh
├── check_scripts.sh
├── cluster
│   ├── Dockerfile
│   ├── README.md
│   ├── cluster.sh
│   ├── docker-compose.yml
│   ├── project
│   │   ├── DistGraph
│   │   │   ├── Makefile
│   │   │   ├── README.md
│   │   │   ├── make
│   │   │   ├── scripts
│   │   │   ├── src
│   │   │   │   ├── Makefile
│   │   │   │   ├── distributed
│   │   │   │   ├── globals
│   │   │   │   ├── parallel
│   │   │   │   └── sequential
│   │   │   └── testdata
│   │   ├── Grami
│   │   │   ├── GRAMI_UNDIRECTED_SUBGRAPHS.jar
│   │   │   ├── Grami-Use-Test-Case.sh
│   │   │   ├── README.md
│   │   │   ├── brachypodium-correlation-cutoff-0.98-parsed.lg
│   │   │   └── otu_table_ITS_Soil_Fungi-cleaned-sorenson-0.760000.lg
│   │   ├── Gspan
│   │   │   ├── Gspan-Use-Test-Case.sh
│   │   │   ├── README.md
│   │   │   ├── brachypodium-correlation-cutoff-0.98-parsed.lg
│   │   │   ├── otu_table_ITS_Soil_Fungi-cleaned-sorenson-0.760000.lg
│   │   │   └── parsemis.jar
│   │   ├── ScaleMine
│   │   │   ├── Datasets
│   │   │   ├── LICENCE.txt
│   │   │   ├── README.md
│   │   │   ├── compile.sh
│   │   │   └── src
│   ├── ssh
│   │   ├── id_rsa
│   │   └── id_rsa.pub
│   └── swarm.sh
└── onbuild
    ├── Dockerfile
    ├── auto_update_hosts
    ├── get_hosts
    ├── mpi_bootstrap
    └── welcome.txt
```

# Build Instructions
0. Open a shell terminal where Docker Engine and Docker Compose are available (bash, zsh, etc. but **NOT** Windows's CMD or Powershell because the runner script has not been ported to those environment).

1. Clone this repository (or download zip file) 
    ```
    $ git clone https://github.com/blakelohnwiley/alpine-mpich
    ```

2. Go to `alpine-mpich` directory: 
    ```
    $ cd alpine-mpich/cluster/
    ```

3. Build the base,onbuild, and cluster containers
    ```
    $ docker build -t alpine-linux-3-4 base/
    $ docker build -t alpine-linux-3-4-on-build onbuild/
    $ docker build -t cluster cluster/
    ```

4. Use `cluster.sh` script to automate the Docker commands. The actual CLI commands that run will also be shown. List of possible arguments for this script is explained in another section below. For now, just simply spin up the cluster by the following command: 
    ```
    $ ./cluster.sh up size=5
    ```

5. Login to the master node:
    ```
    $ ./cluster.sh login
    ```

6. While in the master node to run gSpan:
    ```
    - Go to '/cluster/Gspan' directory
        - $ cd /cluster/Gspan
    - Execute Gspan.sh shell script, mines brachypodium dataset for subetworks with frequncy of one with 3 nodes and 3 edges. 
        - $ ./Gspan.sh brachypodium-correlation-cutoff-0.98-parsed.lg 1 3 3
    ```

7. While in the master node to run GraMi:
    ```
    - Go to '/cluster/Grami' directory
        - $ cd /cluster/Grami
    - Execute Grami.sh shell script, mines brachypodium dataset for subetworks with frequncy of one with 3 nodes and 3 edges. 
        - $ ./Grami.sh brachypodium-correlation-cutoff-0.98-parsed.lg 1 3 3
    ```

7. While in the master node to run ScaleMine:
    ```
    - Go to '/cluster/ScaleMine' directory
        - $ cd /cluster/ScaleMine
    - Execute the following command to run ScaleMine, after the -n flag make sure it's the same size of the cluster. The number is found in step 4.
        - $ mpirun -n 3 ./pfsm -file ./Datasets/otu_table_ITS_Soil_Fungi-cleaned-sorenson-0.760000.lg -freq 28000 -threads 4
    ```

8. While in the master node to run ParGraph:
    ```
    - Go to '/cluster/DistGraph' directory
        - $ cd /cluster/DistGraph
    - Execute the following command to run pargraph_mpi_dyn, after the -n flag make sure it's the same size of the cluster. The number is found in step 4.
        - $ mpirun -n 4 ./src/parallel/pargraph_mpi_dyn -txt ../../testdata/otu_table_ITS_Soil_Fungi-cleaned-sorenson-0.760000.lg 1
    - Execute the following command to run pargraph_mpi_split_all, after the -n flag make sure it's the same size of the cluster. The number is found in step 4.
        - $ mpirun -n 4 ./src/parallel/pargraph_mpi_split_all -txt ../../testdata/otu_table_ITS_Soil_Fungi-cleaned-sorenson-0.760000.lg 1
    - Execute the following command to run pargraph_hybrid, after the -n flag make sure it's the same size of the cluster. The number is found in step 4.
        - $ mpirun -n 4 ./src/parallel/pargraph_hybrid -txt ../../testdata/otu_table_ITS_Soil_Fungi-cleaned-sorenson-0.760000.lg 1
    ```


    The host file that contains addresses of connected nodes is automatically updated at `/etc/opt/hosts` where Hydra, the process management system that MPICH uses, will look into by default. Therefore, no need to explicitly provide the host file, but if you want to do it manually:

    ```
    $ get_hosts > hosts
    $ mpirun -f hosts ./mpi_hello_world
    ```


## project directory
This contains all the source code for the four algorithms:
- gSpan (https://github.com/blakelohnwiley/alpine-mpich/tree/master/cluster/project/Gspan)
- GraMi (https://github.com/blakelohnwiley/alpine-mpich/tree/master/cluster/project/Grami)
- ScaleMine (https://github.com/blakelohnwiley/alpine-mpich/tree/master/cluster/project/ScaleMine)
- DistGraph (https://github.com/blakelohnwiley/alpine-mpich/tree/master/cluster/project/DistGraph)

## Dockerfile
Build the Docker image by specifying how to install additional packages and compile the programs. 

## .env file

Configuration file that contains environment variables for both `docker-compose.yml` and `cluster.sh`

## docker-compose.yml
Specify components in the network using Docker Compose script version 2

## cluster.sh script

Use this POSIX shell script to automate common commands on the cluster of MPI-ready Docker containers.

In your shell where Docker is available, navigate to the project directory.

To run the script directly, make sure the file has executable permission `chmod +x cluster.sh`
```
./cluster.sh [COMMAND] [OPTIONS]
```

Or regardless of executable permission

```
sh cluster.sh [COMMAND] [OPTIONS]
```

Examples where `[COMMAND]` can be:

----

**up**
```
./cluster.sh up size=10
```
It will:
- shutdown existing services before starting all the services
- spin up an image registry container
- build the image using the Dockerfile
- push the image to the registry
- spin up `n` containers using the image in the registry, where n is the provided size. 
    - 1 container serves as MPI master
    - n-1 containers serve as MPI workers.

The MPI containers will be distributed evenly accross the Docker Swarm cluster.

Once the cluster is ready, the master node can be accessed using SSH (an instruction will show after this command finish) or using `login` command (see below).  

----

**scale**
```
./cluster.sh scale size=20
```

- shutdown MPI containers
- start `n` MPI containers using the same image existing in the image registry.

----

**reload**
```
./cluster.sh reload size=20
```

- shutdown MPI containers
- rebuild image and push to existing image registry
- spin up `n` containers using the image in the registry, where n is the provided size. 
    - 1 container serves as MPI master
    - n-1 containers serve as MPI workers.

----

**login**
```
./cluster.sh login
```

- login to the MPI master container's shell

----

**exec**
```
./cluster.sh exec [COMMAND]

ex:

./cluster.sh exec mpirun hostname
```

- execute command at master node

----

**list**
```
./cluster.sh list
```

- list running containers in the cluster

----

**down**
```
./cluster.sh down
```

- shutdown everything
