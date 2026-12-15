# Ethics & Limitations

- **Not a medical device.** NeuroPulse is a research/monitoring prototype.
  Predictions are probabilistic and must not be used for diagnosis or treatment.
- **Generalisation is limited.** Leakage-free accuracy on unseen participants
  (64.17% for the Advance System) remains below the majority-class baseline;
  balanced metrics (F1, ROC-AUC) show real but modest signal.
- **Dataset scope.** Stress-Predict is a pilot study (35 participants;
  participants 2–35 in the released combined HR/RR file). Results may not
  transfer across populations, devices, or real-world stressors.
- **Privacy by design.** Clinical summaries run locally via Ollama/Mistral;
  when Ollama is unavailable, a template fallback is used and explicitly
  labelled NOT LLM-generated. No health data needs to leave the machine.
- **Transparency.** Leakage-prone numbers are published only to identify and
  quantify leakage. Non-improvement is reported, not hidden.
