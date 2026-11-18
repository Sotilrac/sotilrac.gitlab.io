---
title: On the Futility of Resistance
categories:
  - Working Theory
tags:
  - meat-with-electricity
  - management
  - leadership
  - psychology
  - electronics
image: /img/blog/meat-with-electricity/electrified-ribeye.jpg
---

{% fig "/img/blog/meat-with-electricity/electrified-ribeye.jpg", "Meat with electricity: voltage is not current." %}

There is a specific feeling I get when a deadline is close and I walk past the team. I'm running hot. My shoulders are up, I've been replaying the schedule since 5 a.m., and I'm doing arithmetic on slack time. Then I see two engineers laughing at something on Slack, someone eating lunch away from their desk, and a standup that sounds relaxed. The thought arrives before I can stop it: do they understand how close this is?

I'm not the only one who does this. Leadership above me reads my calm the same way and wonders whether I grasp the stakes. People on my team read each other that way too. The same faulty instrument gets used at every level of the org chart.

The data usually disagrees with the feeling. The calm team ships, often faster than the same team did during a crunch, when everyone was visibly stressed and the bug count climbed. The trouble is in what we're measuring.

## Voltage Is Not Current

Ohm's law: V = IR. Put a voltmeter across a conductor and you see the drop, the voltage it takes to push current through it. For the same current, a better conductor shows less drop. A thick copper bus bar can move hundreds of amps with a few millivolts across it, while a thin nichrome wire carrying a fraction of that glows.

Visible stress is the voltage drop. Output is the current. A leader holding the meter sees almost nothing across a conductive team and concludes almost nothing is flowing. The meter is accurate. The leader is reading it as if it were an ammeter.

What makes a team conductive is mostly unglamorous: clear ownership, short paths between the people who need to talk, decisions that stay made, tools that work. Each one lowers the resistance, so the same work flows with less visible strain.

Some people have only ever worked around resistive wire. If every team they have seen glowed under load, a team carrying the same current at room temperature looks idle, or broken. Competent professionals with good process are a low-resistance path, and meeting one for the first time can be disorienting.

## Cooler Conducts Better

Metals have a positive temperature coefficient: resistance rises as they heat up, about 0.4% per degree Celsius for copper. Current through a resistance dissipates I²R as heat, which raises the resistance, which raises the dissipation. In a poorly cooled part that loop runs away.

Teams have the same loop. Pressure produces heat: context switching, defensive status updates, rushed reviews, refreshing the bug tracker at 11 p.m. Heat raises resistance. People hesitate before deciding, hand-offs need extra confirmation, small disagreements take longer to settle. More resistance means more drop for the same work, which looks like more stress, which invites more pressure from above.

A leader who pushes on a calm team to make it look busier is heating the conductor and making it worse at its job.

## The Curve Has Been Measured

The idea that some pressure helps and too much hurts is over a century old, and it started with literal electricity. In 1908 Robert Yerkes and John Dodson trained Japanese dancing mice to choose the correct one of two boxes, with an electric shock for the wrong choice. Weak shocks produced slow learning, moderate shocks faster learning, and the strongest shocks slowed it down again. When they made the discrimination harder, the best shock level moved lower. That second finding is the one people forget: the harder the task, the less pressure it tolerates.

Shocking mice is, of course, a flawless model of a sprint review. The curve has since been stretched far past forty mice, and Karl Teigen's 1994 paper traces how loosely it gets applied. Better evidence for engineering teams comes from Andrews and Farris, who followed about 100 scientists and engineers at a NASA lab for five years. Time pressure predicted higher usefulness, innovation and productivity, and the high performers wanted more of it. Innovation and productivity fell when the pressure people felt was well above what they wanted.

Neuroscience offers a mechanism. Amy Arnsten's work at Yale shows that the prefrontal cortex, which handles working memory and abstract reasoning, has a narrow inverted-U response to dopamine and norepinephrine. Under uncontrollable stress, high levels of these chemicals take the prefrontal cortex offline and favor older, more reflexive circuits. The part of the brain that does design work has a tight operating range.

Workplace research adds a distinction leaders can use. A 2005 meta-analysis by LePine, Podsakoff and LePine split stressors into challenges, such as workload and responsibility, and hindrances, such as red tape, politics and unclear roles. Hindrances hurt performance directly and through strain. Challenges helped directly but also raised strain, which pulled the other way, and a later meta-analysis found the direct benefit of challenge stressors close to zero. Google's Project Aristotle found psychological safety was the factor most tied to team effectiveness, ahead of who was on the team.

## Thermal Steady State

Every conductor settles at the temperature where the heat it generates equals the heat it sheds. At the right current it reaches a warm, stable operating point and stays there. Too little current and it sits at ambient doing almost no work. Too much and the steady state climbs past its rating: resistance rises, insulation ages, performance drifts. Far too much and the part fails. In people we call that burnout, and as with a burned trace, lowering the current afterward does not quickly undo it.

