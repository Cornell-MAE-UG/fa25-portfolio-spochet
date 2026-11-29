---
layout: project
title: Fluids and Heat Transfer Laboratory Blade Design
description: MAE 4272 Fluids and Heat Transfer Laboratory Blade Design
technologies: [Computation]
image: /assets/images/turbineimage.jpeg
---

<figure>
  <img src="/assets/images/turbinetest.jpeg"
       alt="3D-printed wind turbine rotor mounted in the Big Blue suction wind tunnel"
       style="max-width:100%; height:auto;">
  <figcaption>The 3D-printed SD7037 rotor mounted on the brake inside the Big Blue suction wind tunnel.</figcaption>
</figure>

</br>

Project overview

Our team designed a three-blade small wind turbine rotor (6 in blades on a 1 in hub) to maximize average shaft power in realistic wind, modeled as a Weibull distribution centered near 5 m/s. The design had to respect real hardware limits: a magnetic-particle brake with a fixed torque range, a 2000 rpm design speed cap, axial clearance limits, and the strength of 3D-printed Accura 25 resin. Our design predicted 2.05 W of mean power.
</br>

Design process

We modeled the rotor with blade element momentum (BEM) theory and used MATLAB to optimize ten variables at once: rotation speed, chord at four stations, and pitch at five. We compared ten airfoils under identical constraints. The SD7037 won (2.05 W versus 1.82 W for the runner-up and 1.37 W for our earlier NACA 4412 blade). The final design runs at 1494 rpm, with chord tapering from 31 mm to 11 mm and twist from about 23° at the root to −4° at the tip. Before testing, we wrote down four testable hypotheses (low-Reynolds-number drag, stall delay, peak power coefficient, and stress) so the experiment would check our assumptions rather than just confirm them.
</br>

Testing and analysis

We tested the printed blades in a suction wind tunnel at about 3.6, 4.1, and 4.5 m/s, measuring wind speed with a Pitot tube, rotation rate with a tachometer, and power by loading the rotor with a magnetic-particle brake. The blade reached a peak power coefficient of 0.22 near the design tip speed ratio and delivered 1.22 W at the brake. Over the tested wind speeds, it produced about 73% of the predicted power. Two findings stood out. First, the unloaded rotor spun 44 to 62% faster than predicted and began vibrating near 3000 rpm. A structural frequency analysis traced this to resonance, where the blade's second bending mode crosses the 3-per-revolution excitation at 3094 rpm. Second, the brake's torque calibration assumed the wrong coil, which we caught from the stall-current data and corrected. We then refitted the model to our measurements, which showed that two of our four hypotheses were not supported. Rig friction and brake-calibration uncertainty limited how precisely we could pin down the blade's true power (between 1.35 and 2.13 W). We proposed a second iteration with constrained free-wheel speed and blade frequencies, and recommended a static brake calibration before re-optimizing.
</br>

<figure>
  <img src="/assets/images/turbinegraph.png"
       alt="Plot of measured brake power versus rotation rate compared with original and recalibrated model predictions"
       style="max-width:100%; height:auto;">
  <figcaption>Measured brake power (markers) vs. the original BEM prediction (dashed) and the model recalibrated on test data (solid), at three wind speeds.</figcaption>
</figure>
</br>

My contribution

I ran the wind tunnel tests, operating Big Blue and the brake to collect data at each wind speed. I also supported the team's CAD work, helping generate the blade dimensions from our optimized design and working with teammates to turn them into a printable model. The test data we collected exposed the resonance near 3000 rpm and the brake calibration issue.

</br>
</br>
</br>