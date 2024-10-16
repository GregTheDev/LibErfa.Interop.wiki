The following functions are currently available. If the function you need is not listed below create an issue [here](https://github.com/GregTheDev/LibErfa.Interop/issues) and it will be added as soon as possible.

# Astronomy Library [(SOFA)](http://www.iausofa.org/2023_1011_C/sofa/sofa_lib.lis)

## Ephemerides (limited precision)

| Function | Description |
| --- | --- |
| epv00 | Earth position and velocity |

## Astrometry

| Function | Description |
| --- | --- |
|ab | apply stellar aberration |
| apci13 | prepare for ICRS <-> CIRS, terrestrial |
| apco | prepare for ICRS <-> observed, terrestrial, special |
| apcs |  prepare for ICRS <-> CIRS, space, special |
| apio13 |  prepare for CIRS <-> observed, terrestrial |
| aticq |  quick CIRS -> ICRS |
| atciqz |  quick astrometric ICRS -> CIRS |
| atioq |  quick CIRS -> observed |
| ld |  light deflection by a single solar-system body |

# Vector/Matrix library [(SOFA)](http://www.iausofa.org/2023_1011_C/sofa/sofa_vml.lis)

## Spherical/Cartesian conversions

| Function | Description |
| --- | --- |
| s2c | spherical to unit vector |
| c2s | unit vector to spherical |

## Matrix-vector products

| Function | Description |
| --- | --- |
| trxp | product of transpose of r-matrix and p-vector |

## Operations on vectors

| Function | Description |
| --- | --- |
| pn | normalize p-vector returning modulus |
