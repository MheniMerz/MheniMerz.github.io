---
layout: post
section-type: post
title: "turn the pump down when the wind picks up : software control for a 64 km quantum link"
category: 'networking'
tags: [ 'networking', 'fiber', 'quantum' ]
---

in [the quantum LAN post]({% post_url 2026-09-07-a-quantum-lan-on-deployed-fiber %}) i ended one of the "push on" items by pointing at a preprint out of Maryland. it was the first work i had seen that treats an entangled-photon source's pump power as something you adjust while the link is running, instead of a number you pick on the bench and leave alone. i called it the right shape. the revised version, [Rate-Fidelity Control for Wide-Area Quantum Links](https://arxiv.org/abs/2608.07163) by Connor Clayton, Cory Nunn, Quinn Carmack, Wayne McKenzie, Anne Marie Richards, Xiaodi Wu and Bobby Bhattacharjee, went up on November 3, so it gets the long version now.

disclosure first. i'm not an author, but the paper leans on my work. its baseline uses the compensator settings from [our aerial fiber paper]({% post_url 2026-07-20-holding-entanglement-together-on-a-wire-in-the-wind %}), the 62 km leg of its link is the fiber from that paper, and Wayne McKenzie and Anne Marie Richards are co-authors of mine on the DC-QNet clock work. some of the critique below is aimed at choices that came from my paper.

the one-line version: the link is 64 km of fiber from College Park to Gaithersburg, more than 70% of it strung between poles, and its polarization drifts in seconds during the day and in minutes at night. the paper builds a controller that dims the source as the fiber drifts, and decides when to stop for compensation the way a bird decides when to leave a berry bush. in simulations driven by measured drift, it delivers 14% more entangled pairs per second than the best fixed policy the authors tried, and it needs no new hardware.

the first half of this post explains how the controller thinks, with two widgets. the second half is what i'd push on, including a re-run of the baseline that changes how i read the 14%, and then where i think this goes next, with one more widget.

## the link

the source sits at the Laboratory for Telecommunication Sciences in College Park. one photon of each pair is detected there. the other runs 2 km of buried fiber to a switch at the University of Maryland, then 62 km of partially aerial fiber to NIST in Gaithersburg. end to end loss is about 18 dB. it's the same 62 km the aerial post was about, so i'll skip the tour. buried fiber keeps its polarization for hours, aerial fiber loses it in seconds, and the sun, the wind and the trucks decide which kind of afternoon you get.

three things decide what comes out the far end: a source that can trade rate for quality, a fiber that drifts, and a compensator that fixes the drift but has to take the link offline to do it.

### a source with a dimmer

the source is spontaneous parametric down-conversion. a pulsed 775 nm laser, 76 million pulses a second, goes into a nonlinear crystal, and once in a while a pump photon splits into two 1550 nm photons, which the rest of the setup turns into a polarization-entangled pair. "once in a while" is the important part. the process is random, so if you pump harder you get more pairs per pulse, and also more pulses that carry two pairs at once. then the detectors can match a photon from one pair with a photon from the other. those matches look like pairs and carry no entanglement, so the measured state gets noisier.

so the pump power works like a dimmer that trades rate for fidelity. the authors measured it four times on two days, from 25 to 300 mW. fidelity to a perfect Bell state falls from about 0.95 at the low end to about 0.83 at the top, nearly in a straight line, and the rate climbs in a straight line. after 18 dB of fiber that's about 5 pairs a second at the dim end and about 106 at the bright end. they also show that a commercial four-wave-mixing source behaves the same way, even though the physics inside it is completely different, which is the argument that this is a property of sources in general and not of their particular one.

### a fiber that drifts

the fiber rotates the polarization of every photon by some amount, and on aerial fiber that amount keeps changing. if θ is the angle on the Poincaré sphere between where a photon's polarization should be and where the fiber put it, the polarization fidelity is

```
    F_pol  =  (1 + cos θ) / 2
```

and the end to end fidelity is close to the product of the two pieces:

```
    F  ≈  F_sd × F_pol
```

where F_sd is the source-and-detector fidelity from the dimmer. the appendix shows the product slightly underestimates the true value, by less than 1.7% when both pieces are above 0.8.

the drift data is public along with the simulator, so i went through it. it's 68 hours of Stokes vectors, one every 100 ms, from Friday September 29 to Monday October 2, 2023. start from a perfectly compensated link and ask how long it takes to lose fidelity:

- between 10 a.m. and 6 p.m., F_pol drops below 0.99 after about 10 seconds (median) and below 0.98 after about 27. one time in ten it's below 0.98 within 6 seconds.
- between 10 p.m. and 6 a.m., the same two thresholds take about 4.6 and 8.6 minutes.

that's roughly a factor of 20 between the middle of the night and the middle of the afternoon. the bar chart in the second widget shows the whole day.

### a compensator that needs the link to itself

polarization is corrected by Qunnect's automated polarization compensator, the same box as in the aerial post. it sends bright classical reference light down the fiber in the same channel as the photons, measures what the fiber did to it, and drives a polarization controller until the damage is undone. because the reference light shares the photons' channel, the link has to stop distributing entanglement while it runs.

you talk to the box with three numbers. every time you probe it, it spends 44 ms measuring F_pol. if F_pol is above a trigger, it hands the link straight back. if not, it runs a gradient descent until F_pol passes a target or a timeout expires. in the aerial paper we used 0.98, 0.99 and 55 seconds, and by my arithmetic in that post, the rare sessions that hit the 55 second timeout caused more than half of our downtime.

the algorithm inside the box is proprietary, so the authors modelled it: plain gradient descent on the sphere, one step every 27.7 ms, with the fiber's drift pushing back against each step. they fitted the step size to 70 hours of compensation data from a similar 62 km aerial link. the fit is reasonable in the bulk and drifts off in the long tail, which they say plainly.

## decision one: how hard to pump

put the dimmer and the drift together and the first rule writes itself. if the application needs fidelity F_min, set the pump so the end to end fidelity lands exactly on it:

```
    F_sd  =  F_min / F_pol
```

any brighter and you fall below the floor, any dimmer and you waste pairs. as the fiber drifts, F_pol falls, F_sd has to rise, and the pump comes down.

<div class="qw" id="qw-dim" data-qw><div class="qw-hd"><span class="qw-t">a dimmer for the source</span><span class="qw-s">fitted to the paper&rsquo;s released source data: four tomography runs on two days, each fitted with a straight line from 25 to 300 mW, and the controller works from the average line. the rate is the local coincidence rate minus the link&rsquo;s 18 dB, which reproduces the paper&rsquo;s 85.6 pairs/s bound.</span><span class="qw-lg"><i style="background:#32c29e"></i>source fidelity, as the controller assumes<i style="background:repeating-linear-gradient(90deg,#cfcfcf 0 5px,transparent 5px 8px)"></i>after the fiber<i style="background:#5fb4ea"></i>pairs per second, right axis<i style="background:#ef6b5b"></i><span>F<sub>min</sub></span><i style="background:#f2a03d"></i>the source on the day you pick</span></div><div class="qw-ctl"><div class="qw-g"><span class="qw-l">the source today</span><span class="qw-b" data-grp="day"><button type="button" data-v="avg" class="on" aria-pressed="true">as the controller assumes</button><button type="button" data-v="a">a day like runs 1 and 2</button><button type="button" data-v="b">a day like runs 3 and 4</button></span></div></div><div class="qw-sl"><label class="qw-sr"><span class="qw-l">polarization fidelity, F<sub>pol</sub> <b id="qwd-pv"></b></span><input type="range" id="qwd-p" min="0.95" max="1" step="0.001" value="0.99"></label><label class="qw-sr"><span class="qw-l">what the application asks for, F<sub>min</sub> <b id="qwd-mv"></b></span><input type="range" id="qwd-m" min="0.8" max="0.96" step="0.0025" value="0.85"></label></div><svg class="qw-svg" id="qwd-plot" viewBox="0 0 640 286" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Source fidelity and pair rate against pump power, with the fidelity floor and the controller's setpoint"></svg><div class="qw-out"><div class="qw-oi"><span class="qw-ok">pump setpoint</span><span class="qw-ov" id="qwd-op">-</span></div><div class="qw-oi"><span class="qw-ok qw-bs">pairs per second</span><span class="qw-ov" id="qwd-or">-</span></div><div class="qw-oi"><span class="qw-ok">cost of the drift</span><span class="qw-ov" id="qwd-oc">-</span><span class="qw-os">against F<sub>pol</sub> = 1</span></div><div class="qw-oi qw-grow"><span class="qw-ok">verdict</span><span class="qw-ov qw-txt" id="qwd-ov">-</span></div></div><p class="qw-n" id="qwd-note"></p><noscript><p class="qw-n">With F_min = 0.85 and a perfect fiber, the controller sets about 245 mW and gets 85.6 pairs/s. At F_pol = 0.99 it drops to about 225 mW and 78.5 pairs/s, and at 0.98 to about 206 mW and 71.3 pairs/s. If the source behaves like the third and fourth runs instead of the average, the real fidelity at 225 mW is 0.831, below the floor; if it behaves like the first two runs, it is 0.869 and about 96 pairs/s were available.</p></noscript></div>

