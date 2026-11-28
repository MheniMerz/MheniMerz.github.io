---
layout: post
section-type: post
title: "eight ways to catch a photon : a field guide to single-photon detectors"
category: 'networking'
tags: [ 'networking', 'fiber', 'quantum' ]
---

almost every post on this blog ends in the same place. a photon comes out of a fiber, lands on something very cold or something biased very hard, and a time tagger writes down a number. i've written a lot about sources, fibers, switches and memories, and almost nothing about the thing at the end that decides whether any of it happened.

that's backwards, because the detector sets the rules for everything upstream. in [the fifteen-links post]({% post_url 2026-09-10-fifteen-links-at-once %}), heralding efficiency and detector jitter decided whether a full mesh beat a time-shared network. in [the aerial fiber post]({% post_url 2026-07-20-holding-entanglement-together-on-a-wire-in-the-wind %}), the nanowire detectors jittered by about 100 ps and the coincidence window was built around that. in [the quantum LAN post]({% post_url 2026-09-07-a-quantum-lan-on-deployed-fiber %}), one user had a detector that was only listening about half the time.

so this one is a survey. eight families of photon detector, how each one turns a photon into a voltage, and what each is good and bad at. it's the same format as [the fiber post]({% post_url 2026-01-03-five-kinds-of-fiber-and-when-to-use-which %}): how it's built, how it works, the deal, and when to use it. at the end there's a map that puts all of them on one chart, and a widget that shows what four of them do to the same stream of photons.

## the one job

a photon at 1550 nm carries 0.8 eV, about 1.3 × 10⁻¹⁹ joules. a one milliwatt laser pushes out roughly 8 × 10¹⁵ of them every second. one of them, on its own, is a very small thing.

put that one photon on an ordinary photodiode and, if you're lucky, it frees one electron. one electron spread over a nanosecond is a current of 0.16 nA. the amplifier behind the photodiode adds noise worth hundreds to thousands of electrons in the same nanosecond. the photon is in there somewhere, but you'll never find it.

so every single-photon detector does two jobs:

1. **conversion.** turn the photon into some excitation in a material: a free electron, an electron-hole pair, a handful of broken Cooper pairs, or a little heat.
2. **gain.** multiply that excitation until it's millions of electrons, or a temperature or frequency shift big enough to read, so it stands clear of the readout noise.

the whole taxonomy hangs off how each detector does those two things. conversion decides which wavelengths you can see, because the photon has to carry enough energy to create the excitation. gain decides the noise, the timing and the speed.

the energy part is easier to see than to read about:

<div class="qw" id="qw-gap" data-qw><div class="qw-hd"><span class="qw-t">is this photon big enough?</span><span class="qw-s">each bar starts at the energy it takes to make one excitation in that material and runs to the right. a photon can be absorbed by everything whose bar it falls on. photocathode thresholds are fuzzy in practice; the value here is the long-wavelength edge of the best red-sensitive types.</span><span class="qw-lg"><i style="background:#fff"></i>the photon<i style="background:#32c29e"></i>can absorb it<i style="background:#2c2c2c"></i>can't</span></div><div class="qw-ctl"><div class="qw-g"><span class="qw-l">jump to</span><span class="qw-b" data-grp="lam"><button type="button" data-v="600">600 nm, red</button><button type="button" data-v="850">850 nm</button><button type="button" data-v="1310">1310 nm</button><button type="button" data-v="1550" class="on" aria-pressed="true">1550 nm</button><button type="button" data-v="10000">10 µm, thermal IR</button></span></div></div><div class="qw-sl"><label class="qw-sr"><span class="qw-l">wavelength <b id="qwg-lv"></b></span><input type="range" id="qwg-l" min="0" max="1000" step="1" value="0"></label></div><svg class="qw-svg" id="qwg-plot" viewBox="0 0 640 262" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Photon energy against the excitation thresholds of common detector materials"></svg><div class="qw-out"><div class="qw-oi"><span class="qw-ok">photon energy</span><span class="qw-ov" id="qwg-e">-</span><span class="qw-os" id="qwg-j"></span></div><div class="qw-oi"><span class="qw-ok qw-ps">cooper pairs it can break in NbN</span><span class="qw-ov" id="qwg-c">-</span><span class="qw-os">upper bound, E / 2&Delta;</span></div><div class="qw-oi qw-grow"><span class="qw-ok qw-bs">who can absorb it</span><span class="qw-ov qw-txt" id="qwg-w">-</span></div></div><p class="qw-n" id="qwg-note"></p><noscript><p class="qw-n">At 1550 nm the photon carries 0.80 eV. That is below the bandgap of silicon (1.12 eV) and below any practical photocathode, but above InGaAs (0.75 eV) and germanium (0.66 eV), and about 260 times the pair-breaking energy of a thin NbN film. At 10 µm (0.12 eV) only narrow-gap semiconductors like InSb and superconductors are left.</p></noscript></div>

slide it from red to telecom and watch silicon drop out at about 1.1 µm. that one fact explains a lot of quantum optics. silicon detectors are cheap and good, so everything in the visible is easy. fiber is lowest loss at 1550 nm, where silicon can't see, so everything in a fiber network is hard.

now look at the purple bar. a superconductor's pair gap is a few meV, a few hundred times smaller than any semiconductor's. a telecom photon can break hundreds of Cooper pairs, and even a 10 µm photon breaks dozens. that's why superconducting detectors see almost everything. the catch is that the same small gap is why they have to be so cold. room temperature thermal energy is about 25 meV, which would break pairs all day long. at 2 K it's about 0.17 meV, and the superconductor stays quiet.

## the scorecard

every datasheet in this post quotes some version of the same numbers.

- **detection efficiency.** the chance that a photon arriving at the detector's input produces a click. "system" efficiency counts the losses in the fiber, the window and the coupling. "device" or "internal" efficiency doesn't. read the fine print.
- **dark count rate.** clicks per second with no light at all. stray light that leaks in gets counted too and often dominates.
- **timing jitter.** how much the time of the electrical pulse wanders relative to when the photon actually arrived, usually quoted as the full width at half maximum.
- **dead time, or recovery time.** how long after a click the detector is blind. it sets the maximum count rate.
- **photon-number resolution.** whether two photons arriving together give a different signal from one. most detectors just click.

for anything built on pairs of photons, efficiency counts twice. a coincidence needs both detectors to fire, so the rate goes as η_A × η_B. two detectors at 25% give you 6% of the pairs. two at 90% give you 81%. that's a factor of thirteen from the detectors alone, and it compounds every time you add a photon to the experiment.

---

# 1. the photomultiplier tube (PMT)

## how it's built

a vacuum tube with a thin photosensitive coating on the inside of its window, the photocathode. behind it sits a chain of about ten metal electrodes called dynodes, each held a hundred or so volts above the last, with an anode at the end. the whole thing runs at one or two kilovolts.

the newer variant is the **microchannel plate PMT**, or MCP-PMT. it replaces the dynode chain with a glass plate full of channels a few microns wide. each channel works as one long continuous dynode.

## how it works

the photon hits the photocathode and knocks out one electron. this is the photoelectric effect, the thing Einstein got his Nobel prize for. the field pulls the electron into the first dynode hard enough to knock out several more. those hit the next dynode, and so on. ten stages at a factor of four each is a gain of about a million, and the anode sees a pulse you can measure with almost anything.

the photocathode material decides the wavelength range. the best ones reach 30 to 40% quantum efficiency in the blue and green and fall off in the red. there are near-infrared photocathodes that respond at 1550 nm, but at a few percent efficiency and with heavy cooling, so nobody uses them for fiber links.

