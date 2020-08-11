Welcome to the quantum-espresso-wrapper wiki!

## Documentation of the Quantum Espresso Wrapper, and how the cuds structure should be set up.

### By card

***
```
&CONTROL
    ...
/
&SYSTEM
    ...
/
&ELECTRONS
    ...
/
&IONS
    ...
/
&CELL
    ...
/
```

***

```
ATOMIC_SPECIES
 X  Mass_X  PseudoPot_X
 Y  Mass_Y  PseudoPot_Y
 Z  Mass_Z  PseudoPot_Z
```
Not optional. Each atom in the unit cell, their mass, and their pseudopotential file.
Structure is as follows:
```
-  qe.Element cuds object named <Element Name>:
        |_Relationship qe.HAS_PART:
        -  qe.Atom cuds object:
        -  qe.Mass cuds object:
        .  value: 28.085
        .  unit: amu
        -  qe.PSEUDOPOTENTIAL cuds object named <Pseudopotential file name>:
```

***
```
ATOMIC_POSITIONS { alat | bohr | crystal | angstrom | crystal_sg }
  X 0.0  0.0  0.0  {if_pos(1) if_pos(2) if_pos(3)}
  Y 0.5  0.0  0.0
  Z 0.0  0.2  0.2
```
alat:
atomic positions are in cartesian coordinates, in
units of the lattice parameter (either celldm(1)
or A). 
            
bohr:
atomic positions are in cartesian coordinate,
in atomic units (i.e. Bohr radii)
            
angstrom:
atomic positions are in cartesian coordinates, in Angstrom
            
crystal:
atomic positions are in crystal coordinates, i.e.
in relative coordinates of the primitive lattice
vectors as defined either in card CELL_PARAMETERS
or via the ibrav + celldm / a,b,c... variables
            
crystal_sg:
atomic positions are in crystal coordinates, i.e.
in relative coordinates of the primitive lattice.
This option differs from the previous one because
in this case only the symmetry inequivalent atoms
are given. The variable space_group must indicate
the space group number used to find the symmetry
equivalent atoms. The other variables that control
this option are uniqueb, origin_choice, and
rhombohedral.

if_pos determines whether that coordinate is free to move or not,
with 0 signifying that coordinate cannot change, and 1 that the coordinate is variable.
Only relevant in molecular dynamics or structural optimization calculations.
With crystal_sg atomic coordinates the constraints are copied in all equivalent atoms.



***
```
[ OCCUPATIONS
   f_inp1(1)  f_inp1(2)  f_inp1(3) ... f_inp1(10)
   f_inp1(11) f_inp1(12) ... f_inp1(nbnd)
 [ f_inp2(1)  f_inp2(2)  f_inp2(3) ... f_inp2(10)
   f_inp2(11) f_inp2(12) ... f_inp2(nbnd) ] ]
```

It is unlikely that this feature will be implemented, as there is insufficient documentation 
online to implement it in this wrapper.

***
```
CELL_PARAMETERS { alat | bohr | angstrom }
   v1(1) v1(2) v1(3) ... 1st lattice vector
   v2(1) v2(2) v2(3) ... 2nd lattice vector
   v3(1) v3(2) v3(3) ... 3rd lattice vector
```
This is only in case `self.params["SYSTEM]["ibrav] == 0`  
Otherwise, symmetries and space groups will be used (still to be implemented)

bohr / angstrom: 
lattice vectors in bohr-radii / angstrom.

alat (default): 
lattice vectors in units of the lattice parameter (either celldm(1) or A).

How this looks in cuds:
```
-  qe.CellParams cuds object:
.  unit: alat
.  tensor2: [[0.5 0.5 0.]
             [0.5 0. 0.5]
             [0. 0.5 0.5]]
```

