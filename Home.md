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
        -  qe.PSEUDOPOTENTIAL cuds object named <Si.pbe-n-kjpaw_psl.1.0.0.UPF>:
```