with a perfect fiber and F_min = 0.85 the setpoint is about 245 mW and 85.6 pairs a second, which is also the paper's upper bound for any protocol. let F_pol drop to 0.98 and the setpoint falls to about 206 mW, giving up about 17% of the pairs to buy back what the fiber took. push F_min past about 0.9475 and nothing works at any pump power, because that's all the source delivers at its dimmest. ignore the source buttons for now. they come back in the critique.

the catch is that the controller doesn't know F_pol. it only finds out when it probes the compensator, and every probe costs 44 ms without entanglement.

## decisions two and three: when to look, and when to fix

### planning for bad luck

between probes the controller has to guess F_pol. the guess comes from a model built out of the trace itself. how far the polarization moved over the last interval predicts how far it will move over the next one, and the model stores the whole distribution of the next move given the last, gathered from 24 hours of data. the controller then plans for the bad end of that distribution. with δ = 0.10 it sets the pump as if the drift will be at its 90th percentile, so it expects to fall below F_min no more than one time in ten.

so the pump jumps back up after every probe, because the guess gets replaced by a measurement, and then sinks again as the planned drift grows. the paper's Fig. 6 shows half a minute of this, a sawtooth that trends down.

### when to look

a probe costs 44 ms of zero rate. what it buys is a measurement in place of a pessimistic guess, which lets the pump go back up. so the controller probes when the pairs it expects to gain over the next stretch, by knowing, outweigh the pairs it loses during those 44 ms. that's a value-of-information test. in the example the paper walks through, at 8 in the morning, it fires every second or two.

### when to fix

compensation is the expensive move. right after one, the rate is high, and it decays as the fiber wanders off. compensate too often and you spend the day compensating. too rarely and you spend it running a dim source. the paper maximizes the average rate over one period, from the end of one compensation to the end of the next, and the answer takes two lines of calculus: **compensate when the rate right now has fallen to the period's average, with the compensation time counted in.**

ecologists will recognize this. it's Charnov's marginal value theorem from 1976. a bird feeding in a bush should move on when the bush's yield drops to the average yield of the whole trip, flying time included. here the compensation is the flight to the next bush.

the authors add one trick to make the flight time predictable. they set the compensator's target to 1.0, which a drifting fiber never reaches, and its timeout to one second. so every compensation takes exactly one second. that bounds the downtime, cuts off the slow tail of the gradient descent where each extra step buys less, and makes the rule easy to compute. a version that picked the duration on the fly gained 0.2% over 24 hours (0.7% at night, 0.8% by day) and cost a lot more computation, so they kept the fixed second. in the aerial post i argued that what we needed was a compensation routine that couldn't fail to converge. one that always stops after a second gets you most of that.

<div class="qw" id="qw-for" data-qw><div class="qw-hd"><span class="qw-t">when to stop and fix the fiber</span><span class="qw-s">a toy built on the paper&rsquo;s drift trace. for each hour it uses how fast the polarization wandered in those 68 hours (Sept 29 to Oct 2, 2023). after each compensation the pump starts high and comes down as the planned drift grows, with F<sub>min</sub> = 0.85. it leaves out the fidelity checks, so it isn&rsquo;t the paper&rsquo;s controller, but the stopping rule is the same.</span><span class="qw-lg"><i style="background:#32c29e"></i>rate right now<i style="background:repeating-linear-gradient(90deg,#f2a03d 0 5px,transparent 5px 8px)"></i>average over the period, compensation included<i style="background:#3a2626"></i>compensating<i style="background:transparent;border:2px solid #32c29e;width:10px;height:10px;border-radius:50%"></i>the rule&rsquo;s choice</span></div><span class="qw-pl">median drift after 100 s, by hour of day (tap a bar)</span><svg class="qw-svg" id="qwf-bars" viewBox="0 0 640 64" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Median polarization drift after 100 seconds for each hour of the day"></svg><div class="qw-ctl"><div class="qw-g"><span class="qw-l">one compensation takes</span><span class="qw-b" data-grp="cmp"><button type="button" data-v="1" class="on" aria-pressed="true">1 s, this paper</button><button type="button" data-v="5">5 s</button><button type="button" data-v="20">20 s</button><button type="button" data-v="55">55 s, a timed-out session</button></span></div><div class="qw-g"><span class="qw-l">reset</span><span class="qw-b" data-grp="rule"><button type="button" data-v="rule" class="qw-go">compensate by the rule</button></span></div></div><div class="qw-sl"><label class="qw-sr"><span class="qw-l">hour of day <b id="qwf-hv"></b></span><input type="range" id="qwf-h" min="0" max="23" step="1" value="13"></label><label class="qw-sr"><span class="qw-l">plan for this percentile of drift <b id="qwf-qv"></b></span><input type="range" id="qwf-q" min="50" max="99" step="1" value="90"></label><label class="qw-sr"><span class="qw-l">compensate after <b id="qwf-tv"></b></span><input type="range" id="qwf-t" min="0" max="1000" step="1" value="400"></label></div><svg class="qw-svg" id="qwf-plot" viewBox="0 0 640 252" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Pair rate and period-average rate against time since the last compensation"></svg><div class="qw-out"><div class="qw-oi"><span class="qw-ok qw-bs">the rule compensates every</span><span class="qw-ov" id="qwf-ot">-</span></div><div class="qw-oi"><span class="qw-ok qw-bs">average, by the rule</span><span class="qw-ov" id="qwf-or">-</span><span class="qw-os" id="qwf-ors"></span></div><div class="qw-oi"><span class="qw-ok qw-fs">average, your choice</span><span class="qw-ov" id="qwf-ou">-</span><span class="qw-os" id="qwf-ous"></span></div><div class="qw-oi"><span class="qw-ok">time compensating</span><span class="qw-ov" id="qwf-oc">-</span></div><div class="qw-oi qw-grow"><span class="qw-ok">verdict</span><span class="qw-ov qw-txt" id="qwf-ov">-</span></div></div><p class="qw-n" id="qwf-note"></p><noscript><p class="qw-n">At 1 p.m., planning for the 90th percentile of drift with a one-second compensation, the rule compensates about every 12 seconds and averages about 74 pairs/s. At 3 a.m. it waits about 100 seconds and averages about 84. If each compensation took 55 seconds instead, the afternoon average would fall to about 26.</p></noscript></div>

press the 55 s button and the flight takes over the picture. the rule stretches the period to make up for it and the average still collapses. that's the tail problem from the aerial post, all in one chart. move the hour slider and the rule's period goes from about 12 seconds at 1 p.m. to about 100 seconds at 3 a.m. the percentile slider is δ. plan on the median and the pump runs harder, but about half the pairs land under the floor.

## what it bought

all the results come from trace-driven simulation. a simulator replays the measured drift, the controller makes its decisions, and the drift decides what fidelity came out. the first 39 hours of the trace are for evaluation and a later 24 hours train the drift model. F_min is 0.85 unless the paper says otherwise.

