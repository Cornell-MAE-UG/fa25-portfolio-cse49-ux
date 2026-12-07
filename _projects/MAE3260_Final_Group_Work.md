---
layout: project
title: "MAE3260_Final_Group_Work"
description: "MAE 3260 final group work"
image: /assets/images/crosssection.png
imagealt: "MAE3260 final group work"
technologies: []
---

<section class="architecture-section">

<style>
.architecture-section {
  --accent: #3977a8;
  --dark: #172b3d;
  --muted: #64748b;
  --line: #dce4ec;
  --panel: #f5f8fb;
  font-family: inherit;
  color: var(--dark);
  margin: 55px 0;
}

.architecture-section h2 {
  font-size: 1.8rem;
  margin-bottom: 12px;
}

.architecture-section h3 {
  font-size: 1.15rem;
  margin: 28px 0 10px;
}

.architecture-section p {
  line-height: 1.75;
  color: #475569;
}

.architecture-section .intro {
  font-size: 1.05rem;
  max-width: 850px;
}

.architecture-section .diagram-container {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: 24px 12px;
  margin: 25px 0 12px;
  overflow-x: auto;
}

.architecture-section svg {
  display: block;
  width: 100%;
  min-width: 720px;
  height: auto;
}

.architecture-section .caption {
  font-size: .85rem;
  color: var(--muted);
  text-align: center;
  margin: 10px 0 30px;
}

.architecture-section .info-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
  margin: 22px 0;
}

.architecture-section .info-card {
  background: var(--panel);
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 18px;
}

.architecture-section .info-card h4 {
  margin: 0 0 8px;
  color: var(--dark);
}

.architecture-section .info-card p {
  margin: 0;
  font-size: .93rem;
}

.architecture-section .equation {
  background: var(--panel);
  border-left: 3px solid var(--accent);
  padding: 15px 20px;
  margin: 15px 0;
  font-family: Georgia, serif;
  font-size: 1.08rem;
  overflow-x: auto;
  color: var(--dark);
}

.architecture-section .step {
  display: flex;
  gap: 15px;
  margin: 20px 0;
}

