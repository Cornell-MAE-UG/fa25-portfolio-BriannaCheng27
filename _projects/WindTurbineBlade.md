---
layout: project
title: Wind Turbine Blade Design Project
description: Design Project
technologies: Pythong and Fusion 360
image: /assets/images/FullBlade.png
---


MAE 4272: Fluids and Heat Transfer Laboratory
Fall 2026


Project Overview:

For this open ended design project, my team and I designed, manufactured, and tested a wind turbine blade that could perform better than a baseline blade given in class. The goal was to see how well our blade would compare under the same wind conditions. Ideally our goal was to improve the blade's overall efficiency by changing its chord length, twist, and overall shape to generate more power from the wind. We designed a three blade rotor using the NACA 4412 airfoil, with a target wind speed of 4.8 m/s and rotational speed of 1,500 RPM. Throughout the project, we used aerodynamic calculations, CAD modeling, and experimental testing to see how our design choices affected the blade's performance.

Our blade (white) vs baseline blade (grey)

<img src="{{ '/assets/images/windblade.jpg' | relative_url }}"
     alt="Wind turbine blade"
     style="width: 500px; max-width: 100%; height: auto;">

Design Process: 

We started by looking at the factors that affect the lift and drag forces acting on a wind turbine blade. Our group decided to use the same NACA 4412 airfoil as the baseline blade so we could focus on improving the blade geometry rather than changing the airfoil itself. We used the Betz–Glauert equations to calculate the chord length and twist angle at 20 different sections along the blade. These calculations helped us determine how the blade should change from the root to the tip while maintaining a favorable angle of attack. From there, we used a Python script in Autodesk Fusion to create the 3D model. The script generated the airfoil profiles, adjusted their chord lengths and twist angles, and connected them to form the final blade. Our final design was about 5 inches long, with a tapered shape and roughly 51° of twist. We also made the inner part of the blade wider to provide extra strength near the hub. Before manufacturing, we used a Blade Element Momentum (BEM) model to estimate the power and torque our blade would produce. We also checked the expected structural loads to make sure the blade could handle the forces during testing. Once we finalized the design, the blade was 3D printed using Accura 25 resin.

Here is the CAD of our blade: 

<img src="{{ '/assets/images/BladeTop.png' | relative_url }}"
     alt="Wind turbine blade"
     style="width: 700px; max-width: 100%; height: auto;">

<img src="{{ '/assets/images/Bladefront.png' | relative_url }}"
     alt="Wind turbine blade"
     style="width: 300px; max-width: 100%; height: auto;">

<img src="{{ '/assets/images/BladeRadius.png' | relative_url }}"
     alt="Wind turbine blade"
     style="width: 300px; max-width: 100%; height: auto;">

Testing Summary:

To test our design, we mounted the blades in a wind tunnel and ran them at several different wind speeds. We gradually increased the brake load to change the rotational speed and recorded the torque and RPM at each setting. We then used these measurements to calculate power, tip speed ratio (TSR), power coefficient (Cp), and torque coefficient (Cq). At our design wind speed of 4.8 m/s, our blade reached a maximum power of approximately 0.3 W at 1,640 RPM, which was close to our target of 1,500 RPM. However, it produced about 30% less peak power than the baseline Blade 7. When we compared the normalized power and torque coefficients, our blade performed better at its peak in the plotted comparisons, even though it generated less total power.One of the biggest things we learned from testing was that our original twist calculations did not account for the hub radius correctly. Because of this, the inner 31% of our blade had a negative angle of attack, which may have reduced the amount of useful torque it produced. We also found that our BEM model predicted much higher power than we actually measured, showing how important it is to check modeling assumptions against experimental results.

Here are the plots generated from our results:

<img src="{{ '/assets/images/COp.png' | relative_url }}"
     alt="Wind turbine blade"
     style="width: 400px; max-width: 100%; height: auto;">

<img src="{{ '/assets/images/COt.png' | relative_url }}"
     alt="Wind turbine blade"
     style="width: 400px; max-width: 100%; height: auto;">


My Contribution:

I helped with the blade design and testing process. After testing I worked on understanding how the blade's geometry affected its aerodynamic performance and helped compare our experimental results with those of the baseline blade. I also helped identify possible reasons why our blade performed differently than expected, including the twist distribution and differences between our predicted and actual results. Through this project, I gained more experience with aerodynamic modeling, interpreting experimental data, and using test results to evaluate engineering design decisions.


Click <a href="{{ "/assets/FinalBladeDesignReport.pdf" | relative_url }}">here</a> for my final project write-up.
