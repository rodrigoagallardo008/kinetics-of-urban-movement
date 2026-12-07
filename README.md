# The Kinetics of Urban Movement

[View the project on Rodrigo Gallardo’s website](https://www.rodrigogallardo.com/kinematicsofurbanmovment) · [Grasshopper definition](<grasshopper/240915%20SKATE%20geometric%20shapes.gh>)

At Architecture Center Houston, skateable structures, models, photographs, and historical material explored how skaters read and use urban space. The ramp fabrication studies connect the exhibition layout with the geometry of objects people could ride.

![Skateable ramp installed in the Architecture Center Houston gallery.](images/kinetics-gallery-ramp.webp)

The exhibition page documents the installation, fabrication drawings, and the ramps’ subsequent placement at The ’Burg. [Architecture Center Houston exhibition](https://architecturehouston.org/arch-exhibits/kinetics-of-urban-movement-skateboarding-and-cityscapes/) · [Related Urban Dynamics study](https://github.com/rodrigoagallardo008/urban-dynamics)

## Turning a footprint into a skateable form

This September 2024 exhibition study extrudes planar regions. The area of each region scales a Z vector, so a larger footprint produces a taller extrusion in this branch.

| Component output | Connected input |
| --- | --- |
| `Boundary Surfaces · Surfaces` | `Area · Geometry` |
| `Area · Area` | `Unit Z · Factor` |
| `Unit Z · Unit vector` | `Extrude · Direction` |
| `Boundary Surfaces · Surfaces` | `Extrude · Base` |

The `Custom Preview` component displays the extrusion. This is an early form study from the exhibition proposal.

**Credits** · Rodrigo Gallardo, exhibition design and co-curation. Shane Yee and Bobby King, co-curators. Andrea Sáenz Barela, graphic design and visual identity. Estefan Obasi, exhibition photography and film. Hive ASMBLD, concrete printing and fabrication.
