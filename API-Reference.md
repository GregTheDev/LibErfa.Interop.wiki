The following functions are currently available. If the function you need is not listed below create an issue [here](https://github.com/GregTheDev/LibErfa.Interop/issues) and it will be added as soon as possible.

# Astronomy Library

## Ephemerides (limited precision)

| Function | Description |
| --- | --- |
| [epv00](http://www.iausofa.org/2023_1011_C/sofa/epv00.c) | Earth position and velocity |

## Astrometry

| Function | Description |
| --- | --- |
|[ab](http://www.iausofa.org/2023_1011_C/sofa/ab.html) | apply stellar aberration |
| [apci13](http://www.iausofa.org/2023_1011_C/sofa/apci13.html) | prepare for ICRS <-> CIRS, terrestrial |
| [apco](http://www.iausofa.org/2023_1011_C/sofa/apco.html) | prepare for ICRS <-> observed, terrestrial, special |
| [apcs](http://www.iausofa.org/2023_1011_C/sofa/apcs.html) |  prepare for ICRS <-> CIRS, space, special |
| [apio13](http://www.iausofa.org/2023_1011_C/sofa/apio13.html) |  prepare for CIRS <-> observed, terrestrial |
| [aticq](http://www.iausofa.org/2023_1011_C/sofa/aticq.html) |  quick CIRS -> ICRS |
| [atciqz](http://www.iausofa.org/2023_1011_C/sofa/atciqz.html) |  quick astrometric ICRS -> CIRS |
| [atioq](http://www.iausofa.org/2023_1011_C/sofa/atioq.html) |  quick CIRS -> observed |
| [ld](http://www.iausofa.org/2023_1011_C/sofa/ld.html) |  light deflection by a single solar-system body |

# Vector/Matrix library [(SOFA)](http://www.iausofa.org/2023_1011_C/sofa/sofa_vml.lis)

## Spherical/Cartesian conversions

| Function | Description |
| --- | --- |
| [s2c](http://www.iausofa.org/2023_1011_C/sofa/s2c.html) | spherical to unit vector |
| [c2s](http://www.iausofa.org/2023_1011_C/sofa/c2s.html) | unit vector to spherical |

## Matrix-vector products

| Function | Description |
| --- | --- |
| [trxp](http://www.iausofa.org/2023_1011_C/sofa/trxp.html) | product of transpose of r-matrix and p-vector |

## Operations on vectors

| Function | Description |
| --- | --- |
| [pn](http://www.iausofa.org/2023_1011_C/sofa/pn.html) | normalize p-vector returning modulus |
