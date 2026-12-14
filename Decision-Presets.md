# Decision Presets

Named examples are starting points for inspecting input/output contracts, not certified production policies.

![English Kit catalog](https://raw.githubusercontent.com/dilneiss/alr/main/static/playground-kit-en.png)

## Preset pages

- [Agent Guardrail](Preset-agent_guardrail) - agent_guardrail (noul).
- [Support Routing](Preset-support_routing) - support_routing (choice).
- [Lead Qualification](Preset-lead_qualification) - lead_qualification (score).
- [Sentiment & Ombudsman](Preset-sentiment_routing) - sentiment_routing (choice).
- [Google Ads Triage](Preset-search_triage) - search_triage (choice).
- [Meta Ads Tagging](Preset-creative_tagging) - creative_tagging (choice).
- [Landing Page Match](Preset-landing_page_match) - landing_page_match (score).
- [CCTV Surveillance & Alarm](Preset-cctv_tripwire) - cctv_tripwire (noul).
- [Cycle Safety Shield](Preset-cycle_safety_shield) - cycle_safety_shield (noul).
- [Crypto & Market Signals](Preset-crypto_trading) - crypto_trading (choice).
- [Web QA & E-Commerce](Preset-qa_web_automation) - qa_web_automation (noul).
- [Program & API QA](Preset-qa_program_automation) - qa_program_automation (choice).
- [Smart Home Assistant (Speculative Fan-Out)](Preset-smart_home) - smart_home (choice + parallel questions).

## Run a preset

1. Select a preset in the local Playground.
2. Read state, question, labels, criteria and threshold.
3. Run synthetic input; inspect output, confidence and trace.
4. Compare with a human-reviewed expected answer before using a real workflow.

A sample answer/confidence value is not an independent benchmark. See [[Evaluation and Limits]].
