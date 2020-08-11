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
or A). If no option is specified, 'alat' is assumed;
not specifying units is DEPRECATED and will no
longer be allowed in the future
            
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


