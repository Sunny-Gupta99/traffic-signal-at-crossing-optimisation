Plain-language guide to the repository
This guide explains what can be inferred from the filenames currently visible on GitHub. The compressed files have not been opened, so their internal structure is not confirmed.
1. Group2_Mumbai_Report.pdf
This is likely the main written report. In a project like this, it should contain the study background, selected intersection, problem statement, traffic data, assumptions, modelling method, signal scenarios, results, and conclusion. Read this first because it should define what the other files are used for.

Look for: the exact junction name/location; traffic survey date and time; approach-wise traffic volume; turning movement counts; vehicle categories; signal phase sequence and timings; software name/version; delay and queue results; limitations.
2. Group2_Mumbai_Maps.pdf
This appears to be the map output. It can help a reader understand where the study is located and how the road approaches connect. A map is useful in a presentation only when the selected junction is easy to identify and labels remain readable.

Look for: location map, junction/road layout, approach labels, lane geometry, scale, north arrow, legend, map source, and coordinate reference system if shown.
3. Group2_Mumbai_Shapefiles.zip
A shapefile is a common GIS vector-data format. It can represent features such as roads, junctions, boundaries, and other mapped objects. A shapefile dataset usually consists of several files that must stay together. Common components include:
- .shp — the geometric shapes;
- .shx — an index linking records to geometry;
- .dbf — the attribute table;
- .prj — coordinate reference system information;
- .cpg — optional text-encoding information.
These are standard shapefile component roles, not a claim that every component is present in this ZIP. Extract the ZIP while preserving the folder structure, then inspect it in QGIS. Check the coordinate reference system before measuring distances or overlaying other data.
4. 2_phase.rar
The filename suggests a compressed package for a two-phase traffic-signal case. A phase is a set of traffic movements that receive right-of-way together. The archive may contain model/network files, signal-program definitions, demand/route inputs, configuration files, or simulation outputs—but that must be checked after extraction.

Record after extracting: software, filenames/extensions, signal sequence, green/amber/all-red durations, demand inputs, run settings, and outputs.
5. 4_phase.rar
The filename suggests the corresponding four-phase case. It should be inspected in the same way as the two-phase archive. Do not assume that the four-phase case is automatically safer or more efficient: the actual movement conflicts, clearance intervals, pedestrian treatment, and measured performance matter.

Important comparison: confirm whether both packages use the same road network and demand. If they differ, explain the differences before comparing results.
6. Assignment_Paper.rar
The filename suggests an assignment brief, research paper, or reference bundle. Its contents are not visible from the repository page. After extraction, identify which files are the assignment instructions and which are external references. Add proper citations for any borrowed methodology, equations, or figures.
7. The current README
The existing README is only a short placeholder. It also includes references to “Abaqus modelling” and “ODB results,” which look out of place in a traffic-signal repository. Those references should be removed unless you confirm that they belong to a legitimate part of this project.
Recommended order for understanding the project
1. Read Group2_Mumbai_Report.pdf to understand the actual objective and method.
2. Open Group2_Mumbai_Maps.pdf to understand the study location.
3. Extract Group2_Mumbai_Shapefiles.zip and inspect the GIS layers.
4. Extract 2_phase.rar and 4_phase.rar; compare their model inputs and signal definitions.
5. Read Assignment_Paper.rar to identify the project brief and references.
6. Build a results table from the output files and generate charts only after confirming units and measurement periods.
