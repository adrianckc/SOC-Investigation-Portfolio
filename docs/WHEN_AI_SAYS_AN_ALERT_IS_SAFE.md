# When AI Says an Alert Is Safe: Why SOC Closure Still Needs Evidence

*[Adrian Choy (@adrianckc)](https://github.com/adrianckc) · 29 December 2026*

A SOC dashboard can report zero alerts for a scheduled rule. An AI assistant can summarize that observation in a sentence. Neither observation establishes that no relevant event took place.

I built a set of offline SOC investigation tools to make this distinction testable.

## The clock that a dashboard cannot explain

Consider a synthetic sign-in case from MissedSignal. At 10:01 UTC, an account signs in successfully. The event does not become searchable until 10:08. A scheduled five-minute rule runs at 10:05 and records zero alerts. By the next run at 10:10, the event lies outside its original five-minute query window.

The rule replay illustrates two different questions:

- At execution time, was a matching event visible within the requested window?
- What alert delivery or ticket outcome was actually recorded?

With a ten-minute trial window, the modeled 10:10 run can match that event. It does not follow that the original rule emitted an alert, or that the next production change should be to double every lookback window. Repeated hits, source completeness, execution health and integration evidence still matter.

The fixture and the rule replay are public: [MissedSignal LAB-001](https://github.com/adrianckc/MissedSignal-Public/blob/66c1c3e1adf6fa12ba3c4c114dfd33eacad7ed80/examples/01%20Late%20arrival.json).

## A finding has a lifetime

ClosureLens has a related but independent example. At the original 10:06 review cutoff, the authentication export contains no events. At 10:08 a late partial export supplies the successful 10:01 sign-in.

A statement that was supported at the earlier cutoff can change when the evidence changes. A separate claim about MFA denials is not automatically contradicted by an authentication event. Each claim needs its own evidence, scope and review cutoff.

The [standalone ClosureLens Review Engine v2.1.1](https://github.com/adrianckc/ClosureLens-Review-Engine/releases/tag/v2.1.1) includes this [synthetic fixture](https://github.com/adrianckc/ClosureLens-Review-Engine/blob/v2.1.1/examples/01%20Late%20evidence.json). Its documented output identifies one supported claim, one changed claim, two blockers and a pending review. The deterministic engine runs offline; it does not need a model.

## What I would ask an AI-assisted analyst to show

Before suggesting case closure, I want to see:

1. The specific claim and which system, account and time interval it covers.
2. The evidence identifiers and whether the relevant exports are complete.
3. Which event time, collection time and review cutoff were used.
4. Contradictions, missing fields and assumptions explicitly identified.
5. A human reviewer who can verify the original records and own the operational decision.

The aim is not to make AI sound more confident. It is to make the grounds for a recommendation inspectable.

In [SignalGuard AI v1.9](https://github.com/adrianckc/SignalGuard-AI-Public/releases/tag/v1.9-demo), a fictional gateway block is followed by a later proxy allow record. The reader can challenge a **scripted** AI suggestion, cite evidence and save a handover. The demo is not a live model evaluation or production connector.

## Verify behaviour, not just a successful build

The published [MissedSignal regression report](https://github.com/adrianckc/MissedSignal-Public/blob/66c1c3e1adf6fa12ba3c4c114dfd33eacad7ed80/benchmarks/RESULTS.md) describes 128 labelled synthetic cases, 12 export profiles and 3,072 rule evaluations. The encodings are not independent incidents, and the lab metrics are not production detection rates. Passing test gates does not remove the need for source validation.

That same principle applies to code changes: if a faster implementation changes a finding, I need to know exactly why. Speed cannot justify silently changing a security decision.

My focus is evidence-driven SOC engineering: local, reproducible analysis and an explicit human review boundary.

Explore the [SOC Investigation Portfolio](https://github.com/adrianckc/SOC-Investigation-Portfolio). It uses synthetic records only; IBM QRadar is the SIEM I have administered in production, while the other named platforms in the demonstrations are simulated.

*The standalone ClosureLens Review Engine is Apache-2.0. The full dashboard and MissedSignal public editions have separate noncommercial terms. SignalGuard's public exercise has its own demo terms.*
