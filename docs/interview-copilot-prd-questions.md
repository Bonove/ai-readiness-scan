# Interview Copilot PRD - Discovery Questions

Before writing the full PRD, we need to answer the following questions to ensure comprehensive coverage.

---

## 1. Product Vision & Goals

1. What is the primary use case? (e.g., HR interviews, research interviews, sales calls, journalism)
2. Who is the target user persona? (Interviewer, hiring manager, HR team, researcher?)
3. What is the core value proposition - real-time suggestions vs. post-interview analysis?
4. What are the success metrics? (Interview quality score, follow-up question relevance, time saved?)
5. Is this a standalone product or part of a larger suite?

---

## 2. Interview Script & Input

6. What format will the interview script be in? (JSON, Markdown, YAML, custom format?)
7. What elements does a script contain? (Questions, expected answers, scoring rubrics, topics?)
8. Can scripts be nested with conditional branches? (If answer is X, ask Y)
9. Should the system support multiple script templates?
10. How are scripts created - manual entry, import, or AI-generated from job descriptions?

---

## 3. Speaker Recognition & Diarization

11. How many speakers need to be distinguished? (2 = interviewer + candidate, or panel interviews?)
12. Should speakers be pre-registered/enrolled for better recognition?
13. How should the system handle speaker identification errors?
14. Is speaker labeling required in the transcript? (Interviewer: / Candidate:)
15. Should the system track speaking time per participant?

**STT Recommendation:** Based on research, **Speechmatics** offers the best diarization for Pipecat with:
- Real-time speaker attribution
- Configurable speaker sensitivity
- Known speaker profiles
- Max speakers parameter

---

## 4. Real-Time Suggestion Engine

16. When should suggestions appear? (After each candidate response, on-demand, continuous?)
17. What types of suggestions?
   - Follow-up questions to dig deeper
   - Clarifying questions
   - Redirect prompts (back to script)
   - Warning flags (bias detection, off-topic)
18. How many suggestions at a time? (1-3 ranked options?)
19. Should suggestions be dismissible/rateable for learning?
20. What context window is used for generating suggestions? (Last N exchanges, full interview, script + recent context?)

---

## 5. LLM Integration

21. Which LLM(s) should power the suggestions? (Claude, GPT-4, local model?)
22. What is the acceptable latency for suggestions? (<2s, <5s?)
23. Should the LLM have access to:
   - Candidate resume/CV?
   - Job description?
   - Previous interview notes?
   - Company knowledge base?
24. How should prompt engineering be handled? (Fixed prompts, configurable, A/B tested?)
25. Is there a need for specialized fine-tuning?

---

## 6. User Interface (Next.js)

26. What is the primary interface - web app, desktop app, browser extension?
27. Key UI components needed:
   - Live transcript view?
   - Suggestion panel (overlay, sidebar, separate screen?)
   - Script progress tracker?
   - Timer/duration display?
   - Note-taking area?
28. Should the UI work on tablets/mobile or desktop only?
29. Accessibility requirements? (Screen readers, keyboard navigation?)
30. Dark mode / theming requirements?

---

## 7. Audio Input & Integration

31. How is audio captured?
   - Browser microphone (WebRTC)?
   - System audio capture?
   - Integration with video call platforms (Zoom, Teams, Meet)?
   - Phone/VOIP integration?
32. Should the system support pre-recorded audio for practice/review?
33. What happens if audio quality is poor? (Warnings, fallback?)
34. Is noise cancellation required?

---

## 8. Data & Privacy

35. Where is audio processed - cloud or on-device?
36. Is transcript storage required? Where and for how long?
37. What compliance requirements apply? (GDPR, SOC2, HIPAA?)
38. Is consent capture required before recording?
39. Should candidates be informed about AI assistance?
40. Data retention policies - auto-delete after X days?

---

## 9. Post-Interview Features

41. Should the system generate an interview summary?
42. Candidate scoring/rating based on script rubric?
43. Export formats needed? (PDF report, JSON, ATS integration?)
44. Comparison across multiple candidates?
45. Highlight reel of key moments?

---

## 10. Multi-User & Collaboration

46. Single interviewer or panel support?
47. Can multiple interviewers see the same suggestions?
48. Role-based access? (Admin creates scripts, interviewers use them?)
49. Team/organization management?
50. Shared script library?

---

## 11. Technical Architecture

51. Deployment model - SaaS, self-hosted, hybrid?
52. Expected concurrent users?
53. Backend preferences beyond Next.js? (Python for Pipecat, database?)
54. WebSocket vs. SSE for real-time updates?
55. CDN/edge requirements for low latency?

---

## 12. Integration Requirements

56. Calendar integration? (Auto-create interviews from calendar events?)
57. ATS integration? (Greenhouse, Lever, Workday?)
58. Video platform integration? (Zoom, Teams, Meet SDKs?)
59. SSO/SAML requirements?
60. API access for custom integrations?

---

## 13. MVP vs. Future Scope

61. What features are must-have for MVP?
62. What features can be deferred to v2?
63. Is there a timeline/deadline for MVP?
64. Budget constraints affecting technology choices?
65. Pilot user group identified?

---

## 14. Edge Cases & Error Handling

66. How to handle multiple people speaking at once?
67. What if the candidate speaks a different language?
68. Handling technical failures mid-interview gracefully?
69. Offline/degraded mode capabilities?
70. What if the LLM suggests inappropriate questions?

---

## Quick Answers Template

For rapid PRD development, provide short answers:

| # | Question | Answer |
|---|----------|--------|
| 1 | Primary use case | |
| 2 | Target user | |
| 6 | Script format | |
| 11 | Number of speakers | |
| 16 | When to show suggestions | |
| 21 | LLM choice | |
| 26 | Primary interface | |
| 31 | Audio capture method | |
| 35 | Processing location | |
| 51 | Deployment model | |
| 61 | MVP features | |

---

## STT Provider Comparison for Diarization

| Provider | Diarization | Pipecat Integration | Latency | Notes |
|----------|-------------|---------------------|---------|-------|
| **Speechmatics** | ✅ Best | Native, first-class | Low | Known speakers, sensitivity tuning |
| **Deepgram** | ✅ Good | Native | Very low | Fast, good accuracy |
| **AssemblyAI** | ✅ Good | Native | Low | Good analytics |
| **Google STT** | ✅ Basic | Supported | Medium | Requires more config |
| **Whisper** | ❌ Limited | Supported | Higher | No native diarization |

**Recommendation:** Start with **Speechmatics** for best diarization accuracy, with Deepgram as fallback for latency-critical scenarios.

---

## Sources

- [Speechmatics + Pipecat Diarization](https://www.speechmatics.com/company/articles-and-news/pipecat-and-speechmatics-building-voice-agents-that-know-exactly-who-said-what)
- [Pipecat GitHub](https://github.com/pipecat-ai/pipecat)
- [Pipecat Deepgram Docs](https://docs.pipecat.ai/server/services/stt/deepgram)
- [AssemblyAI + Pipecat Guide](https://www.assemblyai.com/docs/voice-agents/pipecat-intro-guide)
