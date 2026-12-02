# Voice Studio and Barge-In

## Hands-Free `"Hello RAINA"` Wake Word
- **Always-on local detector:** Runs quietly in the background without internet access and works even when other applications are in focus.
- **Standalone or Inline:** Say *"Hello RAINA"* to wake her up (`Listening` sonar rings + natural reply), or *"Hello RAINA, what time is it?"* to execute in one breath.
- **Continuous Conversation:** Ask follow-ups naturally without repeating the wake phrase; RAINA returns to standby automatically when the conversation ends.

## Low-Latency Audio & `<2ms` Instant Barge-In
- **Persistent `16 kHz` Ring Buffer (`PersistentAudioCaptureHub`):** Keeps a single `30ms`-frame stream warm with a `2.25s` pre-roll buffer, eliminating `400–800ms` mic cold-open lag.
- **Noise & Echo Handling:** `85 Hz` high-pass desk/fan rumble filter, adaptive room noise gate, and `350ms` post-TTS echo shield.
- **Instant Barge-In:** Speak over RAINA at any moment while she is talking—her speech stops in `<2ms`, her LLM stream aborts immediately, and your interrupting words are preserved via the pre-roll buffer.

## 8 Conversational Response Styles
`Natural Conversation` · `Teaching Mode` · `Technical Mode` · `Professional Mode` · `Task Execution Mode` · `Learning Mode` · `Creative Mode` · `Brief Mode`