.architecture-section .step-number {
  flex-shrink: 0;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: #e2edf6;
  color: var(--accent);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.architecture-section .step-content h4 {
  margin: 2px 0 5px;
}

.architecture-section .step-content p {
  margin: 0;
  font-size: .95rem;
}

.architecture-section .takeaway {
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 22px;
  margin-top: 25px;
}

.architecture-section .takeaway strong {
  color: var(--accent);
}

@media (max-width: 650px) {
  .architecture-section .info-grid {
    grid-template-columns: 1fr;
  }
}
</style>

<h2>Feedback Control Architecture & Block Diagram</h2>

<p class="intro">
The primary objective of the block diagram was to translate the physical
eddy current braking mechanism into a closed-loop control system. The
architecture connects the payload's rotational motion, encoder feedback,
PID controller, and electromagnet current to regulate the payload's
descent velocity.
</p>

<h3>System Block Diagram</h3>

<div class="diagram-container">
<svg viewBox="0 0 1000 440"
     xmlns="http://www.w3.org/2000/svg"
     role="img"
     aria-label="Closed-loop eddy current braking control system">

<defs>
  <marker id="arrow" markerWidth="9" markerHeight="9"
          refX="7" refY="4" orient="auto">
    <path d="M0 0 L8 4 L0 8 Z" fill="#52677c"/>
  </marker>
  <marker id="blueArrow" markerWidth="9" markerHeight="9"
          refX="7" refY="4" orient="auto">
    <path d="M0 0 L8 4 L0 8 Z" fill="#3977a8"/>
  </marker>
</defs>

<!-- Reference input -->
<text x="24" y="123" font-size="14" fill="#172b3d"
      font-weight="bold">v ref</text>
<text x="24" y="143" font-size="11" fill="#64748b">
  Desired descent speed
</text>

<path d="M25 165 H105" stroke="#52677c"
      stroke-width="2" fill="none" marker-end="url(#arrow)"/>

<!-- Reference conversion -->
<rect x="110" y="125" width="125" height="80"
      rx="8" fill="#e6eff7" stroke="#3977a8" stroke-width="1.5"/>
<text x="172" y="153" text-anchor="middle"
      font-size="14" font-weight="bold" fill="#172b3d">
  Reference
</text>
<text x="172" y="173" text-anchor="middle"
      font-size="13" fill="#172b3d">Conversion</text>
<text x="172" y="192" text-anchor="middle"
      font-size="12" fill="#3977a8">ω ref = v ref / r</text>

<path d="M235 165 H290" stroke="#52677c"
      stroke-width="2" fill="none" marker-end="url(#arrow)"/>

<!-- Summing junction -->
<circle cx="310" cy="165" r="20"
        fill="white" stroke="#52677c" stroke-width="2"/>
<text x="310" y="157" text-anchor="middle"
      font-size="15" fill="#172b3d">−</text>
<text x="310" y="179" text-anchor="middle"
      font-size="15" fill="#172b3d">+</text>
<text x="310" y="210" text-anchor="middle"
      font-size="12" fill="#64748b">Error e(t)</text>

<path d="M330 165 H370" stroke="#52677c"
      stroke-width="2" fill="none" marker-end="url(#arrow)"/>

<!-- Controller -->
<rect x="375" y="125" width="120" height="80"
      rx="8" fill="#e6eff7" stroke="#3977a8" stroke-width="1.5"/>
<text x="435" y="154" text-anchor="middle"
      font-size="15" font-weight="bold" fill="#172b3d">PI / PID</text>
<text x="435" y="174" text-anchor="middle"
      font-size="13" fill="#172b3d">Controller</text>
<text x="435" y="191" text-anchor="middle"
      font-size="11" fill="#64748b">Current command</text>

<path d="M495 165 H535" stroke="#52677c"
      stroke-width="2" fill="none" marker-end="url(#arrow)"/>

<!-- Current limiter -->
<rect x="540" y="125" width="115" height="80"
      rx="8" fill="#fef3e2" stroke="#c28a36" stroke-width="1.5"/>
<text x="597" y="155" text-anchor="middle"
      font-size="14" font-weight="bold" fill="#172b3d">
  Current
</text>
<text x="597" y="175" text-anchor="middle"
      font-size="14" fill="#172b3d">Limiter</text>
<text x="597" y="192" text-anchor="middle"
      font-size="11" fill="#64748b">I ≤ I max</text>

<path d="M655 165 H700" stroke="#52677c"
      stroke-width="2" fill="none" marker-end="url(#arrow)"/>

<!-- Plant -->
<rect x="705" y="115" width="145" height="100"
      rx="8" fill="#e8f1ec" stroke="#548568" stroke-width="1.5"/>
<text x="777" y="143" text-anchor="middle"
      font-size="15" font-weight="bold" fill="#172b3d">
  Plant
</text>
<text x="777" y="164" text-anchor="middle"
      font-size="12" fill="#172b3d">Electromagnetic</text>
<text x="777" y="181" text-anchor="middle"
      font-size="12" fill="#172b3d">Brake + Load</text>
<text x="777" y="200" text-anchor="middle"
      font-size="11" fill="#548568">τb = Kb I²ω</text>

<!-- Gravity disturbance -->
<text x="777" y="65" text-anchor="middle"
      font-size="13" fill="#64748b">mgr</text>
<path d="M777 72 V110" stroke="#52677c"
      stroke-width="1.8" fill="none" marker-end="url(#arrow)"/>

<!-- Angular velocity output -->
<path d="M850 165 H920" stroke="#52677c"
      stroke-width="2" fill="none" marker-end="url(#arrow)"/>
<text x="882" y="143" text-anchor="middle"
      font-size="14" font-weight="bold" fill="#172b3d">ω(t)</text>
<text x="920" y="190" text-anchor="end"
      font-size="11" fill="#64748b">rad/s</text>

<!-- Gain branch -->
<path d="M880 165 V265" stroke="#3977a8"
      stroke-width="2" fill="none" marker-end="url(#blueArrow)"/>

<rect x="825" y="275" width="110" height="65"
      rx="8" fill="#e6eff7" stroke="#3977a8" stroke-width="1.5"/>
<text x="880" y="300" text-anchor="middle"
      font-size="14" font-weight="bold" fill="#172b3d">Gain</text>
<text x="880" y="321" text-anchor="middle"
      font-size="14" fill="#3977a8">r</text>

<path d="M880 340 V375" stroke="#3977a8"
      stroke-width="2" fill="none" marker-end="url(#blueArrow)"/>
<text x="880" y="398" text-anchor="middle"
      font-size="13" font-weight="bold" fill="#172b3d">v(t) = rω(t)</text>
<text x="880" y="417" text-anchor="middle"
      font-size="11" fill="#64748b">Payload speed (m/s)</text>

<!-- Encoder feedback -->
<path d="M900 165 V345 H705" stroke="#52677c"
      stroke-width="2" fill="none" marker-end="url(#arrow)"/>

<rect x="570" y="310" width="130" height="70"
      rx="8" fill="#f0edf8" stroke="#8170a9" stroke-width="1.5"/>
<text x="635" y="338" text-anchor="middle"
      font-size="14" font-weight="bold" fill="#172b3d">Encoder</text>
<text x="635" y="357" text-anchor="middle"
      font-size="12" fill="#172b3d">Speed Sensor</text>
<text x="635" y="372" text-anchor="middle"
      font-size="10" fill="#64748b">Measures ω(t)</text>

<!-- Feedback return -->
<path d="M570 345 H310 V190"
      stroke="#52677c" stroke-width="2"
      fill="none" marker-end="url(#arrow)"/>

<text x="390" y="330" font-size="12"
      fill="#64748b">Measured angular velocity</text>

</svg>
</div>

<p class="caption">
Figure 1. Proposed closed-loop feedback architecture for the actively
controlled eddy current braking system.
</p>

<h3>Signal Flow and Component Functions</h3>

<p>
The system operates by continuously measuring the payload's rotational
speed and adjusting the electromagnet current to achieve the desired
descent velocity. Each block represents a different stage of the
feedback control process.
</p>

<div class="info-grid">

<div class="info-card">
<h4>01. Reference Input</h4>
<p>
The desired landing speed is established as the reference input.
Because the encoder measures angular velocity, the linear speed
reference is converted using the spool radius:
</p>
<div class="equation">ω<sub>ref</sub> = v<sub>ref</sub> / r</div>
</div>

<div class="info-card">
<h4>02. Summing Junction</h4>
<p>
The measured angular velocity is compared with the reference
to determine the control error. A positive error indicates that
the payload is descending too quickly.
</p>
<div class="equation">e(t) = ω(t) − ω<sub>ref</sub>(t)</div>
</div>

<div class="info-card">
<h4>03. PID Controller</h4>
<p>
The controller processes the velocity error and calculates the
electromagnet current required to adjust the braking torque.
The proportional, integral, and derivative terms determine the
controller response.
</p>
<div class="equation">
I(t) = K<sub>p</sub>e(t) +
K<sub>i</sub> ∫ e(t)dt +
K<sub>d</sub> de(t)/dt
</div>
</div>

<div class="info-card">
<h4>04. Current Limiter</h4>
<p>
The current limiter constrains the controller output to prevent
excessive electrical demand on the aircraft. This ensures that
the requested braking torque remains within the available
electrical power budget.
</p>
<div class="equation">0 ≤ I(t) ≤ I<sub>max</sub></div>
</div>

<div class="info-card">
<h4>05. Plant: Brake + Load</h4>
<p>
The plant represents the mechanical and electromagnetic
dynamics of the payload, spool, and conductive disk. The
electromagnet generates braking torque that opposes rotation.
</p>
<div class="equation">
τ<sub>b</sub> = K<sub>b</sub>I²ω
</div>
</div>

<div class="info-card">
<h4>06. Encoder Feedback</h4>
<p>
An encoder measures the rotational velocity of the spool.
This measurement is returned to the summing junction,
allowing the controller to continuously respond to changes
in the payload's descent speed.
</p>
<div class="equation">v(t) = rω(t)</div>
</div>

</div>

<h3>How the Feedback Loop Works</h3>

<div class="step">
<div class="step-number">1</div>
<div class="step-content">
<h4>Measure the descent speed</h4>
<p>
As the payload descends, the spool rotates and the encoder
continuously measures its angular velocity.
</p>
</div>
</div>

<div class="step">
<div class="step-number">2</div>
<div class="step-content">
<h4>Calculate the velocity error</h4>
<p>
The measured angular velocity is compared against the desired
reference speed. The difference determines whether additional
braking is required.
</p>
</div>
</div>

<div class="step">
<div class="step-number">3</div>
<div class="step-content">
<h4>Adjust electromagnet current</h4>
<p>
The controller calculates a current command, which passes
through the current limiter before being applied to the
electromagnet.
</p>
</div>
</div>

<div class="step">
<div class="step-number">4</div>
<div class="step-content">
<h4>Generate electromagnetic braking torque</h4>
<p>
The electromagnet induces eddy currents in the conductive
disk. Their interaction with the magnetic field produces
an opposing torque, reducing the spool's rotational velocity.
</p>
</div>
</div>

<div class="step">
<div class="step-number">5</div>
<div class="step-content">
<h4>Repeat through feedback</h4>
<p>
The encoder measures the updated rotational velocity and
returns the signal to the controller. This continuous feedback
process allows the system to adapt its braking response
throughout the descent.
</p>
</div>
</div>

<h3>Connecting the Block Diagram to System Dynamics</h3>

<p>
The block diagram provides a simplified representation of the
physical system. The relationship between the payload's
translational motion and the spool's rotational motion is
established through the kinematic constraint:
</p>

<div class="equation">
v(t) = rω(t)
</div>

<p>
Combining the translational and rotational equations of motion
produces an equivalent rotational model:
</p>

<div class="equation">
J<sub>eq</sub>ω̇ + (b + K<sub>b</sub>I²)ω = mgr
</div>

<p>
where J<sub>eq</sub> = J + mr² represents the equivalent
rotational inertia of the spool and suspended payload.
The braking torque is dependent on both the electromagnet
current and the rotational velocity.
</p>

<p>
This relationship explains why the feedback architecture is
necessary. Since the payload mass is unknown before competition,
a fixed braking current may not provide the same descent
performance across all payload conditions. By continuously
adjusting current based on measured velocity, the controller
can compensate for changes in the system's operating conditions.
</p>

<div class="takeaway">
<strong>Key Takeaway</strong>
<p>
The block diagram translates the physical eddy current braking
mechanism into a closed-loop control architecture. By connecting
encoder measurements to a PID controller and a current-limited
electromagnet, the system can continuously adjust braking torque
based on the payload's measured rotational velocity. This
architecture provides the foundation for developing and evaluating
an adaptive braking system capable of accommodating variable
payload masses.
</p>
</div>

</section>
