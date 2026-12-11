# Deception, bias and choice architecture

Most attacks target the person, not the mechanism. This file covers what makes people vulnerable and what to change in the design rather than in the user.

## Why user training does not scale

Attempts to curb phishing by teaching users the gory design details of the Internet — telling them to parse URLs in emails that seem to come from a bank — are of limited value. People default to explaining things by intentionality rather than by context, and when rational processing runs out, the emotional system takes over. A war of technical instruction and counter-instruction against phishers is unsound, because they will be better at it.

Safe defaults beat user training. Design so that the user does not have to notice.

## Heuristics and biases that matter

**Loss aversion and framing.** People dislike losing $100 they already have more than they value winning $100. Framing an action as avoiding a loss makes people more likely to take it — which is exactly why phishers send "Your account has been frozen, click here to unlock it."

**Probability misjudgement.** We anchor on an initial guess and adjust; we infer from how easily examples come to mind, which was fine for lions and is wrong when media bombard us with images of terrorism; we are more sceptical of what we hear than what we see; we over-worry about unlikely events with very bad consequences; and we believe what we worked out ourselves over what we were told.

**Present bias.** Immediate, determinate costs outweigh unpredictable future benefits. This is why people decline security updates — for years the major source of technical vulnerability online. Allowing people to delay updates cut the ignore rate from about 90% to about 34%. A better design makes updates painless enough to be mandatory or nearly so, as browsers and cloud services now do.

**The affect heuristic.** Emotions are single-threaded and worse at probability than the rational part of the brain. Make emotion salient and people answer with feeling rather than calculation. Events that evoke dread — cancer, terrorism — scare people more than the probabilities justify *and* make those probabilities harder to calculate. A busy, cognitively overloaded website sells more insurance and makes customers more vulnerable to phishing.

**Cognitive dissonance.** People are uncomfortable holding conflicting views, seek confirming information, and can persist in a wrong course of action in the face of mounting evidence. Admitting you were duped is painful, and hustlers know it. A security professional should "feel the hustle": be alert when recently established social cues and expectations pressure you to just do something you would normally have reservations about. That is the moment to step back. Training people to perceive this is hard, and getting someone to break the social flow and say "stop" is harder.

**The risk thermostat.** Seat belt laws do not save lives; they transfer casualties from occupants to pedestrians and cyclists, because drivers who feel safer drive faster to bring perceived risk back to its previous level. The lesson for evaluation: testing needs ecological validity. Measure the intervention in as realistic a setting as possible, or you measure the wrong thing.

## Defaults and the control paradox

Most people take the easiest path and assume the standard configuration is good enough. Defaults are policy. Enrolment in a pension is high where the default is enrolled and low where it is opt-in.

In security, defaults are often set by an adversary. A social network defaults to open sharing, and whenever enough people work out how to tighten their settings, the architecture changes so they must opt out again. This exploits hazardous defaults *and* the control paradox: the illusion of control causes people to share more. Granular controls give people more rope to hang themselves.

## What to ask about a flow

- What does the user see that convinces them this is genuine?
- What would they have to notice to detect a fake?
- Does the flow ever ask them to authorise something whose meaning they cannot verify?
- Does anything teach them that an unusual request is normal?
- Is the safe option the default, and is it the shortest path?
- Do they have to re-assert the safe option after every change to the product?

## Authorisation prompts as an attack surface

An authorisation prompt asks the user to approve something. If the user cannot tell what they are approving, the prompt is a liability, not a control.

Malicious-app phishing works exactly this way: an app with a plausible name ("Outlook Security Defender") and an email purporting to be from the provider, asking for access. The target lands on the genuine provider's page and authorises the app. The genuine page is what makes it convincing. State actors have used this against human-rights defenders.

The same shape appears wherever a protocol lets one application bootstrap its security off another. Users cannot distinguish "my bank is asking me to confirm a transfer" from "a game is asking me to sign a challenge".

## CAPTCHAs, and what they actually buy

A CAPTCHA asks for something people find easy and computers find hard. Early versions used a known hard AI problem — recognising distorted text on a noisy background — on the theory that breaking it meant solving the AI problem.

It did not hold up. Many image-recognition problems turned out not to be hard once smart people tried. Protocol-level attacks appeared immediately: spammers paid for access to free content with solved CAPTCHAs, including a game where you undressed a figure by solving one after another. Commercial CAPTCHA-breaking tools arrived, then generic signal-processing attacks. By 2011 the action had moved to humans: in low-income countries, people solve CAPTCHAs for about 50 cents per 1000.

The successor approach gets users to do useful work and cross-checks their answers against each other, and pushes back on cheap labour by taking tens of seconds over multiple puzzles rather than allowing rapid responses.

Implementation is often thoughtless. Visually impaired users are excluded. A toll road in Portugal throws up a CAPTCHA asking you to identify pictures of an object, when you may not read enough Portuguese to know what you are looking for.

**Review position:** a CAPTCHA is a rate-control and cost-imposition measure, not an authentication mechanism. It raises the attacker's cost per attempt. It does not stop a motivated attacker with a budget, and it taxes every legitimate user. Check that what it protects is worth that, and that an accessible path exists.