That makes the leader's job thermal design. The target is a team running warm and steady, with enough cooling (recovery time, slack in the plan, room to absorb surprises) to shed the heat the work produces. The optimum moves lower as the work gets harder, and pressure that arrives as a hindrance only adds resistance.

## A Voltmeter at Every Level

Each level of an organization holds a voltmeter across the level below. The board reads the CEO, the CEO reads me, I read the team, and engineers read each other. When the person above sees little drop across you, the instinct is to add voltage until the meter moves. That voltage gets passed down, and the heat ends up where the work happens.

Some of the ways leaders add voltage are expensive. Calling everyone back to the same building, or flying the team across the country for a week of meetings, makes the drop easy to see: badges swiped, seats filled, faces around a conference table. It soothes whoever ordered it, and the team pays in commute hours, travel days, and the focused work that doesn't happen in an open office. Then the visible drop becomes the metric itself. Attendance and on-site days show up on a dashboard, people get rated on how much voltage they show, and the feedback loop ends up sensing the wrong node; a regulator wired that way will keep pushing the drop up while the current falls. It's [Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law) in circuit form, and a self-fulfilling circle jerk: the anxiety creates the measure, the measure justifies the anxiety, and the current never gets measured.

The fix is to measure current directly. In a circuit you put a small, precise shunt in series and read the current through it. In a team the shunt is whatever measures output with little friction: what shipped, whether the risks named last week shrank, whether estimates held. When I feel the anxiety, I ask which instrument I'm holding. If the answer is mood, posture, or message timestamps, I'm reading voltage.

The harder part is what I do with the feeling once I notice it. The urge is to raise the voltage: demand results now, ask for the quick and dirty fix, skip the review this once. In circuit terms that is a jumper across the protection components. Current spikes for a moment, and most of it goes into heat and damage instead of the load. The team's process and tools are the circuit design, built for this current. When I'm running hot, my job is to keep my hands off the bench, trust the design, and go read the shunt.

My job has two sides. Facing up, I report current, so the people above me have a better instrument than my face. Facing down, I keep the conductor cool, which mostly means not sending the Friday-evening urgent message or calling a quick sync that is really a check on whether people are worried enough. Some heat comes with the role, and I can absorb it without passing it on.

## Rework on the Bench, Not in the Field

Sometimes the reading is real: the current is too low, and the circuit needs work. Crunch is the worst time to do it. You don't rework a board while it is powered and carrying load, because you risk a short and can't tell whether a change helped or merely coincided with something else. Under a deadline, changes to process or team structure add resistance at the moment the team has the least thermal margin. In a crunch, the best thing a leader can do is trust the team and cool things down: clear distractions, absorb noise from above, protect sleep.

Improvement belongs to the quieter stretches, when the team is on the bench. That is when you can run experiments and measure them: try a new review flow on one project, find where hand-offs stall, cross-train so two people can do each piece of work. In circuit terms you lower resistance, add cooling, and put conductors in parallel so losing one path doesn't stop the current. The next crunch then runs on revision B, designed and tested while nothing was on fire.

This also gives the anxiety somewhere useful to go. When I notice during a crunch that the circuit could be better, I write it down for the next bench session instead of rewiring it live.

I wasn't always good at this. Earlier in my career I'm sure I added more heat than I removed and mistook my own temperature for the team's. It took years to become second nature: notice the feeling, name it, go read the shunt. Looking back, the old instinct seems absurd. Expecting people to think more clearly under pressure and fear is like expecting a wire to conduct better as it starts to glow.

## Sources

- [Yerkes & Dodson (1908), The Relation of Strength of Stimulus to Rapidity of Habit-Formation](https://psychclassics.yorku.ca/Yerkes/Law/)
- [On Teigen (1994), Yerkes-Dodson: A law for all seasons (secondary summary)](https://atticusli.com/replication-crisis/yerkes-dodson-law/)
- [Andrews & Farris (1972), Time pressure and performance of scientists and engineers](https://deepblue.lib.umich.edu/items/3a0db8ac-f5c9-4c72-9e06-8368b14ad8b6)
- [Arnsten (2015), Stress weakens prefrontal networks](https://pmc.ncbi.nlm.nih.gov/articles/PMC4816215)
- [LePine, Podsakoff & LePine (2005), challenge-hindrance stressor meta-analysis](https://www.econbiz.de/Record/meta-analytic-test-challenge-stressor-hindrance-stressor-framework-explanation-inconsistent-relationships-stressors-performance-lepine-jeffery/10006109143)
- [Within-person challenge-hindrance meta-analysis (2024)](https://link.springer.com/10.1007/s10869-024-09933-y)
- [Google's Project Aristotle (InfoQ summary)](https://www.infoq.com/news/2016/10/google-perfect-team)
