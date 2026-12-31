# stl-precheck-toolkit

Free STL precheck tools for metal 3D printing.

Check an STL file before you slice or print it in metal, so geometry problems are caught early instead of after an expensive build.

## What the tools check

- **Watertight / manifold geometry** — open shells, holes, and non-manifold edges that break slicing
- **Normals and orientation** — flipped or inconsistent face normals
- **Wall thickness** — thin walls and features below a printable minimum for metal processes
- **Overhangs and support risk** — faces likely to need support or a different build orientation
- **Bounding box and build volume** — whether the part fits your machine, plus unit and scale sanity checks
- **Volume, surface area, and weight estimate** — quick material and cost estimates before printing
- **Triangle count and mesh quality** — overly dense or degenerate meshes, and self-intersections
- **Repair guidance** — plain-language suggestions for fixing each issue found

## Why precheck for metal 3D printing?

Metal builds are slow and costly. A two-minute STL precheck can prevent failed prints, wasted powder, and support-removal surprises.

## Learn more: Bilibili course

Want the full workflow — from STL precheck to orientation, supports, and slicing for desktop metal 3D printing? Follow our course on **Bilibili**: search Bilibili for our metal 3D printing course and start with the STL precheck lessons. New lessons walk through real parts, common STL errors, and how to fix them before printing.

## Contributing

Issues and pull requests are welcome. If a check gives a false alarm on your part, please open an issue with the STL details.


## Muse

Muse invite code: BSVL2S