<div class="table-responsive">
<table class="table table-bordered table-condensed" style="text-align:left">
<thead>
<tr><th>pairs per second</th><th>adaptive controller</th><th>best fixed policy</th><th>no drift, no downtime</th><th>time above F<sub>min</sub>, adaptive</th></tr>
</thead>
<tbody>
<tr><td>24 hours</td><td>about 67.5</td><td>59.2</td><td>85.6</td><td>95.0%</td></tr>
<tr><td>night, 10 p.m. to 6 a.m.</td><td>about 79</td><td>about 68</td><td>85.6</td><td>99.4%</td></tr>
<tr><td>day, 10 a.m. to 6 p.m.</td><td>about 59</td><td>about 56</td><td>85.6</td><td>92.2%</td></tr>
</tbody>
</table>
</div>

the adaptive numbers are backed out from the paper's percentages and the fixed-policy day and night values are read off its Fig. 7, hence the "abouts". the headline is +14% over 24 hours, +16% at night and +6% by day. i think three other results matter more than the headline.

**the best fixed policy depends on the hour and on the application.** the best fixed probe interval is about a second by day and about ten seconds at night. each fixed policy is tuned for one F_min and falls off a cliff when the application asks for more (Fig. 8), while the adaptive controller just takes F_min as an input. the authors even feed it an F_min that moves like a sine wave, which no fixed policy could follow.

**the pump does most of the work.** a version with an adaptive pump and probes on a fixed 2 to 3 second clock lands within 2.2% of the full controller. a version with a fixed pump and adaptive compensation comes out about 6% behind.

**it's cheap.** the pump is set through an electronically tunable attenuator and the compensator through its vendor's API. at runtime every decision is a table lookup. the real cost is characterization: a rate-fidelity curve for the source and enough drift statistics to build the model. the controller still beats the best fixed policy with as little as a minute of training data.

## what i'd push on

the paper is honest about its limits: one link, a modelled compensator, no closed loop on real hardware. my four points are more specific than that.

**1. the baseline only got to turn two of its five knobs.** the fixed policies were optimized over pump power and probe interval. the other three knobs, the compensator's trigger, target and timeout, were frozen at 0.98, 0.99 and 55 s, the values from our aerial paper. we ran a Bell test with those values, on a source near 0.97 fidelity. here the source runs at 0.86 to 0.87 against a floor of 0.85, so the fiber has to stay above roughly 0.977 to 0.988, and a trigger at 0.98 fires too late for the brighter of those settings. that pushes the fixed policy into a dimmer setting than it would otherwise need.

so i wrote my own version of the fixed-policy simulation, about 80 lines of Python built from the paper's description, its released trace and source data, and its compensator model, and let the trigger and timeout move:

<div class="table-responsive">
<table class="table table-bordered table-condensed" style="text-align:left">
<thead>
<tr><th>pairs per second</th><th>paper&rsquo;s fixed policy</th><th>my re-run of it</th><th>trigger 0.98, 1 s cap</th><th>trigger 0.99, 1 or 2 s cap</th><th>paper&rsquo;s adaptive</th></tr>
</thead>
<tbody>
<tr><td>24 hours</td><td>59.2</td><td>63.3</td><td>65.7</td><td>70.9 to 71.5</td><td>about 67.5</td></tr>
<tr><td>night</td><td>about 68</td><td>68.4</td><td>68.5</td><td>76.2</td><td>about 79</td></tr>
<tr><td>day</td><td>about 56</td><td>59.9</td><td>62.5</td><td>65.5</td><td>about 59</td></tr>
</tbody>
</table>
</div>

my re-run matches their night baseline almost exactly and comes out about 7% high over 24 hours and by day, so compare my columns with each other, not with theirs. inside my simulator, capping compensation at one second is worth about 4%, and moving the trigger to 0.99 as well brings the total to about 13%, the same size as the paper's headline. so a fixed policy tuned on all five knobs might land within a few percent of the adaptive controller, maybe above it by day. their simulator already takes the trigger, target and timeout as lists, so this is a short run for the authors, and i'd want to see it before reading the 14% as mostly adaptivity. the other advantage i do believe: the adaptive controller doesn't need retuning when the application or the weather changes, and a fixed policy does.