the MCP version wins on timing because the electrons have such a short path. Photek measured [a single-photon transit time spread of 30 ps FWHM](https://indico.slac.stanford.edu/event/7076/contributions/4357) on one of their tubes. Belle II uses MCP-PMTs for its particle identification detector and reports [about 30 ps](https://arxiv.org/pdf/1011.0352) for single photoelectrons, even sitting in a 1.5 T magnetic field.

## the deal

the gain is huge and almost noiseless, and the active area can be enormous. Super-Kamiokande lines a tank of water with thousands of tubes half a meter across. no other detector here comes close to that collecting area per channel. a PMT works at room temperature, and its output pulse grows with the number of photoelectrons, which gives a rough photon count for bright pulses.

against that, the photocathode caps the efficiency, and in the infrared it barely works. you need high voltage. dynode tubes hate magnetic fields. a bright light with the voltage on can damage the photocathode. and ions created inside the tube drift back to the photocathode and make afterpulses.

## use it for

- big, dark, low-light experiments: neutrino detectors, scintillators, Cherenkov counters.
- fluorescence lifetime measurements and particle timing, with MCP-PMTs.
- anything in the blue or UV where you want a big area at room temperature.

## don't use it for

- telecom wavelengths.
- anything where you need more than about 40% efficiency.

---

# 2. the photodiode, and why it can't count

## how it's built

a PIN photodiode is a semiconductor junction with an undoped (intrinsic) layer in the middle. at 1550 nm it's made of InGaAs. a linear avalanche photodiode (APD) adds a high-field region that multiplies the carriers, but keeps the bias below breakdown so the multiplication stays proportional.

## how it works

the photon is absorbed in the intrinsic layer and makes an electron-hole pair, which the field sweeps out as current. quantum efficiency is excellent, well over 90% at 1550 nm. but there's no gain, so one photon gives one electron, and we saw above how that goes.

the linear APD gets a gain of ten to a hundred through impact ionization, where a fast carrier knocks loose more carriers. the multiplication is itself random, though, so it adds "excess noise" on top of the signal, and a gain of a hundred is still nowhere near enough to lift a single electron over the amplifier.

## the deal

these aren't single-photon detectors, and i'm including them for two reasons. by unit count they're the most important photodetector in the world: every optical transceiver has one. and there's a quantum trick that makes them matter anyway.

in homodyne detection you mix the weak quantum signal with a bright laser, the local oscillator, on a beam splitter and put a photodiode on each output. the bright laser supplies the gain. you no longer count photons. you measure the electric field of the signal, one quadrature at a time. that's how squeezed light experiments and continuous-variable QKD read their states, and they get to use the photodiode's 90%+ efficiency at room temperature.

## use it for

- everything classical.
- continuous-variable quantum optics: squeezing, CV-QKD, quantum state tomography of the field.

## don't use it for

- counting single photons. it can't.

---

# 3. the single-photon avalanche diode (SPAD)

## how it's built

the same kind of junction as an APD, but biased a few volts *above* breakdown, plus a circuit that stops the avalanche once it starts and then re-arms the diode.

the silicon kind comes in two shapes. **thick-junction** SPADs have a depletion layer 20 to 150 µm deep and break down at 200 to 500 V. **thin-junction** SPADs have a layer about a micron deep and run at much lower voltage. the telecom kind is **InGaAs/InP**: it absorbs in a layer of InGaAs, which has a small enough bandgap to see 1550 nm, and multiplies in a layer of InP. the two jobs live in separate layers because putting a high field across narrow-gap InGaAs would make it leak current by tunneling.

## how it works

above breakdown the diode is unstable. one carrier, from a photon or from anywhere else, sets off an avalanche that keeps itself going and would grow until the diode burned out. this is Geiger mode, and it turns one electron into a macroscopic current pulse. the pulse is the same size no matter how many photons started it, so a SPAD clicks and can't count.

the quenching circuit drops the bias below breakdown to stop the avalanche, then raises it again. while that happens the diode is blind, which is the dead time. some carriers from the avalanche get stuck in defects in the material and come loose a little later. if the diode is already re-armed when that happens, you get a fake click called an **afterpulse**. the usual fix is a longer dead time, so the traps empty while nobody is listening.

dark counts come from carriers generated by heat and by tunneling. SPADs are usually cooled with a Peltier element, from a little below 0 °C for silicon to around −50 °C for InGaAs.

**silicon.** thick junctions absorb deep and get high efficiency in the red, about 70% at 650 nm, but the avalanche takes a while to build across all that silicon, so the jitter is hundreds of picoseconds. thin junctions get [jitter down to about 30 ps but only about 17% at 800 nm](https://arxiv.org/pdf/2009.06728v1). that trade-off has driven twenty years of device work. Politecnico di Milano's red-enhanced process in that same paper gets 70% at 650 nm with 95 ps jitter, and a backside-illuminated thick SPAD from 2025 [passed 84% efficiency](https://arxiv.org/html/2507.18172v1). silicon SPADs also build well in CMOS, so they come in big arrays (more on that next).

**InGaAs/InP.** this is the detector most commercial QKD systems shipped with. it's noisy and slow next to silicon. according to [a 2024 review](https://arxiv.org/html/2408.06921v1), typical efficiency was around 10% until the early 2010s. it has improved a lot since: a 2023 free-running detector from USTC reached [40% efficiency with 2.3 kcps of dark counts](https://ar5iv.labs.arxiv.org/html/2310.17113). afterpulsing is the big problem, and in free-running mode it forces dead times of microseconds.

the other way to run InGaAs is **gated mode**: arm the diode only for a short window when a photon is expected, so traps and dark counts have less time to cause trouble. gate it fast enough and with clever enough electronics and the dead time nearly disappears. a 1 GHz sine-gated detector reached [500 million counts per second](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9961215/), at the price of low efficiency, 5% in that work.

## the deal

SPADs are small, cheap, rugged and work with a thermoelectric cooler instead of a cryostat. silicon ones are close to ideal in the visible. the InGaAs ones are the only room-temperature-ish option at 1550 nm that comes in a box.

you pay for it in noise, afterpulsing and dead time, especially at telecom. efficiency, dark counts and afterpulsing all rise with the bias, so every InGaAs SPAD is a compromise someone picked. and SPADs don't resolve photon number.

## use it for

- silicon: visible and near-IR quantum optics, ion and atom fluorescence, lidar, fluorescence lifetime imaging.
- InGaAs: commercial QKD boxes, photon-counting OTDR, any telecom experiment that has to run without a cryostat.

## don't use it for

- high-efficiency or picosecond-timing work at 1550 nm.
- high count rates with a free-running InGaAs detector.

---

# 4. the silicon photomultiplier (SiPM) and SPAD arrays

## how it's built

a SiPM is a grid of hundreds to thousands of tiny silicon SPADs, called microcells, each with its own quench resistor, all wired in parallel to one output. a typical chip is a few millimeters across and runs at tens of volts. SPAD cameras take the same idea and give each pixel its own timing electronics instead of summing them.

## how it works

each microcell clicks on its own. the output is the sum, so two photons landing on two different cells give a pulse twice as tall. that's a crude form of photon-number resolution, and it works as long as the photons don't land on the same cell.

## the deal

SiPMs took over a lot of PMT jobs. they don't care about magnetic fields, they don't need high voltage, they're compact and they're cheap. PET scanners and automotive lidar moved to them, and the depth sensors in phones are SPAD arrays.

the weak spots are noise and crosstalk. a SiPM has a lot of silicon, so the dark count rate is high, typically tens of thousands of counts per second per square millimeter. an avalanche also gives off a little light, which can set off the neighbouring cell. that looks exactly like a second photon, so it pollutes the photon counting. the gaps between cells limit efficiency too.

## use it for

- medical imaging, scintillation detectors, lidar, anything that used to need a PMT in a magnetic field.

## don't use it for

- low-noise quantum optics, where the dark counts and crosstalk will hurt.

---

# 5. the superconducting nanowire single-photon detector (SNSPD)

## how it's built

a strip of superconducting film, NbN, WSi or MoSi, about 5 nm thick and 100 nm wide, folded back and forth into a meander that covers the mode of a single-mode fiber, about 15 µm across. it sits in an optical cavity so the photon gets more than one pass at it, and the whole chip lives in a closed-cycle cryostat at about 1 to 3 K.

## how it works

you bias the wire with a current just below the critical current, the most it can carry while staying superconducting. a photon breaks a few hundred Cooper pairs at one spot, and superconductivity there weakens. the current crowds around the weak spot, goes over the critical current in the narrow strip that's left, and a short section of wire across the full width turns resistive. the current now prefers the 50 Ω readout line, so you see a voltage pulse. the wire cools, superconductivity comes back, and the current returns on a timescale set by the wire's kinetic inductance, usually tens of nanoseconds.

the details at the microscopic level are still argued about (vortices crossing the strip is [one current model](https://arxiv.org/pdf/2508.10816)), but the engineering works well. the reset has one gotcha: if you make it too fast, the current comes back before the wire has cooled, and it latches into the resistive state and stays there.

## the numbers

SNSPDs hold most of the records in this post. each of these comes from a different device:

- **efficiency**: NIST reported [98% system detection efficiency at 1550 nm](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=930426) in 2020.
- **jitter**: a JPL/MIT/NIST group got [4.3 ps at 1550 nm and 2.6 ps in the visible](https://resolver.caltech.edu/CaltechAUTHORS:20180924-132855200), with a device that gave up efficiency on purpose to get there.
- **dark counts**: the LAMPOST dark-matter search ran an SNSPD at [about 6 × 10⁻⁶ counts per second](https://arxiv.org/pdf/2110.01582), one false click every couple of days.
- **count rate**: JPL's PEACOQ detector, 32 straight nanowires across one fiber mode, reached [1.5 billion counts per second with 78% efficiency and under 50 ps jitter](https://arxiv.org/pdf/2210.11644).
- **wavelength**: WSi detectors reached [saturated internal efficiency out to 29 µm](https://pdf.arxiv.org/pdf/2308.15631).

a good commercial system gives you 85 to 95% efficiency, tens of picoseconds of jitter, a few to a few hundred dark counts per second (mostly stray light from the fiber) and tens of nanoseconds of recovery, all at once. no other detector at 1550 nm comes close.

## the deal

the cost is the cryostat. a closed-cycle cooler means a compressor that draws kilowatts, a helium circuit and regular maintenance, and the full system costs about what a nice car does. the fifteen-links network lost part of a run to [a fridge cycle]({% post_url 2026-09-10-fifteen-links-at-once %}). the active area is tiny, so free-space light has to be focused hard or coupled into fiber first. a meandered wire also absorbs one polarization better than the other: a WSi detector from NIST [ranged from 66% to 78%](https://arxiv.org/pdf/1406.1810) with polarization. and a single wire clicks without counting. arrays and newer readout schemes give some photon-number information, but not the clean kind a TES gives.

## use it for

- basically every serious quantum networking experiment at telecom wavelengths: entanglement distribution, long-distance QKD, Bell tests, memory links.
- deep-space optical communication, single-photon lidar at 1550 nm, mid-infrared photon counting.

## don't use it for

- anything that has to run in a field cabinet with no one to look after a cryostat.
- large-area free-space collection.
- tight budgets.

---

# 6. the transition-edge sensor (TES)

## how it's built

a small square of tungsten film, tens of microns on a side, held right at the edge of its superconducting transition, around 100 mK. it's voltage-biased, and a SQUID amplifier reads the current through it. at that temperature you need an adiabatic demagnetization refrigerator or a dilution refrigerator.

## how it works

a TES is a thermometer. sitting in the middle of its transition, a tiny change in temperature makes a big change in resistance. a photon is absorbed and heats the film slightly, the resistance jumps, the current through the film drops, and the SQUID sees it. then the film cools back down through a weak thermal link.

the key point is that the pulse height is proportional to the energy absorbed. two photons give twice the heat and twice the pulse. so a TES counts photons natively, with no tricks. a team in Brisbane with NIST detectors [resolved photon number up to n = 16 in real time](https://arxiv.org/pdf/2012.10158), and NIST has used a TES to [count as many as 1,000 photons in one pulse](https://www.nist.gov/node/392861).

the same energy measurement kills dark counts. a random heat fluctuation rarely looks like a photon-sized pulse, and a stray thermal-infrared photon has the wrong energy, so you can throw it out by pulse height. dark count rates of [a few millihertz](https://www.bipm.org/documents/20126/44286085/Session1-S1-12.pdf/72f5f9c6-22ab-2f7d-97f7-89fe40d545e8) are typical.

## the deal

the highest efficiency of anything here, [98% across a range of wavelengths](https://www.nist.gov/node/569521), true photon-number resolution and essentially no dark counts.

and it's slow. the film takes microseconds to cool, so count rates top out somewhere around 10⁵ to 10⁶ per second, and timing jitter is [commonly around 100 ns](https://arxiv.org/pdf/1209.5721), with the best devices at a few nanoseconds. it also needs a fridge a lot colder than an SNSPD's and SQUID readout, which keeps arrays small.

## use it for

- experiments that need to know *how many* photons arrived: heralding photon-number states, Gaussian boson sampling, making non-Gaussian states of light.
- experiments where every lost photon breaks the result. the 2015 Vienna loophole-free Bell test used TES detectors, because closing the detection loophole needs very high efficiency.
- calibration and metrology.

## don't use it for

- anything fast, or anything where timing matters at the nanosecond level.

---

# 7. the microwave kinetic inductance detector (MKID)

## how it's built

a superconducting LC resonator, a small inductor and capacitor patterned on a chip, with a resonance at a few GHz and a fridge at around 100 mK. each pixel is tuned to a slightly different frequency, so thousands of pixels can share one microwave feedline.

## how it works

a photon absorbed in the inductor breaks Cooper pairs. with fewer pairs carrying the current, the inductor's kinetic inductance goes up, the resonance frequency drops, and the phase of a microwave probe tone shifts. the size of the shift depends on how many pairs broke, which depends on the photon's energy. so every photon arrives with a rough measurement of its color.

## the deal

MKIDs scale. frequency multiplexing makes a big array easy to read out, which a TES can't match, and the per-photon energy gives you a spectrograph without a grating. the energy resolution is modest, though. the best resolving power reported for an optical MKID is [around E/ΔE ≈ 55](https://arxiv.org/pdf/2402.10108), much worse than a TES. the timing is on the microsecond scale and the efficiency is lower than the other superconducting detectors. on the long-wavelength side, MKIDs have recently shown [single-photon counting out to 25 µm with 46% efficiency and 5 mHz of dark counts](https://arxiv.org/html/2602.22970v1).

## use it for

- astronomy: cameras that record the time and color of every photon, for exoplanet imaging and faint-object spectroscopy.

## don't use it for

- quantum networking. the timing and efficiency aren't there.

---

# 8. the upconversion detector

## how it's built

a periodically poled lithium niobate (PPLN) waveguide, a strong pump laser, a stack of filters and a silicon SPAD. it's a nonlinear optics bench in front of a detector.

## how it works

this is the cheat. if silicon is great and can't see 1550 nm, move the photon to a wavelength silicon can see. in the PPLN, sum-frequency generation combines each 1550 nm signal photon with a pump photon into one photon at a shorter wavelength, and the silicon SPAD counts that. with enough pump power the conversion inside the crystal gets close to 100%.

the noise comes from the pump. a strong pump makes Raman-scattered photons at nearby wavelengths, and some of them convert too and look like signal. the fix is a pump at a longer wavelength than the signal. NIST did that in 2011 and got [86% internal conversion efficiency, 37% system efficiency, and about 10³ counts per second of noise](https://www.nist.gov/node/594861), consistent with anti-Stokes Raman scattering from the pump.

## the deal

no cryostat, and it inherits the low dark counts and good timing of a silicon SPAD. the same hardware is a quantum frequency converter, which is how labs connect visible-wavelength memories to telecom fiber (a recurring theme in the memory posts on this blog).

the acceptance is narrow, though. the conversion works for one polarization, one spatial mode and a band of wavelengths well under a nanometer, and the pump noise is always there. it's also a lot more complicated to run than a detector in a box.

## use it for

- telecom single-photon detection when you can't have a cryostat and need better than an InGaAs SPAD.
- connecting quantum systems that live at different wavelengths.

## don't use it for

- broadband light, or light in an unknown polarization.

---

## the map

here they all are on one chart. pick a wavelength band and a second number to plot against efficiency. the axes are arranged so that better is always up and to the right.

<div class="qw" id="qw-map" data-qw><div class="qw-hd"><span class="qw-t">all eight on one chart</span><span class="qw-s">representative numbers for a good commercial or lab system in each band. they are not records, and the records in the text come from different devices. tap a dot for details.</span><span class="qw-lg"><i style="background:#32c29e"></i>room temperature or Peltier<i style="background:#5fb4ea"></i>about 2 K<i style="background:#9aa6ef"></i>about 0.1 K</span></div><div class="qw-ctl"><div class="qw-g"><span class="qw-l">band</span><span class="qw-b" data-grp="band"><button type="button" data-v="vis">visible, ~600 nm</button><button type="button" data-v="nir">near-IR, ~850 nm</button><button type="button" data-v="tel" class="on" aria-pressed="true">telecom, 1550 nm</button></span></div><div class="qw-g"><span class="qw-l">plot efficiency against</span><span class="qw-b" data-grp="met"><button type="button" data-v="jit" class="on" aria-pressed="true">timing jitter</button><button type="button" data-v="dcr">dark counts</button><button type="button" data-v="rate">max count rate</button></span></div></div><svg class="qw-svg" id="qwm-plot" viewBox="0 0 640 290" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Detection efficiency against a second detector metric for each detector family"></svg><div class="qw-out" id="qwm-card"></div><p class="qw-n" id="qwm-note"></p><noscript><p class="qw-n">At 1550 nm the SNSPD sits alone in the top right: about 90% efficiency with about 20 ps of jitter. The TES matches its efficiency but has jitter in the tens of nanoseconds. InGaAs SPADs and upconversion detectors sit at 25 to 30% efficiency. In the visible the picture is much more crowded, because silicon SPADs and PMTs are competitive there.</p></noscript></div>

at 1550 nm with jitter on the x axis, the SNSPD has the top right corner to itself. the TES is just as high but way off to the left. everything that runs without a cryostat sits at the bottom. switch to the visible and the chart fills up: thick silicon SPADs reach 65%, thin ones and MCP-PMTs land near SNSPD timing, and the case for a cryostat gets a lot weaker. that's the silicon bandgap from the first widget, showing up as a business decision.

switch to dark counts and the superconducting detectors pull further ahead, the TES most of all. switch to count rate and the order flips around. gated InGaAs SPADs and SiPMs jump up the ranking, and the TES and MKID drop to the bottom.

## one stream, four detectors

the scorecard numbers are easier to understand when you watch them act on real photons. this widget sends a random stream of 1550 nm photons at a detector and keeps track of what happens to each one.

<div class="qw" id="qw-str" data-qw><div class="qw-hd"><span class="qw-t">what a detector does to a stream of photons</span><span class="qw-s">photons arrive at random (Poisson) at the rate you pick. each one is absorbed with probability &eta;; an absorbed photon clicks unless the detector is still dead from the last click. dark counts arrive at their own rate. afterpulses follow a click with a fixed probability, after the dead time. parameters are illustrative values for each type at 1550 nm, not one product. the strip shows about 40 photons; the numbers below come from 20,000.</span><span class="qw-lg"><i style="background:#32c29e"></i>photon detected<i style="background:#f2a03d"></i>arrived while dead<i style="background:#555"></i>not absorbed<i style="background:#ef6b5b"></i>dark count<i style="background:#9aa6ef"></i>afterpulse</span></div><div class="qw-ctl"><div class="qw-g"><span class="qw-l">detector</span><span class="qw-b" data-grp="det"><button type="button" data-v="spad" class="on" aria-pressed="true">InGaAs SPAD, free-running</button><button type="button" data-v="uc">upconversion + Si SPAD</button><button type="button" data-v="sn">SNSPD</button><button type="button" data-v="tes">TES</button></span></div></div><div class="qw-sl"><label class="qw-sr"><span class="qw-l">photons arriving <b id="qws-rv"></b></span><input type="range" id="qws-r" min="2" max="9" step="0.05" value="4"></label></div><div class="qw-st" id="qws-par"></div><svg class="qw-svg" id="qws-plot" viewBox="0 0 640 132" preserveAspectRatio="xMidYMid meet" role="img" aria-label="A strip of photon arrivals and the detector clicks they produce"></svg><div class="qw-out"><div class="qw-oi"><span class="qw-ok qw-bs">real clicks</span><span class="qw-ov" id="qws-a">-</span><span class="qw-os" id="qws-as"></span></div><div class="qw-oi"><span class="qw-ok qw-fs">lost to dead time</span><span class="qw-ov" id="qws-d">-</span></div><div class="qw-oi"><span class="qw-ok" style="color:#ef6b5b">false clicks</span><span class="qw-ov" id="qws-f">-</span><span class="qw-os" id="qws-fs"></span></div><div class="qw-oi"><span class="qw-ok">pairs kept, &eta;&sup2;</span><span class="qw-ov" id="qws-p">-</span></div><div class="qw-oi qw-grow"><span class="qw-ok">verdict</span><span class="qw-ov qw-txt" id="qws-v">-</span></div></div><p class="qw-n" id="qws-note"></p><noscript><p class="qw-n">At 10,000 photons per second, a free-running InGaAs SPAD (25% efficiency, 1,000 dark counts per second, 10 µs dead time, 3% afterpulsing) gives about 2,400 real clicks and about 1,000 false ones, so roughly three clicks in ten are noise. An SNSPD at the same rate gives about 9,000 real clicks and about 10 false ones. At 10 million photons per second the SPAD is saturated by its dead time while the SNSPD still counts most of them.</p></noscript></div>

start with the InGaAs SPAD at 10,000 photons a second and watch the red marks. a quarter of the photons get detected, and the dark counts make up a big share of the clicks. now push the rate up past 100,000 a second. the amber marks take over, because a 10 µs dead time means the detector can't click more than 100,000 times a second no matter what you send it.

switch to the SNSPD and the same stream comes out nearly clean, all the way up to about ten million a second, where its recovery time finally starts to show. the TES is even cleaner at low rates, then falls over around a few hundred thousand per second, because its film needs microseconds to cool. the upconversion detector is the interesting middle case: fast enough not to saturate, but its pump noise makes as many false clicks as an InGaAs SPAD.

the widget leaves out jitter, which matters as much as anything here once you have a clock. a detector with 350 ps of jitter can't tell apart time bins much narrower than that, which caps how fast a time-bin QKD system can run. a coincidence window has to be at least as wide as the combined jitter of both detectors, and accidentals grow with the window. that was the whole story in the aerial post.

## the cheat sheet

<div class="table-responsive">
<table class="table table-bordered table-condensed" style="text-align:left">
<thead>
<tr><th>detector</th><th>gain from</th><th>best band</th><th>efficiency</th><th>jitter</th><th>dark counts</th><th>recovery</th><th>counts photons?</th><th>runs at</th></tr>
</thead>
<tbody>
<tr><td>PMT / MCP-PMT</td><td>secondary emission in vacuum</td><td>UV to visible</td><td>up to ~40%, falls in the red</td><td>~30 ps (MCP) to ~ns</td><td>low to moderate, by area</td><td>ns</td><td>roughly</td><td>room temp, kV</td></tr>
<tr><td>photodiode / linear APD</td><td>none / ×10 to 100</td><td>anything above the bandgap</td><td>&gt;90%</td><td>n/a</td><td>n/a</td><td>n/a</td><td>no (measures fields with homodyne)</td><td>room temp</td></tr>
<tr><td>Si SPAD</td><td>Geiger avalanche</td><td>400 to 1000 nm</td><td>~70% red (thick), lower in the near-IR</td><td>~30 ps (thin) to ~400 ps (thick)</td><td>a few to hundreds cps</td><td>tens of ns</td><td>no</td><td>Peltier</td></tr>
<tr><td>InGaAs/InP SPAD</td><td>Geiger avalanche</td><td>900 to 1700 nm</td><td>10 to 40%</td><td>~50 to 150 ps</td><td>hundreds to thousands cps</td><td>ns (gated) to µs (free-running)</td><td>no</td><td>Peltier, ~−50 °C</td></tr>
<tr><td>SiPM / SPAD array</td><td>many Geiger cells</td><td>visible</td><td>~20 to 50%</td><td>~100 to 200 ps</td><td>high, ~10⁴ cps/mm²</td><td>tens of ns per cell</td><td>roughly, with crosstalk</td><td>room temp</td></tr>
<tr><td>SNSPD</td><td>superconducting switch</td><td>UV to mid-IR</td><td>85 to 98%</td><td>a few to tens of ps</td><td>10⁻⁵ to hundreds cps</td><td>tens of ns</td><td>not natively</td><td>1 to 3 K</td></tr>
<tr><td>TES</td><td>calorimetry + SQUID</td><td>visible to near-IR</td><td>up to 98%</td><td>ns to ~100 ns</td><td>~mHz</td><td>µs</td><td>yes, cleanly</td><td>~0.1 K</td></tr>
<tr><td>MKID</td><td>resonator shift</td><td>UV to mid-IR</td><td>tens of %</td><td>~µs</td><td>low</td><td>~µs</td><td>yes, with color</td><td>~0.1 K</td></tr>
<tr><td>upconversion</td><td>nonlinear optics + Si SPAD</td><td>telecom (narrow)</td><td>~30 to 37%</td><td>that of the Si SPAD</td><td>~10³ cps (pump noise)</td><td>that of the Si SPAD</td><td>no</td><td>room temp</td></tr>
</tbody>
</table>
</div>

## how i'd choose

if i had to compress this into rules:

- **visible light, money matters, no fridge:** a silicon SPAD. thick if you want efficiency, thin if you want timing.
- **visible light over a big area:** a PMT, or a SiPM if there's a magnet nearby.
- **1550 nm in a lab that cares about rate:** an SNSPD. for anything built on coincidences, the η² argument settles it before you look at any other number.
- **1550 nm with no cryostat:** a gated InGaAs SPAD if you have a clock to gate on, free-running if you don't, upconversion if you need the efficiency and can keep the optics running.
- **you need to know how many photons:** a TES, and accept the speed.
- **every photon's color across a big array:** an MKID.
- **you want the electric field, not photons:** homodyne with good photodiodes.

## where this goes

a few things i'm watching, because they would change the map.

the first is photon-number resolution from nanowires. if SNSPD arrays and new readouts can count photons cleanly at SNSPD speeds, the TES loses its main job. the second is cryogenics. most of what holds SNSPDs back outside labs is the fridge, not the detector, so smaller and cheaper coolers would move these detectors into network huts. the third is the InGaAs SPAD, which has quietly gone from about 10% to 40% in a decade. it will probably always trail the SNSPD, but every few points of efficiency make it more plausible that a metro QKD link can skip the cryostat.

for this blog, the practical point is that every network post should say what the detectors were. an experiment with 90% detectors and one with 25% detectors aren't measuring the same network, even on the same fiber.

## summary

- every photon detector converts the photon into an excitation and then amplifies it. the excitation sets the wavelength range; the gain sets noise, speed and timing.
- silicon stops seeing at about 1.1 µm, which makes the visible easy and telecom hard. superconductors have meV gaps, see almost everything, and have to be cold for the same reason.
- PMTs: huge area, room temperature, good timing with microchannel plates, efficiency capped around 40% and weak in the red.
- photodiodes can't count single photons, but homodyne detection borrows gain from a laser and measures the field instead.
- SPADs: Geiger-mode avalanche. silicon is excellent in the visible. InGaAs works at 1550 nm with more noise, afterpulsing and dead time, and has improved from ~10% to ~40% efficiency.
- SiPMs and SPAD arrays replaced PMTs in imaging and lidar, with high dark counts and crosstalk.
- SNSPDs lead at telecom on efficiency (98%), jitter (4.3 ps), dark counts (~10⁻⁵ cps) and rate (1.5 Gcps), each in a different device, at the cost of a 2 K cryostat.
- TES: 98% efficiency and true photon-number resolution, but microseconds to recover, ~100 ns jitter and a 100 mK fridge.
- MKIDs: big frequency-multiplexed arrays that measure each photon's energy, for astronomy.
- upconversion moves telecom photons to where silicon works, at ~30 to 37% efficiency with pump noise.
- for coincidences, efficiency counts as η². two 25% detectors keep 6% of pairs and two 90% detectors keep 81%.

a detector sounds like the dull part of an experiment, but most of the numbers that end up in a paper's abstract were set at the moment someone chose one. if i read a quantum networking result and can't find the detector specs, that's the first thing i go looking for.

{% raw %}<style>
.qw{text-align:left;background:#191919;border:1px solid #333;border-radius:6px;padding:18px 18px 14px;margin:28px 0;font-family:"Open Sans","Helvetica Neue",Helvetica,Arial,sans-serif;font-size:13px;line-height:1.5;color:#e6e6e6;touch-action:manipulation;-webkit-tap-highlight-color:transparent}
.qw *{box-sizing:border-box}
.qw-hd{margin-bottom:14px}
.qw-t{display:block;font-size:14px;font-weight:600;color:#fff;letter-spacing:.01em}
.qw-s{display:block;font-size:12px;color:#8f8f8f;margin-top:3px}
.qw-lg{display:flex;flex-wrap:wrap;gap:6px 16px;margin-top:8px;font-size:11.5px;color:#b4b4b4;align-items:center}
.qw-lg i{display:inline-block;width:18px;height:3px;border-radius:2px;margin-right:6px;vertical-align:middle}
.qw-ctl{display:flex;flex-wrap:wrap;gap:14px 18px;margin-bottom:12px}
.qw-g{display:flex;flex-direction:column;gap:5px}
.qw-l{font-size:11px;text-transform:uppercase;letter-spacing:.08em;color:#8f8f8f}
.qw-l b{text-transform:none;color:#32c29e;font-weight:600;font-variant-numeric:tabular-nums}
.qw-b{display:inline-flex;flex-wrap:wrap;gap:4px}
.qw-b button{font:inherit;font-size:12px;line-height:1;padding:7px 11px;background:#242424;color:#c8c8c8;border:1px solid #3a3a3a;border-radius:4px;cursor:pointer;transition:background .12s,color .12s,border-color .12s}
.qw-b button:hover{background:#2e2e2e;color:#fff}
.qw-b button.on{background:#32c29e;border-color:#32c29e;color:#10231f;font-weight:600}
.qw-b button:focus-visible{outline:2px solid #32c29e;outline-offset:2px}
.qw-sl{display:flex;flex-wrap:wrap;gap:16px;margin-bottom:12px}
.qw-sr{flex:1 1 200px;display:flex;flex-direction:column;gap:6px;cursor:pointer}
.qw-sr input[type=range]{-webkit-appearance:none;appearance:none;width:100%;height:4px;background:#3a3a3a;border-radius:2px;outline:none;margin:4px 0}
.qw-sr input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;appearance:none;width:15px;height:15px;border-radius:50%;background:#32c29e;cursor:grab;border:0}
.qw-sr input[type=range]::-moz-range-thumb{width:15px;height:15px;border-radius:50%;background:#32c29e;cursor:grab;border:0}
.qw-sr input[type=range]:focus-visible{outline:2px solid #32c29e;outline-offset:4px}
.qw-svg{display:block;width:100%;height:auto;overflow:visible}
.qw-svg [data-k]{cursor:pointer}
.qw-st{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:12.5px;color:#cfcfcf;background:#141414;border:1px solid #2a2a2a;border-radius:4px;padding:8px 12px;margin:4px 0 10px;text-align:center;letter-spacing:.02em;overflow-x:auto;white-space:nowrap}
.qw-out{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.qw-oi{flex:0 1 auto;min-width:120px;background:#212121;border:1px solid #303030;border-radius:4px;padding:7px 10px}
.qw-grow{flex:1 1 200px}
.qw-ok{display:block;font-size:10px;text-transform:uppercase;letter-spacing:.08em;color:#8f8f8f}
.qw-ok.qw-bs{color:#32c29e}
.qw-ok.qw-fs{color:#f2a03d}
.qw-ok.qw-ps{color:#9aa6ef}
.qw-ov{display:block;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:14px;color:#fff;margin-top:2px;font-variant-numeric:tabular-nums}
.qw-ov.qw-txt{font-family:inherit;font-size:13px;font-weight:600}
.qw-os{display:block;font-size:10.5px;color:#8f8f8f;margin-top:2px;line-height:1.35}
.qw-n{font-size:12px;color:#9a9a9a;margin:11px 0 0;line-height:1.55}
.qw-n b{color:#cfcfcf;font-weight:600}
.qw-card{flex:1 1 100%;background:#212121;border:1px solid #303030;border-radius:4px;padding:9px 12px;font-size:12.5px;line-height:1.5}
.qw-card h5{margin:0 0 4px;font-size:13px;color:#fff;font-weight:600}
.qw-card .qw-kv{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:12px;color:#cfcfcf;margin-bottom:5px}
.qw-card .g{color:#32c29e}
.qw-card .r{color:#ef6b5b}
@media(max-width:600px){.qw{padding:14px 12px 12px}.qw-ctl{gap:12px}.qw-st{font-size:11px}}
</style>

<script>
(function(){
  var GREEN='#32c29e', AMBER='#f2a03d', PURPLE='#9aa6ef', BLUE='#5fb4ea', RED='#ef6b5b',
      AXIS='#3a3a3a', TICK='#7d7d7d', LIGHT='#cfcfcf', GRID='#2a2a2a', OFF='#2c2c2c';
  function $(id){ return document.getElementById(id); }

  // Hammer.js is bound to #post for swipe-to-next-post. Keep drags on sliders
  // and buttons inside a widget from reaching it. Bubble-phase stopPropagation
  // only; never preventDefault, or the range inputs stop working.
  function shield(node){
    ['pointerdown','touchstart','mousedown','touchmove'].forEach(function(ev){
      node.addEventListener(ev, function(e){ e.stopPropagation(); }, {passive:true});
    });
  }
  Array.prototype.forEach.call(document.querySelectorAll('[data-qw]'), shield);

  function mark(root,grp,val){
    var bs=root.querySelectorAll('[data-grp="'+grp+'"] button'), i;
    for(i=0;i<bs.length;i++){
      var on=bs[i].getAttribute('data-v')===val;
      bs[i].classList.toggle('on',on); bs[i].setAttribute('aria-pressed',on?'true':'false');
    }
  }
  function onBtn(root,grp,fn){
    var bs=root.querySelectorAll('[data-grp="'+grp+'"] button'), i;
    for(i=0;i<bs.length;i++){
      (function(b){ b.addEventListener('click',function(){ fn(b.getAttribute('data-v')); }); })(bs[i]);
    }
  }
  function sig(x,n){
    if(x===0) return '0';
    var d=Math.max(0, n-1-Math.floor(Math.log10(Math.abs(x))));
    return (+x.toFixed(Math.min(d,6))).toString();
  }
  function fmtRate(x){
    if(x<1) return sig(x,1);
    if(x<1e3) return sig(x,3);
    if(x<1e6) return sig(x/1e3,3)+'k';
    if(x<1e9) return sig(x/1e6,3)+'M';
    return sig(x/1e9,3)+'G';
  }
  function fmtTime(s){
    if(s<1e-9) return sig(s*1e12,2)+' ps';
    if(s<1e-6) return sig(s*1e9,2)+' ns';
    if(s<1e-3) return sig(s*1e6,2)+' µs';
    if(s<1) return sig(s*1e3,2)+' ms';
    return sig(s,2)+' s';
  }
  function fmtLam(nm){
    if(nm<1000) return Math.round(nm)+' nm';
    return sig(nm/1000,3)+' µm';
  }
  function t(x,y,s,o){
    o=o||{};
    return '<text x="'+x+'" y="'+y+'" font-size="'+(o.fs||10.5)+'" fill="'+(o.c||TICK)+'" text-anchor="'+(o.a||'start')+'"'+(o.w?' font-weight="600"':'')+'>'+s+'</text>';
  }

  /* =======================================================================
     WIDGET 1 - is this photon big enough?
     E[eV] = 1239.84 / lambda[nm]. Thresholds: bandgaps for semiconductors,
     2*Delta for thin-film NbN (Tc ~ 10 K, 2*Delta ~ 3.5 k Tc ~ 3 meV).
     ==================================================================== */
  (function(){
    var R=$('qw-gap'); if(!R) return;
    var sv=$('qwg-plot'), sl=$('qwg-l');
    var MAT=[
      {n:'PMT photocathode (best red types)', s:'PMT photocathode', e:1.38},
      {n:'silicon', s:'silicon', e:1.12},
      {n:'InGaAs (on InP)', s:'InGaAs', e:0.75},
      {n:'germanium', s:'germanium', e:0.66},
      {n:'InSb', s:'InSb', e:0.17},
      {n:'NbN film, Cooper pair gap', s:'superconductors', e:0.003}
    ];
    var X0=30, X1=620, LE0=-3, LE1=1;
    function xE(E){ return X0+(Math.log10(E)-LE0)/(LE1-LE0)*(X1-X0); }
    function lam(){ return 200*Math.pow(150, sl.value/1000); }
    function setLam(nm){ sl.value=Math.round(1000*Math.log(nm/200)/Math.log(150)); }

    function draw(){
      var L=lam(), E=1239.84/L, s='', i, y, x;
      // decade grid + labels
      for(i=LE0;i<=LE1;i++){
        x=xE(Math.pow(10,i));
        s+='<line x1="'+x+'" y1="30" x2="'+x+'" y2="226" stroke="'+GRID+'"/>';
        s+=t(x,244,(i<0?(i===-3?'1 meV':i===-2?'10 meV':'0.1 eV'):(i===0?'1 eV':'10 eV')),{a:'middle'});
        s+=t(x,20,fmtLam(1239.84/Math.pow(10,i)),{a:'middle'});
      }
      s+=t(X0,258,'photon energy →',{fs:10,c:'#6a6a6a'});
      s+=t(X1,258,'← wavelength on top',{fs:10,c:'#6a6a6a',a:'end'});
      var who=[];
      for(i=0;i<MAT.length;i++){
        var m=MAT[i], on=E>=m.e; y=36+i*31; x=xE(m.e);
        if(on) who.push(m.s);
        s+='<rect x="'+x+'" y="'+y+'" width="'+(X1-x)+'" height="20" rx="3" fill="'+(on?GREEN:OFF)+'" opacity="'+(on?0.85:1)+'"/>';
        var lab=m.n+' · '+(m.e<0.01?(m.e*1000)+' meV':m.e+' eV');
        if(x-8>250) s+=t(x-8,y+14,lab,{a:'end',c:on?LIGHT:'#8a8a8a'});
        else s+=t(x+8,y+14,lab,{c:on?'#10231f':'#9a9a9a',w:on});
      }
      x=xE(E);
      s+='<line x1="'+x+'" y1="28" x2="'+x+'" y2="228" stroke="#fff" stroke-width="2"/>';
      s+='<circle cx="'+x+'" cy="28" r="4" fill="#fff"/>';
      sv.innerHTML=s;

      $('qwg-lv').textContent=fmtLam(L);
      $('qwg-e').textContent=sig(E,3)+' eV';
      $('qwg-j').textContent=(E*1.602e-19).toExponential(2).replace('e-','×10^-')+' J';
      $('qwg-c').textContent=Math.floor(E/0.003).toLocaleString();
      $('qwg-w').textContent=who.join(', ');
      var note='';
      if(E>=1.38) note='Visible and short near-IR: <b>everything here works</b>, so you pick on cost, area and timing. Silicon is the usual answer.';
      else if(E>=1.12) note='Past the photocathodes but still above silicon. This is the awkward 850 to 1100 nm band where <b>silicon still works but its efficiency is falling</b>, because the absorption length grows to tens of microns.';
      else if(E>=0.66) note='Telecom. <b>Silicon is blind</b>, so it is InGaAs, germanium, superconductors, or upconversion to move the photon back where silicon can see it. A thin NbN film still gets a few hundred Cooper pairs per photon.';
      else if(E>=0.17) note='Mid-infrared. Narrow-gap semiconductors like InSb have to be cooled hard to stop thermal carriers, and <b>only superconductors still count single photons well</b>.';
      else note='Long-wave infrared. <b>Only superconductors are left</b>, and even they get only dozens of broken pairs per photon. SNSPDs and MKIDs have counted single photons out to 25 to 29 µm.';
      $('qwg-note').innerHTML=note;
      var key=null, pres=[600,850,1310,1550,10000];
      for(i=0;i<pres.length;i++) if(Math.abs(L/pres[i]-1)<0.01) key=String(pres[i]);
      mark(R,'lam',key);
    }
    onBtn(R,'lam',function(v){ setLam(+v); draw(); });
    sl.addEventListener('input',draw);
    setLam(1550); draw();
  })();

  /* =======================================================================
     WIDGET 2 - all eight on one chart
     Representative values, not records. T: 'rt' room/Peltier, 'k' ~2 K,
     'mk' ~0.1 K. jit in s (FWHM), dcr in cps, rate = max count rate in cps.
     ==================================================================== */
  (function(){
    var R=$('qw-map'); if(!R) return;
    var sv=$('qwm-plot');
    var TC={rt:GREEN,k:BLUE,mk:PURPLE}, TN={rt:'room temperature / Peltier',k:'about 2 K',mk:'about 0.1 K'};
    var INFO={
      pmt:{n:'photomultiplier tube (dynode)',g:'huge area, room temperature, nearly noiseless gain',b:'photocathode caps efficiency; high voltage; hates magnetic fields'},
      mcp:{n:'MCP-PMT',g:'~30 ps timing with a big area at room temperature',b:'efficiency set by the photocathode; limited count rate per area'},
      sith:{n:'thick-junction Si SPAD',g:'high red efficiency, low dark counts, cheap',b:'hundreds of ps of jitter'},
      sitn:{n:'thin-junction Si SPAD',g:'tens of ps of jitter, builds into arrays',b:'efficiency falls fast past 700 nm'},
      sipm:{n:'SiPM',g:'room temperature, compact, rough photon counting',b:'high dark counts and crosstalk'},
      sn:{n:'SNSPD',g:'high efficiency, ps jitter, low dark counts, fast, all at once',b:'needs a ~2 K cryostat; small area; polarization dependence'},
      tes:{n:'transition-edge sensor',g:'highest efficiency and clean photon-number resolution',b:'µs recovery, ns-to-100 ns jitter, ~100 mK fridge'},
      mkid:{n:'MKID',g:'big multiplexed arrays; measures each photon’s energy',b:'µs timing, modest efficiency and energy resolution'},
      ingfr:{n:'InGaAs/InP SPAD, free-running',g:'telecom without a cryostat, asynchronous',b:'afterpulsing forces µs dead times; noisy'},
      inggh:{n:'InGaAs/InP SPAD, GHz-gated',g:'hundreds of Mcps with short gates',b:'needs a clock to gate on; efficiency trades with noise'},
      uc:{n:'upconversion + Si SPAD',g:'no cryostat, silicon’s timing and dark counts',b:'pump noise; narrow spectral and polarization acceptance'}
    };
    var D={
      vis:[
        {k:'pmt',l:'PMT',e:0.35,jit:3e-10,dcr:100,rate:1e7,T:'rt'},
        {k:'mcp',l:'MCP-PMT',e:0.15,jit:3e-11,dcr:50,rate:2e6,T:'rt'},
        {k:'sith',l:'Si thick',e:0.65,jit:3.5e-10,dcr:25,rate:3e7,T:'rt'},
        {k:'sitn',l:'Si thin',e:0.45,jit:3.5e-11,dcr:50,rate:1e7,T:'rt'},
        {k:'sipm',l:'SiPM',e:0.3,jit:1.5e-10,dcr:1e5,rate:1e8,T:'rt'},
        {k:'sn',l:'SNSPD',e:0.85,jit:1.5e-11,dcr:1,rate:5e7,T:'k'},
        {k:'tes',l:'TES',e:0.92,jit:5e-8,dcr:0.005,rate:3e5,T:'mk'},
        {k:'mkid',l:'MKID',e:0.3,jit:1e-6,dcr:0.01,rate:5e3,T:'mk'}
      ],
      nir:[
        {k:'pmt',l:'PMT (GaAs)',e:0.12,jit:3e-10,dcr:1e3,rate:1e7,T:'rt'},
        {k:'mcp',l:'MCP-PMT',e:0.02,jit:3e-11,dcr:50,rate:2e6,T:'rt'},
        {k:'sith',l:'Si thick',e:0.5,jit:3.5e-10,dcr:25,rate:3e7,T:'rt'},
        {k:'sitn',l:'Si thin',e:0.12,jit:3.5e-11,dcr:50,rate:1e7,T:'rt'},
        {k:'sipm',l:'SiPM',e:0.1,jit:1.5e-10,dcr:1e5,rate:1e8,T:'rt'},
        {k:'sn',l:'SNSPD',e:0.9,jit:1.5e-11,dcr:1,rate:5e7,T:'k'},
        {k:'tes',l:'TES',e:0.95,jit:5e-8,dcr:0.005,rate:3e5,T:'mk'},
        {k:'mkid',l:'MKID',e:0.25,jit:1e-6,dcr:0.01,rate:5e3,T:'mk'}
      ],
      tel:[
        {k:'ingfr',l:'InGaAs free-run',e:0.25,jit:1.5e-10,dcr:1e3,rate:2e5,T:'rt'},
        {k:'inggh',l:'InGaAs GHz-gated',e:0.2,jit:6e-11,dcr:1e3,rate:5e8,T:'rt'},
        {k:'uc',l:'upconversion',e:0.3,jit:3.5e-10,dcr:1e3,rate:3e7,T:'rt'},
        {k:'sn',l:'SNSPD',e:0.9,jit:2e-11,dcr:10,rate:5e7,T:'k'},
        {k:'tes',l:'TES',e:0.95,jit:5e-8,dcr:0.005,rate:3e5,T:'mk'}
      ]
    };
    var M={
      jit:{lo:1e-12,hi:1e-5,rev:true,lab:'timing jitter, FWHM',f:fmtTime},
      dcr:{lo:1e-3,hi:1e6,rev:true,lab:'dark counts per second',f:function(v){return fmtRate(v)+' cps';}},
      rate:{lo:1e3,hi:1e10,rev:false,lab:'maximum count rate',f:function(v){return fmtRate(v)+' cps';}}
    };
    var band='tel', met='jit', sel='sn';
    var PL=48, PR=620, PT=14, PB=246;
    function xv(v,m){ var u=(Math.log10(v)-Math.log10(m.lo))/(Math.log10(m.hi)-Math.log10(m.lo)); if(m.rev) u=1-u; return PL+u*(PR-PL); }
    function ye(e){ return PB-e*(PB-PT); }

    function draw(){
      var m=M[met], pts=D[band], s='', i, d;
      for(i=0;i<=4;i++){
        var yy=ye(i/4);
        s+='<line x1="'+PL+'" y1="'+yy+'" x2="'+PR+'" y2="'+yy+'" stroke="'+GRID+'"/>';
        s+=t(PL-6,yy+3.5,(i*25)+'%',{a:'end'});
      }
      var l0=Math.round(Math.log10(m.lo)), l1=Math.round(Math.log10(m.hi));
      for(i=l0;i<=l1;i++){
        var xx=xv(Math.pow(10,i),m);
        s+='<line x1="'+xx+'" y1="'+PT+'" x2="'+xx+'" y2="'+PB+'" stroke="'+GRID+'"/>';
        s+=t(xx,PB+15,m.f(Math.pow(10,i)),{a:'middle',fs:9.5});
      }
      s+='<line x1="'+PL+'" y1="'+PB+'" x2="'+PR+'" y2="'+PB+'" stroke="'+AXIS+'"/>';
      s+=t((PL+PR)/2,PB+34,m.lab+'  (better →)',{a:'middle',c:'#9a9a9a'});
      s+='<text x="14" y="'+((PT+PB)/2)+'" font-size="10.5" fill="#9a9a9a" text-anchor="middle" transform="rotate(-90 14 '+((PT+PB)/2)+')">detection efficiency</text>';
      // dots, selected last
      var order=pts.slice().sort(function(a,b){ return (a.k===sel)-(b.k===sel); });
      var boxes=[];
      for(i=0;i<order.length;i++){
        d=order[i]; var cx=xv(d[met],m), cy=ye(d.e), on=d.k===sel;
        s+='<circle data-k="'+d.k+'" cx="'+cx+'" cy="'+cy+'" r="'+(on?9:7)+'" fill="'+TC[d.T]+'" stroke="'+(on?'#fff':'#191919')+'" stroke-width="2"/>';
        boxes.push({cx:cx,cy:cy,d:d,on:on});
      }
      // labels with simple collision avoidance
      var placed=[];
      function hit(b){ for(var j=0;j<placed.length;j++){ var p=placed[j]; if(b.x<p.x+p.w && b.x+b.w>p.x && b.y<p.y+p.h && b.y+b.h>p.y) return true; } return false; }
      boxes.sort(function(a,b){ return b.on-a.on; });
      for(i=0;i<boxes.length;i++){
        var B=boxes[i], w=B.d.l.length*5.6+4, h=12, cand=[
          {x:B.cx+11,y:B.cy-6,a:'start'},{x:B.cx-11-w,y:B.cy-6,a:'end'},
          {x:B.cx-w/2,y:B.cy-22,a:'middle'},{x:B.cx-w/2,y:B.cy+10,a:'middle'}
        ], c=null, j;
        for(j=0;j<cand.length;j++){
          var bb={x:cand[j].x,y:cand[j].y,w:w,h:h};
          if(bb.x<PL-40||bb.x+bb.w>PR+18) continue;
          if(!hit(bb)){ c=cand[j]; break; }
        }
        if(!c) c=cand[0];
        placed.push({x:c.x,y:c.y,w:w,h:h});
        var tx=c.a==='start'?c.x:(c.a==='end'?c.x+w:c.x+w/2);
        s+='<text data-k="'+B.d.k+'" x="'+tx+'" y="'+(c.y+9.5)+'" font-size="10.5" fill="'+(B.on?'#fff':LIGHT)+'" text-anchor="'+c.a+'"'+(B.on?' font-weight="600"':'')+'>'+B.d.l+'</text>';
      }
      sv.innerHTML=s;

      d=null; for(i=0;i<pts.length;i++) if(pts[i].k===sel) d=pts[i];
      var card=$('qwm-card');
      if(d){
        var I=INFO[d.k];
        card.innerHTML='<div class="qw-card"><h5>'+I.n+'</h5><div class="qw-kv">η '+Math.round(d.e*100)+'% · jitter '+fmtTime(d.jit)+' · dark '+fmtRate(d.dcr)+' cps · max '+fmtRate(d.rate)+' cps · '+TN[d.T]+'</div><div><span class="g">+</span> '+I.g+'</div><div><span class="r">&minus;</span> '+I.b+'</div></div>';
      }
      var note={
        tel:'At 1550 nm only four families are in the running. Everything without a cryostat sits at <b>30% efficiency or below</b>, which becomes 9% or below for a pair of photons.',
        nir:'At 850 nm silicon is still useful but fading, and photocathodes are nearly gone. <b>Superconductors pull ahead on efficiency</b>.',
        vis:'In the visible the field is crowded. <b>Silicon SPADs and PMTs are competitive</b>, and a cryostat is much harder to justify.'
      }[band];
      $('qwm-note').innerHTML=note;
      mark(R,'band',band); mark(R,'met',met);
    }
    sv.addEventListener('click',function(e){
      var n=e.target; while(n && n!==sv && !(n.getAttribute && n.getAttribute('data-k'))) n=n.parentNode;
      if(n && n!==sv){ sel=n.getAttribute('data-k'); draw(); }
    });
    onBtn(R,'band',function(v){
      band=v; var ok=false, i;
      for(i=0;i<D[band].length;i++) if(D[band][i].k===sel) ok=true;
      if(!ok) sel='sn';
      draw();
    });
    onBtn(R,'met',function(v){ met=v; draw(); });
    draw();
  })();

  /* =======================================================================
     WIDGET 3 - what a detector does to a stream of photons
     Monte Carlo. Photons: Poisson at rate R, absorbed with prob eta.
     Darks: Poisson at rate D. Non-paralyzable dead time tau after every
     click. Afterpulse: with prob p after a click, at t + tau + Exp(apm);
     it clicks if the detector is live. Illustrative 1550 nm parameters.
     ==================================================================== */
  (function(){
    var R=$('qw-str'); if(!R) return;
    var sv=$('qws-plot'), sl=$('qws-r');
    var DET={
      spad:{n:'InGaAs SPAD',eta:0.25,D:1000,tau:10e-6,p:0.03,apm:2e-6,jit:150e-12},
      uc:{n:'upconversion',eta:0.30,D:1000,tau:25e-9,p:0.005,apm:50e-9,jit:350e-12},
      sn:{n:'SNSPD',eta:0.90,D:10,tau:30e-9,p:0,apm:1e-9,jit:20e-12},
      tes:{n:'TES',eta:0.95,D:0.005,tau:2e-6,p:0,apm:1e-9,jit:50e-9}
    };
    var det='spad';
    function rng(seed){ return function(){ seed|=0; seed=seed+0x6D2B79F5|0; var x=Math.imul(seed^seed>>>15,1|seed); x=x+Math.imul(x^x>>>7,61|x)^x; return ((x^x>>>14)>>>0)/4294967296; }; }
    function ex(r,rate){ return -Math.log(1-r())/rate; }

    function sim(P,Rate,T,seed,rec){
      var r=rng(seed), ph=[], dk=[], tt=0, i;
      while(true){ tt+=ex(r,Rate); if(tt>T) break; ph.push(tt); }
      tt=0;
      if(P.D>0) while(true){ tt+=ex(r,P.D); if(tt>T) break; dk.push(tt); }
      var a=0,b=0, live=0, aq=[], st={ph:ph.length,miss:0,dead:0,real:0,dark:0,ap:0}, ev=rec?[]:null;
      function click(t,kind){
        live=t+P.tau;
        if(kind==='real') st.real++; else if(kind==='dark') st.dark++; else st.ap++;
        if(ev) ev.push({t:t,k:kind});
        if(P.p>0 && r()<P.p){ var ta=t+P.tau+ex(r,1/P.apm); var j=aq.length; aq.push(ta); while(j>0 && aq[j-1]>ta){ aq[j]=aq[j-1]; j--; } aq[j]=ta; }
      }
      while(a<ph.length || b<dk.length || aq.length){
        var tp=a<ph.length?ph[a]:Infinity, td=b<dk.length?dk[b]:Infinity, ta=aq.length?aq[0]:Infinity;
        if(ta===Infinity && tp===Infinity && td===Infinity) break;
        if(tp<=td && tp<=ta){
          a++;
          if(r()>=P.eta){ st.miss++; if(ev) ev.push({t:tp,k:'miss'}); }
          else if(tp<live){ st.dead++; if(ev) ev.push({t:tp,k:'dead'}); }
          else { if(ev) ev.push({t:tp,k:'det'}); click(tp,'real'); }
        } else if(td<=ta){
          b++; if(td>=live) click(td,'dark');
        } else {
          aq.shift(); if(ta>T) continue; if(ta>=live) click(ta,'ap');
        }
      }
      st.T=T; st.ev=ev; return st;
    }

    function draw(){
      var P=DET[det], Rate=Math.pow(10,+sl.value), i;
      $('qws-rv').textContent=fmtRate(Rate)+' per second';
      $('qws-par').textContent='η = '+Math.round(P.eta*100)+'% · dark = '+fmtRate(P.D)+' cps · dead time = '+fmtTime(P.tau)+' · afterpulsing = '+(P.p*100)+'% · jitter ≈ '+fmtTime(P.jit);
      // stats
      var N=20000, T=N/Rate; if(P.D*T>3e5) T=3e5/P.D;
      var st=sim(P,Rate,T,12345,false);
      var real=st.real/T, ap=st.ap/T, tot=(st.real+st.dark+st.ap)/T;
      var liveFrac=Math.max(0,1-tot*P.tau), dark=st.dark>50?st.dark/T:P.D*liveFrac;
      var falseR=dark+ap, all=real+falseR, falseShare=all>0?falseR/all:0;
      var absorbed=st.ph-st.miss, deadLoss=absorbed>0?st.dead/absorbed:0;
      $('qws-a').textContent=fmtRate(real)+'/s';
      $('qws-as').textContent=sig(100*real/Rate,2)+'% of photons';
      $('qws-d').textContent=sig(100*deadLoss,2)+'%';
      $('qws-f').textContent=fmtRate(falseR)+'/s';
      $('qws-fs').textContent=(falseShare<1e-4?'under 0.01':sig(100*falseShare,2))+'% of all clicks';
      $('qws-p').textContent=sig(100*P.eta*P.eta,2)+'%';
      var v, vc;
      if(deadLoss>0.3){ v='saturated: dead time is eating the signal'; vc=RED; }
      else if(falseShare>0.1){ v='noise-limited: too many false clicks'; vc=falseShare>0.3?RED:AMBER; }
      else if(P.eta<0.5){ v='clean, but most photons are lost'; vc=AMBER; }
      else { v='healthy'; vc=GREEN; }
      var ve=$('qws-v'); ve.textContent=v; ve.style.color=vc;

      // strip
      var W=40/Rate, sr=sim(P,Rate,W,777,true), s='', X0=20, X1=620;
      function x(tm){ return X0+tm/W*(X1-X0); }
      s+=t(X0,14,'photons',{c:'#8f8f8f',fs:10});
      s+=t(X0,72,'clicks',{c:'#8f8f8f',fs:10});
      s+='<line x1="'+X0+'" y1="44" x2="'+X1+'" y2="44" stroke="'+AXIS+'"/>';
      s+='<line x1="'+X0+'" y1="104" x2="'+X1+'" y2="104" stroke="'+AXIS+'"/>';
      for(i=0;i<sr.ev.length;i++){
        var e=sr.ev[i]; if(e.k==='real'||e.k==='dark'||e.k==='ap'){
          var x1=x(e.t), x2=Math.min(X1,x(e.t+P.tau));
          s+='<rect x="'+x1+'" y="80" width="'+Math.max(0.5,x2-x1)+'" height="24" fill="#262626"/>';
        }
      }
      for(i=0;i<sr.ev.length;i++){
        var e2=sr.ev[i], xx=x(e2.t);
        if(e2.k==='miss') s+='<line x1="'+xx+'" y1="34" x2="'+xx+'" y2="44" stroke="#555" stroke-width="2"/>';
        else if(e2.k==='dead') s+='<line x1="'+xx+'" y1="24" x2="'+xx+'" y2="44" stroke="'+AMBER+'" stroke-width="2"/>';
        else if(e2.k==='det') s+='<line x1="'+xx+'" y1="22" x2="'+xx+'" y2="44" stroke="'+GREEN+'" stroke-width="2"/>';
        else {
          var c=e2.k==='real'?GREEN:(e2.k==='dark'?RED:PURPLE);
          s+='<line x1="'+xx+'" y1="78" x2="'+xx+'" y2="104" stroke="'+c+'" stroke-width="2.5"/>';
        }
      }
      s+=t(X0,122,'0',{fs:9.5});
      s+=t(X1,122,fmtTime(W),{fs:9.5,a:'end'});
      s+=t((X0+X1)/2,122,'grey band = dead time after each click',{fs:9.5,a:'middle',c:'#6a6a6a'});
      sv.innerHTML=s;

      var note;
      if(det==='spad') note='The free-running InGaAs SPAD has to sit out <b>'+fmtTime(P.tau)+'</b> after every click so trapped carriers can drain. That caps it near '+fmtRate(1/P.tau)+' clicks/s, and its dark counts dominate whenever the signal is weak.';
      else if(det==='uc') note='Upconversion inherits the fast silicon SPAD, so dead time barely matters below tens of Mcps. The <b>pump’s Raman noise</b> gives it about the same dark rate as an InGaAs SPAD.';
      else if(det==='sn') note='The SNSPD keeps <b>'+sig(100*P.eta*P.eta,2)+'%</b> of pairs and makes almost no false clicks. Push past ~10 Mcps and the tens-of-ns recovery starts to show.';
      else note='The TES is the quietest and most efficient detector here, but its film takes <b>'+fmtTime(P.tau)+'</b> to cool. It saturates around a few hundred thousand photons a second, and its ~'+fmtTime(P.jit)+' jitter is the price of measuring energy.';
      $('qws-note').innerHTML=note;
      mark(R,'det',det);
    }
    onBtn(R,'det',function(v){ det=v; draw(); });
    sl.addEventListener('input',draw);
    draw();
  })();
})();
</script>{% endraw %}