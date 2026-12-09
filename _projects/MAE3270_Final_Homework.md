---
layout: project
title: "MAE3270_Torque Wrench"
description: "MAE 3270 final homework"
image: /assets/images/Torque Wrench.png
imagealt: "MAE3270 final homework"
technologies: []
---

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Torque Wrench Design | MAE 3270</title>

<style>
:root {
    --navy: #17324d;
    --blue: #315f83;
    --light: #eef3f7;
    --gray: #64748b;
    --border: #d8e0e8;
    --green: #287653;
}

* { box-sizing: border-box; }

body {
    margin: 0;
    font-family: Arial, sans-serif;
    color: #263442;
    line-height: 1.65;
    background: #f7f9fb;
}

header {
    background: var(--navy);
    color: white;
    padding: 65px 8%;
}

header h1 {
    font-size: 38px;
    margin: 0 0 10px;
}

header p {
    color: #d6e2ec;
    max-width: 750px;
}

.container {
    max-width: 1050px;
    margin: auto;
    padding: 35px 25px;
}

section {
    background: white;
    padding: 30px;
    margin-bottom: 25px;
    border: 1px solid var(--border);
    border-radius: 9px;
}

h2 {
    color: var(--navy);
    border-bottom: 2px solid var(--border);
    padding-bottom: 10px;
    margin-top: 0;
}

h3 {
    color: var(--blue);
    margin-top: 28px;
}

p { margin: 12px 0; }

table {
    width: 100%;
    border-collapse: collapse;
    margin: 20px 0;
}

th, td {
    padding: 11px;
    border-bottom: 1px solid var(--border);
    text-align: left;
}

th {
    background: var(--light);
    color: var(--navy);
}

.metrics {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
    gap: 14px;
    margin: 20px 0;
}

.metric {
    background: var(--light);
    padding: 18px;
    border-radius: 7px;
}

.metric strong {
    display: block;
    font-size: 25px;
    color: var(--navy);
}

.metric span {
    color: var(--gray);
    font-size: 13px;
}

.equation {
    background: #f1f5f9;
    padding: 15px;
    border-left: 4px solid var(--blue);
    margin: 15px 0;
    font-family: Georgia, serif;
    overflow-x: auto;
}

.image-placeholder {
    border: 2px dashed #aab9c8;
    border-radius: 7px;
    padding: 35px;
    text-align: center;
    color: var(--gray);
    margin: 15px 0;
    background: #fafcfe;
}

.image-placeholder img {
    max-width: 100%;
    height: auto;
}

.note {
    color: var(--gray);
    font-size: 13px;
}

