---
title: 'Why a Carbon Fiber Jet Can Break on the Inside and Look Fine on the Outside'
description: 'A rubber bumper moving at 1.1 mph broke three fuselage frames in a lab test, and the skin outside showed no visible damage. Here is why composites hide their injuries.'
pubDate: 'Dec 31 2026'
---

Researchers at UC San Diego drove a rubber bumper into a carbon fiber fuselage panel twice, at about 1.1 miles per hour. By the end of the second hit, three of the frames inside had broken. The skin outside showed no visible damage.

On an aluminum airplane, a dent is a receipt. Metal yields (bends past the point where it can spring back), so a hard hit leaves a mark. A mechanic on a walk-around can see it, measure it, and decide what happens next. Decades of inspection habits grew up around that one convenient fact.

Carbon fiber doesn't hand out receipts. The fibers stretch a little, then snap back or break. There's almost no in-between where the material stays bent. So a composite skin can take a big shove, flex inward, and pop back to nearly its original shape, while the parts behind it stay broken. The intuition we all have from cars, that no dent means no damage, stops working.

## The direction nobody reinforced

I already had half of this explanation sitting in an old homework assignment. In Aerospace Materials at Rutgers I calculated how a carbon fiber ply (a single thin layer of fibers in resin) responds to load at different fiber angles. The ply was 145 GPa stiff along the fibers and 10 GPa across them. A gigapascal, or GPa, is a unit of stiffness, and aluminum sits around 70.

Look at my results table, though, and something is missing. It lists stress along the fibers, stress across the fibers, and shear in the plane of the sheet. Three kinds of stress, all flat. Nothing in it describes what happens through the thickness, because the standard thin-ply math assumes those stresses are zero.

For a sheet being pulled or pushed along its surface, that's a fair assumption. For a sheet getting hit from the side, it leaves out the part that breaks.

A real skin is a stack of these plies, each pointing its fibers in a different direction. That covers you every way you can pull within the sheet. But no fibers run from one ply to the next. In a standard layup, the only thing holding layer 5 to layer 6 is a thin film of resin. Picture a stack of plywood sheets where the wood is superb and the glue is just okay.

Now bend that stack. Flex a paperback and watch the page edges slide past each other. Glued plies want to do the same thing, and the resin has to stop them. That sliding stress is called **interlaminar shear** (shear between layers). When the resin loses, the layers peel apart. That's a **delamination**, and it can sit entirely inside the skin with nothing showing on the surface.

A delaminated skin can still do well in tension, because the fibers are intact and still pulling. Compression is the problem. A thin layer resists bending with the cube of its thickness, so splitting one stack into two loose halves leaves each half with an eighth of the original bending stiffness. Add them together and you have a quarter of what you started with. Nothing was removed and the part weighs the same, but squeeze it and those thin layers can buckle outward.

The San Diego tests, published by the FAA in 2019, show the same problem at the scale of an airplane. The panel was about 6 by 8 feet, with stringers (long stiffeners running along the skin) and curved frames, the ribs that keep a fuselage round. The bumper was a meter long and soft, like the ones on cargo loaders.

The softness made the damage harder to see. A hard metal indenter concentrated the force and punched through the skin, which anyone would notice. The rubber spread the force out, so the skin survived and passed the load inward. Nine shear ties (the brackets connecting skin to frame) fractured. Then the frames twisted and broke near their supports, well away from where the bumper touched.

A day later the skin had a leftover dent of 4.5 millimeters, spread over more than a meter. The researchers noted that it was hard to see by eye.

## A belt loader is a structural load case

This matters because airplanes get bumped all the time. The FAA report cites an airline industry figure that ground equipment causes half of all major aircraft damage. It also clocked a belt loader weighing about 6,700 pounds near a parked jet. At 2 mph that machine carries roughly 1,500 joules (a joule is a unit of energy), which I worked out is like dropping a 22-pound weight from about 50 feet.

A British Airways 787-8 became a live example this year. It was reportedly hit on the underside by ground equipment in Pittsburgh on August 28, and in November it was still being reported as stuck there. Outlets disagree on which vehicle hit it, and I haven't seen an official damage report, so I can't say how much of the delay came from the composite structure. But the 787 is about half composite by weight, and on a structure like that, "how bad does it look?" is only the first question.

The rules plan for this. FAA guidance has a name for damage right at the edge of what an inspector can reliably spot: **barely visible impact damage**, or BVID. Designers have to assume it's there, unnoticed, and show the airplane still carries ultimate load (1.5 times the worst load expected in service). So part of the thickness in a composite skin is there to cover a hit nobody saw.

Severe vehicle collisions get their own category, because no design margin covers them. The FAA admits some won't leave clear visual signs, and it leans on people reporting what happened. Inspectors can then use ultrasound, which sends sound into the skin and listens for echoes from gaps between layers.

So the most important sensor on a composite jet might be the ramp worker who says, "I think I bumped it." With aluminum, the airplane would often have told on them. With carbon fiber, the report has to come from the person.

---

*Rohan Yadalla is an aerospace engineering student at Rutgers University finishing his final semester in December 2026. He's interning at AlphaWave, a healthcare AI startup, where he's building AI-powered tools for physician practices. He's actively exploring roles at the intersection of aerospace and AI systems. Connect on [LinkedIn](https://www.linkedin.com/in/rohan-yadalla/) or see his work on [GitHub](https://github.com/RohYada).*