**2. the source curve is open loop, and its two days disagree.** the controller's only live measurement is F_pol. F_sd comes from a curve fitted on the bench, and that curve is the average of two days that don't agree. at 200 mW the first two runs give 0.888 and the last two give 0.852, with error bars around 0.003 each. the paper puts the spread down to polarization drift inside the source setup itself. the gap is bigger than the whole polarization margin the controller is managing. go back to the first widget and press the source buttons. at F_pol = 0.99 the controller picks 225 mW for 78.5 pairs a second. on a day like runs 3 and 4, the real fidelity at that setting is 0.831, below the floor all day, and nothing in the loop notices. on a day like runs 1 and 2 it's 0.869, and an honest setpoint would have delivered about 96 pairs a second. [Delft's link layer](https://arxiv.org/abs/2111.11332) dealt with the same problem using a fixed margin, aiming its physical layer 0.03 above whatever fidelity the application asked for. this controller keeps a margin for drift, δ, but none for its own model of the source.

**3. the headroom is in the daytime, and δ never moves.** the paper says better prediction and compensation could add less than 5%. that number comes from the night, when the controller is within 8% of the no-drift bound and 3.4% of the time goes to probes and compensation. by day the controller sits about 31% below the bound. the paper doesn't give the daytime overhead, but its 24-hour and night figures put it somewhere around 12 to 19%, which leaves 12 to 19 points lost to the pessimistic plan and to drift the compensator leaves behind. related: δ is fixed at 0.10 and never varied. the link is below F_min 5% of the time over 24 hours and 7.8% of the time by day, and those pairs go out unlabeled. the paper is upfront that throwing them away is "an evaluation convention", since nobody can check a pair without destroying it. in the toy widget, going from the 90th to the 99th percentile costs little rate and gets rid of most of the violations, which under the paper's own scoring is a net gain. it's a toy, so treat that as a reason to ask. the curve i'd want from the paper is rate against violation probability.

**4. one autumn weekend, and no closed loop.** the 24-hour evaluation runs from Friday afternoon to Saturday afternoon. the "day" window is a Saturday, and the drift model trains on Sunday into Monday morning. traffic is one of the things that shakes aerial fiber, and the trace is three years old. the eleven-month study of a hybrid aerial and buried link that i cited in the LAN post found a seasonal cycle on top of the daily one, with wind dominating in winter. one trace can't tell you whether the controller holds up in January or in a weekday rush hour. and only a closed-loop run on the fiber can tell you whether the compensator behaves like its model.

## where this goes next

most of the pieces are already in print.

**1. measure F as well as F_pol.** points 2 and 3 have the same fix: put the end to end fidelity in the loop. sacrifice a small random fraction of pairs to measurements in a couple of bases, which QKD already does for error estimation, and use the result to correct the source curve slowly while F_pol keeps driving the fast loop. Ruan and Dirkse have worked out [how to put a reliable interval on fidelity from a random sample](https://arxiv.org/abs/2409.19282) even when the noise is correlated, and they show that measuring too large a fraction makes the estimate worse. this is the kind of job [the fourth plane post]({% post_url 2026-09-12-the-fourth-plane %}) argued a measurement plane should do.

**2. let the application hand over a utility, not a floor.** the paper's objective is the most pairs per second above F_min, and that always puts the source exactly on the floor. most applications don't value pairs that way.

<div class="qw" id="qw-obj" data-qw><div class="qw-hd"><span class="qw-t">what is a pair worth?</span><span class="qw-s">three ways to score the same link on the same source line. the paper&rsquo;s: pairs per second above a floor. a key: entanglement-based QKD (BBM92, asymptotic), secret fraction 1 &minus; f&middot;h(e) &minus; h(e) with e = 2(1&minus;F)/3. distillation: the hashing bound, 1 &minus; S(&rho;). each curve is scaled to its own best. treating the noise as depolarizing is my assumption, not the paper&rsquo;s.</span><span class="qw-lg"><i style="background:#32c29e"></i>pairs above the floor<i style="background:#f2a03d"></i>secret key<i style="background:#9aa6ef"></i>distillable entanglement</span></div><div class="qw-sl"><label class="qw-sr"><span class="qw-l">polarization fidelity, F<sub>pol</sub> <b id="qwo-pv"></b></span><input type="range" id="qwo-p" min="0.95" max="1" step="0.001" value="1"></label><label class="qw-sr"><span class="qw-l">the floor, F<sub>min</sub> <b id="qwo-mv"></b></span><input type="range" id="qwo-m" min="0.8" max="0.94" step="0.0025" value="0.85"></label><label class="qw-sr"><span class="qw-l">error-correction efficiency <b id="qwo-fv"></b></span><input type="range" id="qwo-f" min="1" max="1.4" step="0.01" value="1.16"></label></div><svg class="qw-svg" id="qwo-plot" viewBox="0 0 640 262" preserveAspectRatio="xMidYMid meet" role="img" aria-label="Three objectives against pump power, each scaled to its own maximum, with the best setting for each marked"></svg><div class="qw-out"><div class="qw-oi"><span class="qw-ok qw-bs">the floor&rsquo;s choice</span><span class="qw-ov" id="qwo-a">-</span><span class="qw-os" id="qwo-as"></span></div><div class="qw-oi"><span class="qw-ok qw-fs">best for a key</span><span class="qw-ov" id="qwo-b">-</span><span class="qw-os" id="qwo-bs"></span></div><div class="qw-oi"><span class="qw-ok qw-ps">best for distillation</span><span class="qw-ov" id="qwo-c">-</span><span class="qw-os" id="qwo-cs"></span></div><div class="qw-oi qw-grow"><span class="qw-ok">verdict</span><span class="qw-ov qw-txt" id="qwo-v">-</span></div></div><p class="qw-n" id="qwo-note"></p><noscript><p class="qw-n">With a perfect fiber and F_min = 0.85, the floor objective runs at about 245 mW for 85.6 pairs/s at F = 0.850, which gives no secret key with error correction at 1.16 times the Shannon limit. The key-optimal setting is about 119 mW, F = 0.906, about 10.7 bits/s. The hashing bound peaks at about 163 mW, F = 0.886, about 17.2 ebits/s against 13.1 at the floor.</p></noscript></div>

with a perfect fiber, the floor objective runs at 245 mW and 85.6 pairs a second at fidelity 0.85. feed those pairs to entanglement-based QKD and you get no key at all: with error correction at 1.16 times the Shannon limit, the secret fraction only turns positive above F ≈ 0.853. the key-optimal setting is 119 mW, fidelity 0.906, about 10.7 key bits a second from 39.5 pairs. for distillation scored by the hashing bound, the best setting is 163 mW, and it gives about 32% more distillable entanglement than the floor does. an application could pick the right floor if it knew the source's curve. but the link knows the curve and the application doesn't. so either the link exposes its frontier, which the paper itself proposes for multi-link control, or it accepts a utility. Vardoyan and Wehner's [quantum network utility maximization](https://arxiv.org/abs/2210.08135) already defines utilities based on distillable entanglement, secret key fraction and negativity.

**3. get rid of the downtime.** the probes, the forager rule and the fixed second all exist because the reference light shares the photons' channel. ORNL's [dim-reference heterodyne compensator](https://arxiv.org/abs/2411.15135) measures polarization continuously from references dim enough to sit next to the photons, and it held an average relative fidelity of 0.94 for over 30 hours on a metro network with no downtime. put that under this paper's controller and two of the three decisions go away. what's left is the pump following a measured F_pol, which is the part the paper found mattered most anyway.

**4. forecast with the weather.** the drift model only looks at the last interval. the paper's own repository includes weather data from both ends of the link, and the model doesn't use it. on the classical side, Abdelli and co-authors [forecast polarization changes on aerial fiber several steps ahead from weather inputs](https://arxiv.org/abs/2409.03663), and the [aerial and buried drift study](https://arxiv.org/abs/2607.07629) plans short-term forecasting from lagged weather and drift history. the daytime is where the headroom is, and it's also where a forecast that knows the wind is picking up should beat one that only knows the last few seconds.

**5. two links.** the paper sketches the multi-link problem and stops there. the nearest real system is Qunnect's [entanglement swapping between two independent sources over 17.6 km of New York fiber](https://doi.org/10.1103/4xr6-2w3d), published in PRX Quantum on November 10. a swap needs both links up at the same moment, so one link's compensation stalls the other, and this controller makes no promises about when its compensations happen. on the memory side, Tacettin, Qu, Davies and co-authors showed that [picking the rate-fidelity trade-off adaptively](https://arxiv.org/abs/2509.17576) can build several simultaneous links up to 20 times faster than a constant choice. it's the same knob with a different objective.

**6. run it on the fiber.** it's software, and the attenuator and the API already exist. the experiment i'd most like to see is the boring one: a month on the College Park to Gaithersburg fiber, the adaptive controller taking turns with the best fully tuned fixed policy, reporting rate, the share of time below F_min and the 5th-percentile fidelity, hour by hour, weekdays included.

## the short version

- the link is 64 km from College Park to Gaithersburg, more than 70% aerial, 18 dB. its polarization drifts away in seconds by day and in minutes at night.
- the SPDC source trades rate for fidelity through its pump power: about 0.95 at 25 mW down to about 0.83 at 300 mW, while the rate grows from about 5 to about 106 pairs a second after the link.
- the controller sets the pump so F_sd × F_pol lands on F_min, plans for 90th-percentile drift between probes, probes when the information is worth 44 ms, and compensates when the rate falls to the period's average. that last rule is Charnov's marginal value theorem.
- every compensation takes exactly one second, because the target is unreachable and the timeout is one second. that bounds the downtime and loses almost nothing against a smarter duration.
- in trace-driven simulation: **+14% over the best fixed policy across 24 hours**, +16% at night, +6% by day, above F_min 95% of the time. adaptive pumping is most of the gain.
- the fixed baseline could only tune two of its five knobs, and the compensator settings came from my aerial paper. in my re-run, retuning the trigger alone gives a fixed policy about 13%. the adaptive controller's clearest win is that it never needs retuning.
- the source curve averages two days that differ by 0.037 at 200 mW, more than the whole polarization margin. on the worse day the controller would run below F_min all day without knowing it.
- the "less than 5%" headroom comes from the night. by day the controller is about 31% below the no-drift bound.
- next: measure end to end fidelity in the loop, let applications pass a utility (at F_min = 0.85 QKD gets no key), get rid of the downtime with a dim coexisting reference, forecast with the weather, coordinate two links, and run it closed loop for a month.

Wi-Fi has been doing rate adaptation since the 1990s. the first published scheme, Auto Rate Fallback in Lucent's WaveLAN-II, was a pair of counters: drop to a lower rate after two lost frames in a row, try a higher one after ten successes. a quantum link can't play that game, because it can't count its successes. once you measure a pair to see whether it was good, the pair is gone. so this controller has to predict where Wi-Fi gets to count, and the places i'd improve it are the ones where it predicts something it could have measured. even so, i'd rather have this controller on our fiber than the 55 second timeout i helped configure, and putting it there takes no new hardware, only a process that can reach an attenuator and an API.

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
.qw-b button.qw-go{background:#1d3b34;border-color:#32c29e;color:#d8f5ec}
.qw-b button.qw-go:hover{background:#245047}
.qw-sl{display:flex;flex-wrap:wrap;gap:16px;margin-bottom:12px}
.qw-sr{flex:1 1 200px;display:flex;flex-direction:column;gap:6px;cursor:pointer}
.qw-sr input[type=range]{-webkit-appearance:none;appearance:none;width:100%;height:4px;background:#3a3a3a;border-radius:2px;outline:none;margin:4px 0}
.qw-sr input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;appearance:none;width:15px;height:15px;border-radius:50%;background:#32c29e;cursor:grab;border:0}
.qw-sr input[type=range]::-moz-range-thumb{width:15px;height:15px;border-radius:50%;background:#32c29e;cursor:grab;border:0}
.qw-sr input[type=range]:focus-visible{outline:2px solid #32c29e;outline-offset:4px}
.qw-svg{display:block;width:100%;height:auto;overflow:visible}
.qw-pane{margin-bottom:6px}
.qw-pl{display:block;font-size:11px;text-transform:uppercase;letter-spacing:.08em;color:#8f8f8f;margin:6px 0 4px}
.qw-st{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:15px;color:#e6e6e6;background:#141414;border:1px solid #2a2a2a;border-radius:4px;padding:9px 12px;margin:8px 0 4px;text-align:center;letter-spacing:.02em;overflow-x:auto;white-space:nowrap}
.qw-st small{display:block;font-family:"Open Sans","Helvetica Neue",Helvetica,Arial,sans-serif;font-size:11px;color:#8f8f8f;letter-spacing:.04em;margin-top:3px;white-space:normal}
.qw-ki{color:#32c29e}
.qw-kb{color:#5fb4ea}
.qw-kr{color:#ef6b5b}
.qw-ks{color:#9aa6ef}
.qw-out{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.qw-oi{flex:0 1 auto;min-width:120px;background:#212121;border:1px solid #303030;border-radius:4px;padding:7px 10px}
.qw-grow{flex:1 1 200px}
.qw-ok{display:block;font-size:10px;text-transform:uppercase;letter-spacing:.08em;color:#8f8f8f}
.qw-ok.qw-bs{color:#32c29e}
.qw-ok.qw-fs{color:#f2a03d}
.qw-ok.qw-ps{color:#9aa6ef}
.qw-ov{display:block;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:14px;color:#fff;margin-top:2px;font-variant-numeric:tabular-nums}
.qw-ov sup{font-size:9px;line-height:0}
.qw-ov.qw-txt{font-family:inherit;font-size:13px;font-weight:600}
.qw-os{display:block;font-size:10.5px;color:#8f8f8f;margin-top:2px;line-height:1.35}
.qw-n{font-size:12px;color:#9a9a9a;margin:11px 0 0;line-height:1.55}
.qw-n b{color:#cfcfcf;font-weight:600}
.qw-n sup{font-size:9px;line-height:0}
@media(max-width:600px){.qw{padding:14px 12px 12px}.qw-ctl{gap:12px}.qw-st{font-size:13px}}
</style>

<script>
(function(){
  var GREEN='#32c29e', AMBER='#f2a03d', PURPLE='#9aa6ef', BLUE='#5fb4ea', RED='#ef6b5b',
      GREY='#6a6a6a', AXIS='#3a3a3a', TICK='#7d7d7d', LIGHT='#cfcfcf', GRID='#2a2a2a', DIM='#4a4a4a';
  var MINUS='−', TIMES='×';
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

  function P(v){ return (Math.round(v*10)/10).toString(); }
  function mark(root,grp,val){
    var bs=root.querySelectorAll('[data-grp="'+grp+'"] button'), i;
    for(i=0;i<bs.length;i++){
      if(bs[i].getAttribute('data-v')===val){ bs[i].classList.add('on'); bs[i].setAttribute('aria-pressed','true'); }
      else { bs[i].classList.remove('on'); bs[i].removeAttribute('aria-pressed'); }
    }
  }
  function onBtn(root,grp,cb){
    var bs=root.querySelectorAll('[data-grp="'+grp+'"] button');
    Array.prototype.forEach.call(bs,function(b){ b.addEventListener('click',function(){ cb(b.getAttribute('data-v')); }); });
  }
  function T(x,y,s,o){
    o=o||{};
    return '<text x="'+P(x)+'" y="'+P(y)+'" fill="'+(o.fill||TICK)+'" font-size="'+(o.fs||9.5)+'" text-anchor="'+(o.a||'start')+'"'+
      (o.fw?' font-weight="'+o.fw+'"':'')+'>'+s+'</text>';
  }
  function L(x1,y1,x2,y2,c,w,extra){
    return '<line x1="'+P(x1)+'" y1="'+P(y1)+'" x2="'+P(x2)+'" y2="'+P(y2)+'" stroke="'+c+'" stroke-width="'+(w||1)+'"'+(extra||'')+'/>';
  }
  function RC(x,y,w,h,fill,extra){
    return '<rect x="'+P(x)+'" y="'+P(y)+'" width="'+P(Math.max(0,w))+'" height="'+P(Math.max(0,h))+'" fill="'+fill+'"'+(extra||'')+'/>';
  }
  function CI(cx,cy,r,fill,extra){ return '<circle cx="'+P(cx)+'" cy="'+P(cy)+'" r="'+r+'" fill="'+fill+'"'+(extra||'')+'/>'; }
  function PATH(pts,c,w,extra){
    if(!pts.length) return '';
    var d='M'+P(pts[0][0])+' '+P(pts[0][1]), i;
    for(i=1;i<pts.length;i++) d+='L'+P(pts[i][0])+' '+P(pts[i][1]);
    return '<path d="'+d+'" fill="none" stroke="'+c+'" stroke-width="'+(w||2)+'" stroke-linejoin="round" stroke-linecap="round"'+(extra||'')+'/>';
  }
  var DASH=' stroke-dasharray="5 4"';

  /* =======================================================================
     SHARED SOURCE MODEL, from the paper's released tomography data
     (data/MIRA_source_characterization, tomo_results_th=12.pkl).

     Four runs on two days, 25 to 300 mW. Each run is fitted with a straight
     line, as in the paper's hardware.py, and the controller uses the average
     of the four lines:

       F_sd(P)  = 0.958615 - 0.00044360 P            (P in mW)
       rate(P)  = 0.36546 P - 3.8926  pairs/s       (local coincidences x 10^-1.8)

     The rate line reproduces the paper's 85.6 pairs/s bound at F_sd = 0.85.
     Runs 1-2 and runs 3-4 were taken on different days; their own average
     lines are kept for the "source today" buttons:

       runs 1-2:  F_sd = 0.97045 - 0.00041068 P
       runs 3-4:  F_sd = 0.94678 - 0.00047652 P
     ======================================================================= */
  var SRC={avg:{m:-0.00044360,b:0.958615}, a:{m:-0.00041068,b:0.97045}, b:{m:-0.00047652,b:0.94678}};
  var RM=0.36546, RB=-3.8926, PMIN=25, PMAX=300;
  function fsd(Pw,d){ d=d||SRC.avg; return d.b+d.m*Pw; }
  function pumpFor(F,d){ d=d||SRC.avg; return (F-d.b)/d.m; }
  function rate(Pw){ return Math.max(0,RM*Pw+RB); }
  function clampP(Pw){ return Math.min(PMAX,Math.max(PMIN,Pw)); }
  // Brightest pump that keeps fsd(P)*Fpol >= Fmin on line d; null if even 25 mW fails.
  function setpoint(Fpol,Fmin,d){
    var need=Fmin/Fpol;
    if(need>fsd(PMIN,d)+1e-12) return null;
    return clampP(pumpFor(need,d));
  }
  function f3(x){ return x.toFixed(3); }

  /* =======================================================================
     1. A DIMMER FOR THE SOURCE
     ======================================================================= */
  (function(){
    var R=$('qw-dim'); if(!R) return;
    var sp=$('qwd-p'), sm=$('qwd-m'), svg=$('qwd-plot'), day='avg';
    var X0=50, X1=588, Y0=14, Y1=246, FLO=0.78, FHI=0.98, RHI=110;
    function px(Pw){ return X0+Pw/300*(X1-X0); }
    function pf(F){ return Y1-(F-FLO)/(FHI-FLO)*(Y1-Y0); }
    function pr(r){ return Y1-r/RHI*(Y1-Y0); }
    function line(fn,map){ var pts=[],Pw; for(Pw=PMIN;Pw<=PMAX;Pw+=5) pts.push([px(Pw),map(fn(Pw))]); return pts; }
    function draw(){
      var Fpol=+sp.value, Fmin=+sm.value, d=SRC[day];
      $('qwd-pv').textContent=f3(Fpol);
      $('qwd-mv').textContent=f3(Fmin);
      var s='', i;
      s+=RC(px(0),Y0,px(PMIN)-px(0),Y1-Y0,'#1f1f1f');
      s+=T(px(PMIN/2),Y0+12,'off',{a:'middle',fs:8.5,fill:'#5d5d5d'});
      [0.80,0.85,0.90,0.95].forEach(function(F){
        s+=L(X0,pf(F),X1,pf(F),GRID,1);
        s+=T(X0-6,pf(F)+3.5,F.toFixed(2),{a:'end'});
      });
      [0,25,50,75,100].forEach(function(r){ s+=T(X1+6,pr(r)+3.5,''+r,{fill:'#4f8db5'}); });
      for(i=0;i<=300;i+=50) s+=T(px(i),Y1+14,i+(i===300?' mW':''),{a:'middle'});
      s+=L(X0,Y1,X1,Y1,AXIS,1);
      s+=T(X0-6,Y0-3,'fidelity',{a:'end',fs:9});
      s+=T(X1+6,Y0-3,'pairs/s',{fill:'#4f8db5',fs:9});
      s+=T((X0+X1)/2,Y1+28,'pump power',{a:'middle',fs:9.5});
      // rate on the right axis
      s+=PATH(line(rate,pr),BLUE,1.8,' opacity="0.9"');
      // the floor
      s+=L(X0,pf(Fmin),X1,pf(Fmin),RED,1.4,DASH);
      s+=T(X1-4,pf(Fmin)-5,'F<tspan dy="2" font-size="7.5">min</tspan>',{a:'end',fill:RED});
      // what the controller assumes
      s+=PATH(line(function(Pw){return fsd(Pw);},pf),GREEN,2.2);
      s+=PATH(line(function(Pw){return fsd(Pw)*Fpol;},pf),LIGHT,1.6,DASH);
      if(day!=='avg'){
        s+=PATH(line(function(Pw){return fsd(Pw,d);},pf),AMBER,2,' opacity="0.95"');
        s+=PATH(line(function(Pw){return fsd(Pw,d)*Fpol;},pf),AMBER,1.4,DASH+' opacity="0.8"');
      }
      var Ps=setpoint(Fpol,Fmin), Pnd=setpoint(1,Fmin);
      var out={}, verdict='', vc=GREEN, note='';
      if(Ps===null){
        s+=T((X0+X1)/2,pf(0.97),'no pump power reaches F_min through this fiber: time to compensate',{a:'middle',fill:RED,fs:10.5});
        out.p='-'; out.r='0'; out.c='-';
        verdict='compensate now'; vc=RED;
        note='Even at 25 mW the source gives <b>'+f3(fsd(PMIN))+'</b>, and through a fiber at F<sub>pol</sub> = '+f3(Fpol)+' that is <b>'+f3(fsd(PMIN)*Fpol)+'</b>, under the floor. Dimming can only buy back so much. Past this point the only move left is to stop and compensate, which is the second widget.';
      } else {
        var r=rate(Ps), rnd=Pnd===null?0:rate(Pnd);
        s+=L(px(Ps),Y0,px(Ps),Y1,'#ffffff',1,' opacity="0.35"');
        s+=CI(px(Ps),pr(r),4.5,BLUE,' stroke="#fff" stroke-width="1.5"');
        s+=CI(px(Ps),pf(fsd(Ps)*Fpol),4.5,'#fff',' stroke="'+GREEN+'" stroke-width="2"');
        s+=T(px(Ps)+(Ps>230?-8:8),Y0+12,'setpoint '+Math.round(Ps)+' mW',{a:Ps>230?'end':'start',fill:LIGHT,fs:9.5});
        out.p=Math.round(Ps)+' mW'; out.r=r.toFixed(1);
        out.c=rnd>0?(MINUS+Math.max(0,(1-r/rnd)*100).toFixed(0)+'%'):'-';
        if(day==='avg'){
          verdict= Fpol>=0.9995 ? 'no drift, nothing to buy back' : 'on target, by the controller’s own curve';
          note='The controller picks the brightest setting that still lands on the floor, F<sub>sd</sub> = F<sub>min</sub> / F<sub>pol</sub> = <b>'+f3(Fmin/Fpol)+'</b>, which is <b>'+Math.round(Ps)+' mW</b> and <b>'+r.toFixed(1)+' pairs/s</b>. '+
               (Pnd!==null && Fpol<0.9995 ? 'A fiber that did not drift would allow '+Math.round(Pnd)+' mW and '+rnd.toFixed(1)+' pairs/s. The difference is what the drift costs.' : 'Drag F<sub>pol</sub> down and watch the setpoint walk left.');
        } else {
          var Ft=fsd(Ps,d)*Fpol, Pt=setpoint(Fpol,Fmin,d), rt=Pt===null?0:rate(Pt);
          s+=CI(px(Ps),pf(Ft),4.5,AMBER,' stroke="#fff" stroke-width="1.5"');
          if(Ft<Fmin-1e-9){
            verdict='real F = '+f3(Ft)+': below the floor, and nothing in the loop sees it'; vc=RED;
            note='On a day like '+(day==='a'?'runs 1 and 2':'runs 3 and 4')+', the source at '+Math.round(Ps)+' mW actually gives <b>'+f3(fsd(Ps,d))+'</b>, so the pairs arrive at <b>'+f3(Ft)+'</b>, under F<sub>min</sub> all the time. The only thing the controller measures is F<sub>pol</sub>, and F<sub>pol</sub> is fine. '+
                 (Pt===null ? 'On this day no pump setting would meet the floor at all.' : 'An honest setpoint for this day is '+Math.round(Pt)+' mW and '+rt.toFixed(1)+' pairs/s.');
          } else {
            verdict='real F = '+f3(Ft)+': margin left unused'; vc=AMBER;
            note='On a day like '+(day==='a'?'runs 1 and 2':'runs 3 and 4')+', the source at '+Math.round(Ps)+' mW actually gives <b>'+f3(fsd(Ps,d))+'</b>, so the pairs arrive at <b>'+f3(Ft)+'</b>, above the floor by '+(Ft-Fmin).toFixed(3)+'. '+
                 (Pt===null ? '' : 'The right setpoint for this day is '+Math.round(Pt)+' mW and <b>'+rt.toFixed(1)+' pairs/s</b>, '+Math.round((rt/r-1)*100)+'% more than the controller delivers.');
          }
        }
      }
      svg.innerHTML=s;
      $('qwd-op').innerHTML=out.p; $('qwd-or').innerHTML=out.r; $('qwd-oc').innerHTML=out.c;
      var ve=$('qwd-ov'); ve.textContent=verdict; ve.style.color=vc;
      $('qwd-note').innerHTML=note;
    }
    onBtn(R,'day',function(v){ day=v; mark(R,'day',v); draw(); });
    sp.addEventListener('input',draw); sm.addEventListener('input',draw);
    draw();
  })();

  /* =======================================================================
     2. WHEN TO STOP AND FIX THE FIBER (toy)

     Drift: from the paper's released trace (68 h, 1 s means of the 100 ms
     Stokes data). For each hour of day, the median angle the polarization
     moved over a lag t was fitted with

       theta_med(t) = sqrt(J^2 + (A t^0.66)^2)   degrees

     (J: fast jitter the compensator cannot remove; A: hourly drift speed).
     The angle is treated as Rayleigh distributed, so the q-th percentile is
     theta_med * sqrt(-2 ln(1-q)) / sqrt(2 ln 2). q = 0.90 is the paper's
     delta = 0.10.

     After each compensation the pump follows F_sd = F_min / F_pol,plan(t),
     F_min = 0.85, on the average source line. The period average is

       rbar(t) = integral_0^t r / (t + c)

     and the rule compensates at the maximum of rbar, where r(t) = rbar(t).
     Fidelity checks are not modelled.
     ======================================================================= */
  (function(){
    var R=$('qw-for'); if(!R) return;
    var J=[0.80,0.80,0.80,0.90,0.80,0.70,0.90,0.90,0.90,1.40,2.00,2.20,1.60,1.90,2.10,2.00,3.10,1.80,0.70,0.80,0.70,0.80,0.70,0.80];
    var A=[0.246,0.221,0.176,0.138,0.159,0.168,0.242,0.496,0.918,0.948,0.907,0.816,1.498,1.508,1.085,1.389,0.948,0.841,0.458,0.197,0.390,0.248,0.201,0.204];
    var M100=[5.1,4.9,3.7,2.6,3.0,3.4,4.9,9.8,19.4,20.6,18.2,16.3,35.1,33.2,22.6,29.2,18.0,16.8,9.3,3.8,8.8,4.9,4.3,4.3];
    var AL=0.66, FMIN=0.85, TGRID=600, DT=0.05, NG=Math.round(TGRID/DT);
    var sh=$('qwf-h'), sq=$('qwf-q'), st=$('qwf-t'), svg=$('qwf-plot'), bars=$('qwf-bars');
    var c=1, tUser=null, followRule=true, cache=null;
    function hr(h){ var a=h%12===0?12:h%12; return a+(h<12?' a.m.':' p.m.'); }
    function model(h,q){
      var k=Math.sqrt(-2*Math.log(1-q))/Math.sqrt(2*Math.log(2)), r=new Float64Array(NG+1), i, t, th, Fp, need, Pw;
      for(i=0;i<=NG;i++){
        t=i*DT;
        th=k*Math.sqrt(J[h]*J[h]+Math.pow(A[h]*Math.pow(t,AL),2))*Math.PI/180;
        if(th>Math.PI) th=Math.PI;
        Fp=0.5*(1+Math.cos(th));
        need=FMIN/Math.max(Fp,1e-9);
        if(need>fsd(PMIN)){ r[i]=0; continue; }
        Pw=clampP(pumpFor(need));
        r[i]=rate(Pw);
      }
      return r;
    }
    function averages(r,cc){
      var rb=new Float64Array(NG+1), cum=0, i, best=0, bi=0;
      rb[0]=0;
      for(i=1;i<=NG;i++){
        cum+=0.5*(r[i-1]+r[i])*DT;
        rb[i]=cum/(i*DT+cc);
        if(rb[i]>best){ best=rb[i]; bi=i; }
      }
      return {rb:rb,best:best,bi:bi};
    }
    function tFromSlider(v){ return Math.exp(Math.log(1)+(+v)/1000*Math.log(TGRID)); }
    function sliderFromT(t){ return Math.round(Math.log(Math.max(1,t))/Math.log(TGRID)*1000); }
    function fmtS(t){ if(t<1e-9) return '0'; return t>=120?(t/60).toFixed(1)+' min':(t>=10?Math.round(t)+' s':t.toFixed(1)+' s'); }
    function drawBars(h){
      var s='', W=640, n=24, gap=3, bw=(W-20-gap*(n-1))/n, x, i, hgt, mx=36;
      for(i=0;i<n;i++){
        x=10+i*(bw+gap); hgt=M100[i]/mx*40;
        s+='<rect data-h="'+i+'" x="'+P(x)+'" y="'+P(46-hgt)+'" width="'+P(bw)+'" height="'+P(hgt)+'" rx="1.5" fill="'+(i===h?GREEN:'#3b3b3b')+'" style="cursor:pointer"/>';
        s+='<rect data-h="'+i+'" x="'+P(x)+'" y="0" width="'+P(bw)+'" height="48" fill="transparent" style="cursor:pointer"/>';
        if(i%6===0) s+=T(x+bw/2,60,hr(i),{a:'middle',fs:8.5});
      }
      s+=T(630,9,M100[h].toFixed(1)+'° at '+hr(h),{a:'end',fs:9,fill:LIGHT});
      bars.innerHTML=s;
    }
    function draw(){
      var h=+sh.value, q=+sq.value/100;
      $('qwf-hv').textContent=hr(h);
      $('qwf-qv').textContent=Math.round(q*100)+'th';
      if(!cache || cache.h!==h || cache.q!==q){ cache={h:h,q:q,r:model(h,q)}; }
      var r=cache.r, av=averages(r,c), Tst=av.bi*DT;
      if(followRule || tUser===null){ tUser=Math.max(1,Tst); st.value=sliderFromT(tUser); }
      var iu=Math.min(NG,Math.round(tUser/DT)), rbu=av.rb[iu];
      $('qwf-tv').textContent=fmtS(tUser);
      drawBars(h);
      var s='', X0=50, X1=620, Y0=12, Y1=212, RHI=90;
      var Tv=Math.min(TGRID,Math.max(30,2.6*Math.max(Tst,tUser)));
      var tmin=-c;
      function px(t){ return X0+(t-tmin)/(Tv-tmin)*(X1-X0); }
      function py(v){ return Y1-v/RHI*(Y1-Y0); }
      [0,20,40,60,80].forEach(function(v){ s+=L(X0,py(v),X1,py(v),GRID,1); s+=T(X0-6,py(v)+3.5,''+v,{a:'end'}); });
      s+=T(X0-6,Y0-2,'pairs/s',{a:'end',fs:9});
      s+=RC(px(-c),Y0,px(0)-px(-c),Y1-Y0,'#3a2626');
      if(px(0)-px(-c)>34) s+=T((px(-c)+px(0))/2,Y0+14,'compensating',{a:'middle',fs:9,fill:'#c98f8f'});
      // ticks
      var step=Tv<=40?10:(Tv<=100?20:(Tv<=250?50:100)), t;
      for(t=0;t<=Tv+1e-9;t+=step) s+=T(px(t),Y1+14,fmtS(t),{a:'middle'});
      if(c>=10) s+=T(px(-c),Y1+14,MINUS+c+' s',{a:'middle',fill:'#c98f8f'});
      s+=T((X0+X1)/2,Y1+28,'time since the last compensation ended',{a:'middle',fs:9.5});
      s+=L(X0,py(85.6),X1,py(85.6),'#888',1,' stroke-dasharray="2 3"');
      s+=T(X1-2,py(85.6)-4,'no drift, no downtime: 85.6',{a:'end',fs:8.5,fill:'#9a9a9a'});
      var pts=[], pts2=[], i, stepI=Math.max(1,Math.round(Tv/DT/500)), tt;
      for(i=0;i<=NG;i+=stepI){ tt=i*DT; if(tt>Tv) break; pts.push([px(tt),py(r[i])]); if(i>0) pts2.push([px(tt),py(av.rb[i])]); }
      s+=PATH(pts,GREEN,2.2);
      s+=PATH(pts2,AMBER,1.8,DASH);
      // user marker
      s+=L(px(tUser),Y0,px(tUser),Y1,'#fff',1.2,' opacity="0.55"');
      s+=CI(px(tUser),py(rbu),4.5,'#fff',' stroke="'+AMBER+'" stroke-width="2"');
      s+=T(px(tUser)+(px(tUser)>X1-120?-6:6),Y0+26,'you compensate',{a:px(tUser)>X1-120?'end':'start',fill:LIGHT,fs:9});
      if(av.best>0){
        s+=CI(px(Tst),py(av.best),6.5,'none',' stroke="'+GREEN+'" stroke-width="2"');
      }
      svg.innerHTML=s;
      var frac=c/(Tst+c);
      $('qwf-ot').textContent=av.best>0?fmtS(Tst):'never';
      $('qwf-or').textContent=av.best.toFixed(1);
      $('qwf-ors').textContent='about '+Math.round(q*100)+'% of them above F_min';
      $('qwf-ou').textContent=rbu.toFixed(1);
      $('qwf-ous').textContent=av.best>0?(Math.round(rbu/av.best*100)+'% of the rule’s average'):'';
      $('qwf-oc').textContent=av.best>0?Math.round(frac*100)+'%':'-';
      var ve=$('qwf-ov'), vd, vc;
      if(av.best<=0){ vd='this plan never clears F_min'; vc=RED; }
      else if(Math.abs(rbu/av.best-1)<0.01){ vd='at the rule’s optimum: rate has fallen to the average'; vc=GREEN; }
      else if(tUser<Tst){ vd='too early: compensating more than it pays'; vc=AMBER; }
      else { vd='too late: running a dim source for too long'; vc=AMBER; }
      ve.textContent=vd; ve.style.color=vc;
      var good=av.best*q;
      $('qwf-note').innerHTML= av.best<=0 ? 'Planning for the '+Math.round(q*100)+'th percentile of drift at '+hr(h)+' leaves no pump setting that clears the floor, even right after a compensation.' :
        'At '+hr(h)+', with a '+c+' s compensation and a plan for the '+Math.round(q*100)+'th percentile, the rule compensates every <b>'+fmtS(Tst)+'</b> and averages <b>'+av.best.toFixed(1)+' pairs/s</b>, of which about <b>'+good.toFixed(1)+'</b> clear the floor. '+
        (c>=20 ? 'Each compensation now costs '+c+' s of nothing, so the rule waits longer and the average still drops. That is what a timed-out session does to a link.' :
         (q<0.75 ? 'An optimistic plan runs the pump harder, but about '+Math.round((1-q)*100)+'% of the pairs land under the floor and count for nothing.' :
          'The green ring is where the rate right now has fallen to the period average, the point where stopping to fix the fiber starts to pay.'));
    }
    onBtn(R,'cmp',function(v){ c=+v; mark(R,'cmp',v); draw(); });
    onBtn(R,'rule',function(){ followRule=true; draw(); });
    sh.addEventListener('input',function(){ followRule=true; draw(); });
    sq.addEventListener('input',function(){ followRule=true; draw(); });
    st.addEventListener('input',function(){ followRule=false; tUser=tFromSlider(st.value); draw(); });
    bars.addEventListener('click',function(e){
      var h=e.target && e.target.getAttribute && e.target.getAttribute('data-h');
      if(h!==null && h!==undefined && h!==''){ sh.value=h; followRule=true; draw(); }
    });
    draw();
  })();

  /* =======================================================================
     3. WHAT IS A PAIR WORTH?

     Same source line, F = F_sd * F_pol (the paper's product form).
       floor:  rate if F >= F_min, else 0                  (the paper's objective)
       key:    rate * max(0, 1 - f h(e) - h(e)),  e = 2(1-F)/3
               (BBM92, asymptotic, error correction at f times the Shannon limit)
       hash:   rate * max(0, 1 - S(Werner state with fidelity F))
               (hashing bound on distillable entanglement)
     Noise is treated as depolarizing, which is an assumption.
     ======================================================================= */
  (function(){
    var R=$('qw-obj'); if(!R) return;
    var sp=$('qwo-p'), sm=$('qwo-m'), sf=$('qwo-f'), svg=$('qwo-plot');
    function h2(x){ if(x<=0||x>=1) return 0; return -x*Math.log(x)/Math.LN2-(1-x)*Math.log(1-x)/Math.LN2; }
    function keyFrac(F,f){ var e=2*(1-F)/3; return Math.max(0,1-f*h2(e)-h2(e)); }
    function hashFrac(F){
      var a=Math.max(F,1e-12), b=Math.max((1-F)/3,1e-12);
      var S=-(a*Math.log(a)+3*b*Math.log(b))/Math.LN2;
      return Math.max(0,1-S);
    }
    function draw(){
      var Fpol=+sp.value, Fmin=+sm.value, f=+sf.value;
      $('qwo-pv').textContent=f3(Fpol); $('qwo-mv').textContent=f3(Fmin); $('qwo-fv').textContent=f.toFixed(2);
      var Ps=[], fl=[], ky=[], hs=[], Pw, F, r, i;
      for(Pw=PMIN;Pw<=PMAX+1e-9;Pw+=0.1){
        F=fsd(Pw)*Fpol; r=rate(Pw);
        Ps.push(Pw); fl.push(F>=Fmin-1e-12?r:0); ky.push(r*keyFrac(F,f)); hs.push(r*hashFrac(F));
      }
      function argmax(a){ var b=0,bi=0; for(var k=0;k<a.length;k++) if(a[k]>b){b=a[k];bi=k;} return {v:b,i:bi}; }
      var Pfl=setpoint(Fpol,Fmin), iFl=-1;
      if(Pfl!==null){ iFl=Math.min(Ps.length-1,Math.max(0,Math.round((Pfl-PMIN)/0.1))); }
      var mK=argmax(ky), mH=argmax(hs), mF=iFl>=0?{v:rate(Pfl),i:iFl,P:Pfl}:{v:0,i:0};
      var X0=50, X1=620, Y0=14, Y1=222;
      function px(p){ return X0+p/300*(X1-X0); }
      function py(v){ return Y1-v*(Y1-Y0); }
      var s='';
      s+=RC(px(0),Y0,px(PMIN)-px(0),Y1-Y0,'#1f1f1f');
      [0,0.25,0.5,0.75,1].forEach(function(v){ s+=L(X0,py(v),X1,py(v),GRID,1); s+=T(X0-6,py(v)+3.5,Math.round(v*100)+'%',{a:'end'}); });
      for(i=0;i<=300;i+=50) s+=T(px(i),Y1+14,i+(i===300?' mW':''),{a:'middle'});
      s+=T(X0-6,Y0-3,'share of best',{a:'end',fs:9});
      s+=T((X0+X1)/2,Y1+28,'pump power',{a:'middle',fs:9.5});
      function curve(a,m,c,extra){
        if(m.v<=0) return '';
        var pts=[]; for(var k=0;k<a.length;k+=10) pts.push([px(Ps[k]),py(a[k]/m.v)]);
        return PATH(pts,c,2.2,extra);
      }
      s+=curve(fl,{v:mF.v>0?Math.max.apply(null,fl):0},GREEN,'');
      s+=curve(ky,mK,AMBER,'');
      s+=curve(hs,mH,PURPLE,'');
      function vmark(i,c,lbl,dy){
        s+=L(px(Ps[i]),Y0,px(Ps[i]),Y1,c,1.2,' stroke-dasharray="3 3" opacity="0.8"');
        s+=T(px(Ps[i])+4,Y0+10+dy,lbl,{fill:c,fs:9});
      }
      if(mF.v>0) vmark(mF.i,GREEN,'floor',24);
      if(mK.v>0) vmark(mK.i,AMBER,'key',0);
      if(mH.v>0) vmark(mH.i,PURPLE,'hashing',12);
      svg.innerHTML=s;
      function box(id,m,unit,arr){
        if(m.v<=0){ $(id).textContent='nothing'; $(id+'s').textContent='no setting works'; return; }
        var Pm=(m.P!==undefined)?m.P:Ps[m.i], Fp=fsd(Pm)*Fpol;
        $(id).textContent=m.v.toFixed(1)+' '+unit;
        $(id+'s').textContent=Math.round(Pm)+' mW, F = '+f3(Fp);
      }
      box('qwo-a',mF,'pairs/s'); box('qwo-b',mK,'bits/s'); box('qwo-c',mH,'ebits/s');
      var ve=$('qwo-v'), vd='', vc=AMBER;
      if(mF.v>0){
        var Fat=fsd(mF.P)*Fpol, kAt=rate(mF.P)*keyFrac(Fat,f), hAt=rate(mF.P)*hashFrac(Fat);
        var kp=mK.v>0?kAt/mK.v:0, hp=mH.v>0?hAt/mH.v:0;
        vd='at the floor: '+Math.round(kp*100)+'% of the best key, '+Math.round(hp*100)+'% of the best distillation';
        vc= kp<0.05 ? RED : (kp<0.7||hp<0.85 ? AMBER : GREEN);
        $('qwo-note').innerHTML='Running on the floor gives <b>'+mF.v.toFixed(1)+' pairs/s</b> at F = '+f3(Fat)+'. Turned into key, that is <b>'+kAt.toFixed(1)+' bits/s</b>; the key-optimal setting gives <b>'+mK.v.toFixed(1)+'</b> at '+Math.round(Ps[mK.i])+' mW. '+
          (kAt<0.05 ? 'At this fidelity the error rate is past the point where error correction eats the whole key. ' : '')+
          'Each application has its own best setpoint, and only the link knows the curve needed to find it.';
      } else {
        vd='no pump power meets this floor'; vc=RED;
        $('qwo-note').innerHTML='This F<sub>min</sub> is above anything the source delivers through this fiber, so the floor objective gets nothing, while key and distillation still have a best setting.';
      }
      ve.textContent=vd; ve.style.color=vc;
    }
    sp.addEventListener('input',draw); sm.addEventListener('input',draw); sf.addEventListener('input',draw);
    draw();
  })();
})();
</script>{% endraw %}