.pass { color: var(--green); font-weight: bold; }
.pending { color: #a36b1b; font-weight: bold; }

ul { padding-left: 23px; }

footer {
    text-align: center;
    padding: 30px;
    color: var(--gray);
    font-size: 13px;
}

@media(max-width:600px) {
    header h1 { font-size: 29px; }
    section { padding: 20px; }
}
</style>
</head>

<body>

<header>
    <p>MAE 3270 | FALL 2026 | DESIGN PROJECT</p>
    <h1>Design of a 600 in-lbf Torque Wrench</h1>
    <p>
        Analytical design, material selection, and finite element
        validation of a non-ratcheting 3/8-inch drive
        horizontally indicating torque wrench.
    </p>
</header>

<div class="container">

<!-- 1. OVERVIEW -->

<section>
<h2>01 | Project Overview</h2>

<p>
The objective of this project was to design a non-ratcheting,
3/8-inch drive horizontally indicating torque wrench rated
for 600 in-lbf. The design uses elastic deformation of the
handle to indicate the applied torque.
</p>

<p>
The primary design objective was to maximize handle
deflection at the rated torque while maintaining sufficient
strength, fracture resistance, and fatigue life.
Analytical calculations were used to select the material
and dimensions, followed by CAD modeling and finite
element analysis in ANSYS.
</p>

<h3>Design Requirements</h3>

<table>
<tr><th>Requirement</th><th>Target</th></tr>
<tr><td>Rated torque</td><td>600 in-lbf</td></tr>
<tr><td>Load-point deflection</td><td>At least 1.0 in</td></tr>
<tr><td>Strength safety factor</td><td>At least 2.0</td></tr>
<tr><td>Fracture safety factor</td><td>At least 2.0</td></tr>
<tr><td>Fatigue safety factor</td><td>At least 1.5</td></tr>
<tr><td>Fatigue loading</td><td>±600 in-lbf, 10^5 cycles</td></tr>
</table>
</section>

<!-- 2. BASELINE -->

<section>
<h2>02 | Baseline Design Analysis</h2>

<p>
The provided baseline design was analyzed using a
cantilever beam approximation. The handle was modeled
as a uniform rectangular beam with a fixed support at
the drive end and a transverse load applied at the
opposite end.
</p>

<h3>Baseline Parameters</h3>

<table>
<tr><th>Parameter</th><th>Value</th></tr>
<tr><td>Material</td><td>M42 Steel</td></tr>
<tr><td>Effective length</td><td>16 in</td></tr>
<tr><td>Width</td><td>0.45 in</td></tr>
<tr><td>Thickness</td><td>0.50 in</td></tr>
<tr><td>Young's modulus</td><td>32 Msi</td></tr>
<tr><td>Applied torque</td><td>600 in-lbf</td></tr>
</table>

<h3>Analytical Results</h3>

<table>
<tr><th>Output</th><th>Hand Calculation</th></tr>
<tr><td>Maximum normal stress</td><td>35.56 ksi</td></tr>
<tr><td>Load-point deflection</td><td>0.421 in</td></tr>
<tr><td>Strength safety factor</td><td>10.4</td></tr>
<tr><td>Fracture safety factor</td><td>1.06</td></tr>
<tr><td>Fatigue safety factor</td><td>4.22</td></tr>
<tr><td>Weight</td><td>1.04 lb</td></tr>
<tr><td>Material cost</td><td>$6.26</td></tr>
</table>

<p>
The baseline design did not satisfy the required
deflection or fracture safety factor. Although the
strength and fatigue requirements were satisfied,
the design required changes to its material and geometry.
</p>

<h3>Baseline CAD and ANSYS Analysis</h3>

<div class="image-placeholder">
    [INSERT BASELINE CAD MODEL IMAGE]
    <br>Baseline torque wrench geometry
</div>

<div class="image-placeholder">
    [INSERT BASELINE ANSYS STRESS CONTOUR]
    <br>Baseline maximum normal stress distribution
</div>

<div class="image-placeholder">
    [INSERT BASELINE ANSYS DEFORMATION PLOT]
    <br>Baseline total deformation
</div>

<h3>Hand Calculation vs. FEM</h3>

<table>
<tr>
<th>Parameter</th>
<th>Hand Calculation</th>
<th>ANSYS</th>
</tr>
<tr>
<td>Maximum normal stress</td>
<td>35.56 ksi</td>
<td>[INSERT VALUE]</td>
</tr>
<tr>
<td>Load-point deflection</td>
<td>0.421 in</td>
<td>[INSERT VALUE]</td>
</tr>
</table>

<h3>Comparison and Discussion</h3>

<p>
The analytical calculations approximate the handle as a
uniform cantilever beam, whereas the ANSYS model accounts
for the actual geometry, including the drive head,
transitions, and local stress concentrations.
Differences between the two methods can result from
geometry, boundary conditions, and load application.
</p>

<p>
[ADD YOUR SPECIFIC OBSERVATIONS ABOUT THE DIFFERENCES
BETWEEN YOUR BASELINE HAND CALCULATIONS AND ANSYS RESULTS.]
</p>
</section>

<!-- 3. MATERIAL SELECTION -->

<section>
<h2>03 | Material Selection</h2>

<p>
7075-T6 aluminum was selected for the redesigned torque
wrench. The alloy provides high strength relative to its
weight, good machinability, and a lower elastic modulus
than steel.
</p>

<p>
The lower elastic modulus is particularly beneficial
because the design requires at least one inch of elastic
deflection at the rated torque. The relatively high yield
strength also allows the handle to meet the strength
requirement without excessive material.
</p>

<h3>Selected Material Properties</h3>

<table>
<tr><th>Property</th><th>7075-T6 Value</th></tr>
<tr><td>Young's modulus</td><td>10.5 Msi</td></tr>
<tr><td>Poisson's ratio</td><td>0.325</td></tr>
<tr><td>Yield strength</td><td>73 ksi</td></tr>
<tr><td>Fracture toughness</td><td>24.3 ksi√in</td></tr>
<tr><td>Fatigue strength</td><td>37 ksi</td></tr>
<tr><td>Density</td><td>0.101 lb/in³</td></tr>
<tr><td>Material cost</td><td>$2.57/lb</td></tr>
</table>

<p class="note">
Material properties are the values used in the analytical
design model. Verify their applicability, especially
fatigue strength and fracture toughness, against the
specific material condition and orientation in Granta.
</p>
</section>

<!-- 4. FINAL DESIGN -->

<section>
<h2>04 | Redesigned Torque Wrench</h2>

<p>
The handle geometry was modified to increase elastic
deflection while maintaining acceptable stress levels.
The final analytical design uses a rectangular
cross section and 7075-T6 aluminum.
</p>

<h3>Final Design Dimensions</h3>

<div class="metrics">
    <div class="metric">
        <strong>19 in</strong>
        <span>Effective length</span>
    </div>
    <div class="metric">
        <strong>0.60 in</strong>
        <span>Cross-section width</span>
    </div>
    <div class="metric">
        <strong>0.50 in</strong>
        <span>Bending depth</span>
    </div>
    <div class="metric">
        <strong>600</strong>
        <span>Rated torque (in-lbf)</span>
    </div>
</div>

<h3>CAD Model</h3>

<div class="image-placeholder">
    [INSERT FINAL CAD ISOMETRIC VIEW]
    <br>Final torque wrench assembly
</div>

<div class="image-placeholder">
    [INSERT DIMENSIONED CAD VIEW]
    <br>Key dimensions and cross-sectional geometry
</div>

<h3>Analytical Method</h3>

<p>
The applied torque was converted into an equivalent
transverse force at the end of the handle:
</p>

<div class="equation">
    F = T/L = 600/19 = 31.58 lbf
</div>

<p>
The handle was approximated as a cantilever beam with
a rectangular cross section.
</p>

<div class="equation">
    I = bh³/12
</div>

<div class="equation">
    σmax = Mc/I = 6M/(bh²)
</div>

<div class="equation">
    δ = FL³/(3EI)
</div>

<h3>Analytical Design Results</h3>

<div class="metrics">
    <div class="metric">
        <strong>1.101 in</strong>
        <span>Load-point deflection</span>
    </div>
    <div class="metric">
        <strong>24.00 ksi</strong>
        <span>Maximum normal stress</span>
    </div>
    <div class="metric">
        <strong>0.576 lb</strong>
        <span>Estimated handle weight</span>
    </div>
    <div class="metric">
        <strong>$1.48</strong>
        <span>Estimated material cost</span>
    </div>
</div>

<h3>Safety Factor Calculations</h3>

<table>
<tr><th>Failure Mode</th><th>Calculation</th><th>Result</th><th>Requirement</th></tr>
<tr>
<td>Yielding</td>
<td>Sy / σmax</td>
<td>3.04</td>
<td>2.0</td>
</tr>
<tr>
<td>Crack growth</td>
<td>KIC / KI</td>
<td>2.55</td>
<td>2.0</td>
</tr>
<tr>
<td>Fatigue</td>
<td>Sfatigue / σa</td>
<td>1.54</td>
<td>1.5</td>
</tr>
</table>

<h3>Design Requirement Verification</h3>

<table>
<tr><th>Requirement</th><th>Calculated Result</th><th>Status</th></tr>
<tr>
<td>Deflection ≥ 1.0 in</td>
<td>1.101 in</td>
<td class="pass">PASS</td>
</tr>
<tr>
<td>Strength SF ≥ 2.0</td>
<td>3.04</td>
<td class="pass">PASS</td>
</tr>
<tr>
<td>Fracture SF ≥ 2.0</td>
<td>2.55</td>
<td class="pass">PASS</td>
</tr>
<tr>
<td>Fatigue SF ≥ 1.5</td>
<td>1.54</td>
<td class="pass">PASS</td>
</tr>
</table>

<p>
The analytical design satisfies all four requirements.
The fatigue safety factor is relatively close to the
minimum allowable value, making fatigue performance
particularly important during FEM validation and any
subsequent design modifications.
</p>

</section>

<!-- 5. FEM -->

<section>
<h2>05 | Finite Element Analysis</h2>

<p>
The redesigned CAD geometry was imported into ANSYS
Mechanical for structural validation. A static structural
analysis was performed using the rated torque condition.
</p>

<h3>Loading and Boundary Conditions</h3>

<p>
The assignment specifies a fixed support over the upper
0.4 inches of the drive. The applied torque was represented
by an equivalent lateral force:
</p>

<div class="equation">
    F = T/L = 600/19 = 31.58 lbf
</div>

<div class="image-placeholder">
    [INSERT ANSYS BOUNDARY CONDITION SCREENSHOT]
    <br>Fixed support and applied lateral force
</div>

<h3>Maximum Normal Stress</h3>

<div class="image-placeholder">
    [INSERT ANSYS MAXIMUM NORMAL STRESS CONTOUR]
    <br>Maximum normal stress distribution
</div>

<p>
The maximum normal stress was evaluated throughout the
model, including geometric transitions and the drive
connection.
</p>

<p>
ANSYS maximum normal stress: <strong>[INSERT VALUE] ksi</strong>
</p>

<h3>Total Deformation</h3>

<div class="image-placeholder">
    [INSERT ANSYS TOTAL DEFORMATION CONTOUR]
    <br>Total deformation under the rated load
</div>

<p>
ANSYS maximum total deformation:
<strong>[INSERT VALUE] in</strong>
</p>

<p>
ANSYS load-point directional deformation:
<strong>[INSERT VALUE] in</strong>
</p>

<h3>FEM vs. Analytical Results</h3>

<table>
<tr>
<th>Parameter</th>
<th>Hand Calculation</th>
<th>ANSYS</th>
</tr>
<tr>
<td>Maximum normal stress</td>
<td>24.00 ksi</td>
<td>[INSERT VALUE]</td>
</tr>
<tr>
<td>Load-point deflection</td>
<td>1.101 in</td>
<td>[INSERT VALUE]</td>
</tr>
</table>

<h3>Discussion of FEM Results</h3>

<p>
The hand calculations model the wrench as a uniform
rectangular cantilever beam. The finite element model
provides a more detailed representation of the actual
geometry and can capture local stress concentrations,
changes in cross section, and the influence of the
drive connection.
</p>

<p>
Differences in deformation may also result from the
location and extent of the fixed support, the applied
force, and the direction of displacement being measured.
In particular, the analytical deflection represents
displacement in the direction of the applied load at
the load point, while ANSYS total deformation represents
the magnitude of the displacement vector.
</p>

<p>
[ADD YOUR ACTUAL COMPARISON AND EXPLAIN WHETHER THE
FINAL FEM MODEL SATISFIES THE DESIGN REQUIREMENTS.]
</p>
</section>

<!-- 6. ECONOMICS AND ENVIRONMENT -->

<section>
<h2>06 | Economic and Environmental Considerations</h2>

<h3>Weight and Cost</h3>

<table>
<tr><th>Parameter</th><th>Estimated Value</th></tr>
<tr><td>Handle volume</td><td>5.70 in³</td></tr>
<tr><td>Handle weight</td><td>0.576 lb</td></tr>
<tr><td>Material cost</td><td>$1.48</td></tr>
</table>

<p>
The weight and material cost were calculated using the
uniform rectangular handle approximation. These values
do not include the drive head, additional grip geometry,
manufacturing costs, or assembly hardware.
</p>

<h3>Material Considerations</h3>

<ul>
<li><strong>Recyclability:</strong> Aluminum is recyclable and can be recovered at the end of the product's service life.</li>
<li><strong>Machinability:</strong> 7075-T6 offers good machinability and is suitable for conventional CNC manufacturing.</li>
<li><strong>Corrosion resistance:</strong> 7075 has lower corrosion resistance than 6061 and may benefit from protective surface treatments.</li>
<li><strong>Weight:</strong> Its relatively low density reduces the weight of the finished wrench.</li>
<li><strong>Cost:</strong> The material cost is relatively low compared with many high-performance alloys, although actual stock and manufacturing costs vary.</li>
</ul>

</section>

<!-- 7. REFLECTION -->

<section>
<h2>07 | Design Reflection</h2>

<h3>1. Additional Design Considerations</h3>

<p>
A commercial torque wrench would require consideration
of manufacturing cost, material waste, corrosion
protection, long-term durability, calibration accuracy,
and user safety. The design would also need to account
for ergonomics, grip comfort, readability of the
indicator, and resistance to accidental overload.
Manufacturing tolerances and quality control would be
important to ensure consistent performance across
multiple units.
</p>

<h3>2. Additional Knowledge and Skills</h3>

<p>
Further knowledge of fatigue testing, fracture mechanics,
material processing, machining, and finite element
analysis would be necessary to fully develop the design.
Additional testing would be required to characterize
the actual deflection response, establish calibration
accuracy, and validate performance over repeated
loading cycles.
</p>

<h3>3. Acquiring Additional Engineering Knowledge</h3>

<p>
I would seek information through engineering standards,
material datasheets, technical publications, and
consultation with experienced design and manufacturing
engineers. Prototype testing and collaboration with
manufacturing specialists would also provide practical
knowledge that cannot be fully captured through
analytical calculations alone.
</p>

<h3>4. Importance of Lifelong Learning</h3>

<p>
Engineering design requires continuous learning because
materials, manufacturing processes, analytical methods,
and industry standards are constantly evolving.
Developing the ability to independently research,
evaluate, and apply new information is essential for
making informed engineering decisions. Throughout my
career, I intend to approach continuous learning through
hands-on projects, technical collaboration, and ongoing
development of analytical and manufacturing skills.
</p>

</section>

<!-- CONCLUSION -->

<section>
<h2>08 | Conclusion</h2>

<p>
The torque wrench design was developed through analytical
beam calculations, material selection, and finite element
validation. 7075-T6 aluminum was selected to balance
strength, weight, and elastic deflection.
</p>

<p>
The final analytical design uses a 19-inch effective
length and a 0.6 × 0.5-inch rectangular cross section.
The hand calculations predict 1.101 inches of
load-point deflection and satisfy the required static,
fracture, and fatigue safety factors.
</p>

<p>
The final ANSYS results will be used to evaluate the
performance of the actual geometry and identify
differences between the simplified analytical model
and the finite element model.
</p>

</section>

</div>

<footer>
MAE 3270 | Fall 2026 | Torque Wrench Design Project
</footer>

</body>
</html>
