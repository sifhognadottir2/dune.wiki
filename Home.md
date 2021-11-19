This fork has a branch named feature/ttk22-expanding-square. In this branch a Maneuver called ExpandingSquare has been implemented to DUNE. In order to run the code, follow the given instructions below.

### Prepare your environment
0. install prerequisites: `apt-get install cmake git g++ make python doxygen` 
1. open a terminal and run `mkdir -p workspace/dune/build && mkdir workspace/dune/source`
2. make a folder for Neptus by running `mkdir neptus`
 
### Clone this repository
1. enter the source folder of DUNE: `cd workspace/dune/source`
2. clone the repository: ` git clone git@github.com:sifhognadottir2/dune.git .`
3. switch to the correct branch: `git checkout feature/ttk22-expanding-square`

### Compile DUNE
1. move to the build-folder: `cd ../build`
2. run `cmake ../source`
3. run `make` to compile DUNE
4. run `make testExpandingSquare` to compile the maneuver test program

### Neptus
Refer to the wiki of Neptus on how to install and run Neptus [here](https://github.com/LSTS/neptus/wiki).


### Running a simulation of the ExpandingSquare maneuver
1. open a terminal, navigate to the Neptus directory and start Neptus: `./neptus`
2. open a second terminal and start dune: `cd workspace/dune/build && ./dune -c lauv-noptilus-2 -p Simulation`
3. open a third terminal and run the test program `cd workspace/dune/build && ./testExpandingSquare 127.0.0.1 6002 27`

In the testExpandingSquare.cpp-file, the fields of the ExpandingSquare IMC-message can be modified in other to modify the maneuver in the test run. See the IMC.xml file [here](https://github.com/sifhognadottir2/imc) to see the fields of the message that can be set (switch to branch `feature/ttk22-expanding-square`). Remember to compile the file again as showed above. 
