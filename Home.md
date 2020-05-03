Hermit Crab for Grasshopper is an open-source toolkit for Grasshopper that analyzes floorplans to find zones that aren’t conducive to social distancing -- areas like aisles or workstations where there isn’t enough room for two people to pass while maintaining the CDC-recommended six feet apart. It highlights these areas so that designers and owners can help mitigate risks by adjusting furniture or controlling traffic patterns. 

Hermit Crab is a work in progress -- we hope to hear from you with suggestions for improvement!

# Getting Started
Hermit Crab for Grasshopper is currently compatible with Grasshopper for Rhino 6 (Windows/PC). 

## Installing
Get started by downloading the latest version (email us for beta access!). Save the file in your components special folder.

# Components

## Circulation Finder
Generates potential circulation paths for a surface indicating the walkable area in a plan.

### Inputs
* `AS` [**Analysis Surface**](#Analysis-Surface)
* `L` [**Voronoi Segment Length**](#Voronoi-Segment-Length) (Optional, defaults to 1)

### Outputs
* `ML` **Medial Lines**: The resulting medial line segments, corresponding to the simulated circulation paths.
* `V` **Voronoi**: The resulting voronoi cells.

## Clearance
Calculates the clearance width of a circulation segment. 

### Inputs
* `AS` [**Analysis Surface**](#Analysis-Surface)
* `CS` **Circulation Segment**
* `D` **Threshold Distance**

### Outputs
* `TS` **Test Segments**: Updated test segments
* `W` **Clearance Width**: The width of the passable area at the midpoint of the test segment
* `CS` **Clearance Segments**: A segment representing the passable width

# Definitions

### Analysis Surface
A single planar surface indicating the area in which a person can walk. Holes should be cut out for any barriers such as furniture or walls.

### Voronoi Segment Length
The distance between sample points along the edge of the surface used to generate the voronoi and medial axis. Lower values will result in more accurate medial lines, but will increase computation time.