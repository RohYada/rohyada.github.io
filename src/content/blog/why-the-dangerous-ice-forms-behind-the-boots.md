---
title: 'Why the Ice That Kills Airplanes Forms Behind the De-Icing Boots'
description: 'Ice thinner than a grain of salt can cost a wing a fifth of its lift, and the spot where it does the most damage is just behind the equipment built to remove it.'
pubDate: 'Sep 06 2026'
---

Ice thinner than a grain of salt, sitting in the right place on a wing, can take away a fifth of that wing's lift. The right place is usually not the leading edge. It's a few inches behind it, just past where the de-icing equipment ends.

Most people picture aircraft icing as a weight problem. The plane flies through a cloud, picks up a coat of ice like a fence post in a storm, gets heavy, and sinks. That's almost never it. A bad accretion on a commuter airplane might weigh a couple hundred pounds, which is a passenger and a bag.

What brings it down is shape. A wing is a very specific curve, and ice rewrites that curve in the one place the airflow won't tolerate it.

## The Boundary Layer Doesn't Forgive Roughness

Right against the skin of a wing is a thin sheet of air dragged along by friction, stopped dead at the surface and at full flight speed a few millimeters out. That sheet is the **boundary layer**, and it decides whether the wing works. Past the thickest point it has to travel into rising pressure, essentially running uphill, and it's already low on energy. If it runs out before it reaches the trailing edge, the flow peels off the surface and lift collapses. That's a stall.

Roughness makes that uphill run harder. It thickens the boundary layer and drains it early, so separation starts sooner. The numbers from NASA's Icing Research Tunnel are worse than you'd guess. Sandpaper-scale roughness about 0.13 mm tall (five thousandths of an inch, roughly a grain of table salt) can cut a wing's maximum lift by 20%. Bump that to 0.76 mm and the loss reaches 40%. A distinct ridge of ice, the kind that grows into two "horns" straddling the leading edge, took 21% off maximum lift in one tunnel study, pulled the stall angle in by about 4 degrees, and added 17% to over 100% drag near the clean wing's stall angle.

Here's the part that took me a while to actually feel. In my aerodynamics class at Rutgers I built a MATLAB model of the NACA 2412 lift curve using thin airfoil theory, which assumes the flow stays glued to the surface everywhere. It gives you a clean straight line. Later I ran the same airfoil in XFOIL and forced the boundary layer to go turbulent at 2% of the chord, a crude way to fake a rough leading edge. The straight part of the curve barely moved. What changed was the top. The peak dropped and the stall angle came in several degrees. That's the uncomfortable part: at normal cruise angles an iced wing feels normal, because the straight part of the curve is where you live. The wing is still a wing right up until it isn't, and the warning band you'd normally get has been quietly deleted.

## Why the Ice Lands Where the Boots Aren't

De-icing boots (inflatable rubber strips that crack ice off the leading edge) and heated leading edges both protect a narrow band, typically the first 10 to 15% of the wing's chord. That's deliberate, and for most icing it's correct: cloud droplets are tiny. A 20 micron droplet has almost no inertia, so it follows the air as it curves around the nose of the wing and only hits within the first few percent of chord. Protect that strip and you've protected the wing.

Supercooled large droplets break the assumption. "Supercooled" means liquid water sitting below freezing, waiting for something to touch so it can freeze, which is the normal state of water in a lot of clouds. The large ones, freezing drizzle and freezing rain, can be ten times the diameter and hundreds of times the mass. They have too much momentum to turn with the air, so they punch through the curving streamlines, splash, and run aft before freezing. The ice ends up as a ridge just behind the protected strip, near the peak suction point where the boundary layer is already at its most fragile. The boots can be cycling perfectly and never touch it.

That ridge does something worse than shave off lift. It can sit ahead of the ailerons and start separating flow over one wing before the other, which turns a symmetric problem into a roll. And because a stall warning system is usually calibrated to the clean wing's critical angle, the airplane can stall several degrees before the horn ever sounds.

## The Nome Crash Made the Point in Public

On February 6, 2025, a Cessna 208B Caravan operating as Bering Air Flight 445 went down on sea ice near Nome, Alaska, killing all ten people aboard. The NTSB's final report, released July 30, 2026, found the ice protection system worked as designed and kept the protected surfaces clean. It had flown into supercooled large droplet conditions worse than forecast. Another Bering Air pilot on the same route that day described "incredibly spiky" ice, an inch to an inch and a half thick, building up behind the protected surfaces. The Caravan was also about 736 pounds over its maximum takeoff weight and 991 over the known-icing limit, and extra weight means flying at a higher angle of attack for the same speed. The margin was already thin before the ice took a slice out of it. Airspeed decayed, and the wing stalled.

Regulators had started catching up before this. In 2014 the FAA added Appendix O to Part 25, which finally defined the freezing drizzle and freezing rain environment that certification testing had been allowed to ignore.

So the model worth carrying: icing is not a weight problem, and a working ice protection system is not a clean wing. What matters is roughness, where it sits, and how much stall margin was left before it got there. On Flight 445, all three went the wrong way at once.

---

*Rohan Yadalla is an aerospace engineering student at Rutgers University finishing his final semester in December 2026. He's interning at AlphaWave, a healthcare AI startup, where he's building AI-powered tools for physician practices. He's actively exploring roles at the intersection of aerospace and AI systems. Connect on [LinkedIn](https://www.linkedin.com/in/rohan-yadalla/) or see his work on [GitHub](https://github.com/RohYada).*
