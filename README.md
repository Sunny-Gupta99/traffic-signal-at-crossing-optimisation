
# TRAFFIC ANALYSER
## Project Overview
This repository contains the research, modelling files, and analysis results for the Traffic flow

Traffic Signal Optimisation at an Urban Crossing
Project status: Documentation draft prepared from the repository's visible file list. The contents of the compressed archives and the numerical results in the PDF report still need to be checked before this README is treated as a final technical description.

Project overview
This repository appears to document a group study of traffic-signal operation at a Mumbai crossing. The available filenames indicate two signal-phase cases (2_phase and 4_phase), a Mumbai project report, map outputs, and GIS shapefiles.

The central question for the study can be presented as:

How does the selected signal-phasing arrangement affect traffic operations at the studied crossing?

The two-phase and four-phase cases should be compared under equivalent traffic demand, geometry, simulation duration, and model settings. The final recommendation should be based on measured outputs, not on the number of phases alone.
Objectives
1. Document the selected intersection and its spatial context.
2. Organise the two-phase and four-phase signal scenarios.
3. Evaluate the scenarios using the traffic model or simulation software actually used in the project.
4. Compare operational indicators such as average delay, queue length, throughput, and travel time, where those outputs are available.
5. Identify the scenario that offers the best balance of operational efficiency and safe movement separation.
Project workflow
The diagram below is a proposed presentation of the project workflow, inferred from the repository filenames. Please adjust it if the actual method in the report differs.
```mermaid
flowchart TD
    A[Study area and intersection] --> B[GIS maps and shapefiles]
    B --> C[Intersection layout and traffic inputs]
    C --> D[Prepare 2-phase scenario]
    C --> E[Prepare 4-phase scenario]
    D --> F[Run traffic analysis / simulation]
    E --> F
    F --> G[Extract performance measures]
    G --> H[Compare scenarios]
    H --> I[Engineering interpretation and recommendation]
```
Repository contents
File or folder	What it appears to contain	How to use it
2_phase.rar	Compressed files for the two-phase case; internal contents not yet verified	Extract it and document the model files, input data, signal timings, and outputs inside it
4_phase.rar	Compressed files for the four-phase case; internal contents not yet verified	Extract it and document the model files, input data, signal timings, and outputs inside it
Assignment_Paper.rar	Compressed assignment or reference material; internal contents not yet verified	Extract it and identify the original brief, references, and any required methodology
Group2_Mumbai_Report.pdf	Main written project report	Use this as the authoritative source for the problem statement, site, methodology, assumptions, and results
Group2_Mumbai_Maps.pdf	Map sheets or spatial figures for the Mumbai study	Use selected, readable maps to introduce the site and explain the intersection layout
Group2_Mumbai_Shapefiles.zip	GIS vector-data package	Extract the complete set of shapefile components together and open them in QGIS or compatible GIS software


Important: The file list confirms the names above, but not the internal contents of the RAR/ZIP files. The descriptions for the archives are therefore based on their filenames and must be verified after extraction.
Results to report
Populate this table from the actual model outputs. Do not enter estimated values.
Performance indicator	2-phase case	4-phase case	Preferred case
Average control delay (s/vehicle)	—	—	—
Average queue length (m)	—	—	—
Maximum queue length (m)	—	—	—
Throughput (vehicles/hour or vehicles/run)	—	—	—
Average travel time (s)	—	—	—
Number of stops per vehicle (if available)	—	—	—


Only retain indicators that your software actually reports and that are defined consistently for both scenarios.
Suggested comparison calculations
For measures where lower is better (for example, delay or queue length):
\[
\text{Improvement (\%)}=\frac{X_{2\text{-phase}}-X_{4\text{-phase}}}{X_{2\text{-phase}}}\times100
\]
For measures where higher is better (for example, throughput):
\[
\text{Change (\%)}=\frac{X_{4\text{-phase}}-X_{2\text{-phase}}}{X_{2\text{-phase}}}\times100
\]
These formulas assume the two-phase case is being used as the reference. Reverse the comparison if the four-phase case is the reference. If the reference value is zero, percentage change is undefined and should not be reported.
Recommended figures for the final README or report
1. Study-area map: a clear crop from Group2_Mumbai_Maps.pdf, with the selected crossing marked and a north arrow/scale bar retained where available.
2. Intersection layout: label the approaches and permitted movements. Use the actual map/model geometry.
3. Signal-phase diagram: show the movement groups and the sequence/timing for each case. Use the actual phase definitions from the simulation files.
4. Average delay comparison: grouped bars for the two scenarios, in seconds per vehicle.
5. Queue-length comparison: average and/or maximum queue length, in metres.
6. Throughput comparison: vehicles served/completed over the same simulation period.
7. Simulation screenshots: one representative view for each case, captured at comparable simulation times.
Do not use illustrative values in the final charts. Every chart should state its unit, scenario, simulation period, and source file.
Fair-comparison checklist
Before concluding that one scenario is better, verify that both cases use the same:
- intersection geometry and lane configuration;
- traffic demand, vehicle composition, and route distribution;
- simulation start/end time and warm-up period;
- vehicle behaviour/model parameters;
- random seed, or multiple seeds with reported averages;
- output definitions and measurement locations.
Also explain how pedestrian movements, turning conflicts, amber/all-red intervals, and intergreen or clearance times are represented. Operational efficiency should not be discussed separately from traffic safety.
Software and reproducibility
Please name the actual software and version used in the report (for example, SUMO only if it was genuinely used). Add the exact steps to extract the archives, open the model, run each case, and export the metrics. Include configuration files or scripts where possible so another student can reproduce the runs.
Known documentation issues to fix
- The previous README had an unfinished project-overview sentence.
- It referred to Abaqus modelling and ODB results, which appear unrelated to a traffic-signal study and should be removed unless the project genuinely used Abaqus for a documented subtask.
- It mentioned SUMO but did not identify the simulation configuration, network, route, demand, or output files in the visible repository listing. Confirm the software before making that claim.
- The linked external “ODB Results” item should be checked. Replace it with a clearly named link to the relevant traffic-simulation outputs, or remove it if it belongs to another project.
Team and references
Add the team members, course/department, supervisor, submission date, and full references used in the report here. Credit map, traffic-count, and shapefile sources explicitly.

