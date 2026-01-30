# Interview Copilot PRD

**Version:** 1.0
**Status:** Draft
**Last Updated:** 2026-01-30

---

## Executive Summary

Interview Copilot is a real-time AI assistant that listens to interviews, produces speaker-attributed transcripts, and suggests high-quality follow-up questions aligned to a pre-supplied script. Built on Pipecat voice framework with Next.js, it reduces interviewer cognitive load while ensuring comprehensive script coverage.

**Core Value Proposition:** Stay on-script, go deeper, reduce cognitive load—in real-time.

---

## Table of Contents

1. [Product Vision](#1-product-vision)
2. [User Personas](#2-user-personas)
3. [System Architecture](#3-system-architecture)
4. [Core Features (MVP)](#4-core-features-mvp)
5. [Interview Script System](#5-interview-script-system)
6. [Speaker Diarization](#6-speaker-diarization)
7. [Real-Time Suggestion Engine](#7-real-time-suggestion-engine)
8. [LLM Integration](#8-llm-integration)
9. [User Interface](#9-user-interface)
10. [Audio Pipeline](#10-audio-pipeline)
11. [Data & Privacy](#11-data--privacy)
12. [Post-Interview Features](#12-post-interview-features)
13. [Technical Specifications](#13-technical-specifications)
14. [API Design](#14-api-design)
15. [Error Handling & Edge Cases](#15-error-handling--edge-cases)
16. [Success Metrics](#16-success-metrics)
17. [MVP Scope & Roadmap](#17-mvp-scope--roadmap)

---

## 1. Product Vision

### 1.1 Problem Statement

Interviewers face significant cognitive load during interviews:
- Tracking script coverage while actively listening
- Formulating quality follow-up questions in real-time
- Taking notes without disrupting conversation flow
- Managing time across interview sections
- Maintaining consistency across multiple interviews

### 1.2 Solution

A lean, real-time copilot that:
- Produces live diarized transcripts (who said what)
- Suggests contextual follow-up questions at conversation turn boundaries
- Tracks script progress and time allocation
- Generates structured post-interview summaries

### 1.3 Use Cases

| Use Case | Description |
|----------|-------------|
| Technical Hiring | Structured technical interviews with competency rubrics |
| Behavioral Interviews | STAR-format behavioral assessments |
| User Research | Discovery interviews with research protocols |
| Stakeholder Discovery | Requirements gathering with topic guides |

### 1.4 Design Principles

1. **Interviewer in Control** — Suggestions are click-to-use, never auto-sent
2. **Minimal Distraction** — Second-screen UI, non-intrusive notifications
3. **Session Isolation** — Ephemeral runtime, no cross-session memory
4. **Privacy-First** — Clear consent, configurable retention, GDPR-ready
5. **Graceful Degradation** — Transcript-first; suggestions optional

---

## 2. User Personas

### 2.1 Primary: The Interviewer (You)

- Conducts 5-15 interviews per week
- Uses structured scripts with flexibility for follow-ups
- Values depth over checkbox completion
- Needs to reduce post-interview documentation time

### 2.2 Secondary: Panel Interviewer

- Participates in panel interviews (2-3 interviewers)
- Needs shared visibility into transcript
- May have specific section ownership

### 2.3 Out of Scope (MVP)

- Candidates (no candidate-facing features)
- Hiring managers (no cross-candidate analytics)
- HR administrators (no team management)

---

## 3. System Architecture

### 3.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              CLIENT (Next.js)                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │  Transcript  │  │  Suggestion  │  │   Script     │  │   Notes &   │ │
│  │    Panel     │  │    Panel     │  │   Tracker    │  │   Timer     │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └─────────────┘ │
│                              │                                          │
│                    WebSocket / WebRTC                                   │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
┌─────────────────────────────────┴───────────────────────────────────────┐
│                         SESSION WORKER (Python/Pipecat)                  │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                        Pipecat Pipeline                          │   │
│  │  ┌─────────┐   ┌─────────────┐   ┌───────────┐   ┌───────────┐  │   │
│  │  │ Audio   │──▶│ STT Service │──▶│ Diarizer  │──▶│Transcript │  │   │
│  │  │ Input   │   │(Speechmatics)│   │           │   │  Buffer   │  │   │
│  │  └─────────┘   └─────────────┘   └───────────┘   └─────┬─────┘  │   │
│  │                                                        │         │   │
│  │  ┌─────────────────────────────────────────────────────▼──────┐  │   │
│  │  │                   Suggestion Engine                        │  │   │
│  │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │  │   │
│  │  │  │ Turn     │  │ Context  │  │   LLM    │  │ Suggestion│  │  │   │
│  │  │  │ Detector │──│ Builder  │──│  Client  │──│  Ranker   │  │  │   │
│  │  │  └──────────┘  └──────────┘  └──────────┘  └───────────┘  │  │   │
│  │  └────────────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────┐  │
│  │  Script Engine  │  │  Research Index │  │  Web Search Agent       │  │
│  │  (YAML/JSON)    │  │  (Ephemeral)    │  │  (Gated, On-Demand)     │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
           ┌──────────────┐            ┌──────────────┐
           │ STT Provider │            │ LLM Provider │
           │ (Speechmatics)│            │ (Pluggable)  │
           └──────────────┘            └──────────────┘
```

### 3.2 Component Overview

| Component | Technology | Purpose |
|-----------|------------|---------|
| UI Client | Next.js 14+ (App Router) | Real-time interview interface |
| Session Worker | Python + Pipecat | Audio processing, STT, suggestions |
| STT Service | Speechmatics | Real-time transcription with diarization |
| LLM Service | Pluggable (Claude/GPT-4/etc) | Follow-up generation |
| Transport | WebRTC / WebSocket | Real-time audio + data streaming |
| Research Index | In-memory vector store | Session-local document retrieval |
| Storage | Optional Postgres | Session artifacts, scripts |

### 3.3 Deployment Model

**Ephemeral Per-Session Runtime:**
- Each interview spawns an isolated worker process
- No persistent memory between sessions
- Worker terminates after session end + export
- Supports self-hosted or managed deployment

```
Session Start → Spawn Worker → Run Interview → Export → Terminate
```

---

## 4. Core Features (MVP)

### 4.1 Feature Matrix

| Feature | Priority | Description |
|---------|----------|-------------|
| Live Diarized Transcript | P0 | Real-time transcript with speaker labels |
| Script Tracker | P0 | Visual progress through interview sections |
| Follow-up Suggestions | P0 | 1-3 ranked suggestions at end-of-turn |
| Research Pack Ingestion | P0 | Upload docs for session-local retrieval |
| Notes & Bookmarks | P0 | Mark moments, add inline notes |
| Post-Interview Summary | P0 | Structured summary aligned to script |
| Export | P0 | Markdown, JSON transcript + notes |
| Consent Controls | P0 | Recording consent, retention settings |
| On-Demand Suggestions | P1 | Hotkey to request suggestions anytime |
| Web Search Agent | P1 | Gated, triggered fact-checking |
| Audio Quality Warnings | P1 | Real-time quality indicators |
| Timer & Time Tracking | P1 | Section timers, speaking time stats |

### 4.2 User Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PRE-INTERVIEW                                │
│  1. Upload/select script (YAML/JSON)                                │
│  2. Upload research pack (resume, JD, docs) [optional]              │
│  3. Configure settings (language, speaker count, retention)         │
│  4. Confirm recording consent                                       │
└─────────────────────────────────────┬───────────────────────────────┘
                                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        DURING INTERVIEW                             │
│  • Live transcript streams with speaker labels                      │
│  • Script progress updates as topics are covered                    │
│  • Suggestions appear after interviewee turns                       │
│  • Interviewer clicks suggestion to copy/use                        │
│  • Notes/bookmarks captured with timestamps                         │
│  • Timer tracks section time budgets                                │
└─────────────────────────────────────┬───────────────────────────────┘
                                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        POST-INTERVIEW                               │
│  1. Auto-generated summary (aligned to script sections)             │
│  2. Review/edit transcript and speaker labels                       │
│  3. Optional rubric-assisted scoring                                │
│  4. Export (Markdown, JSON, optional PDF/SRT)                       │
│  5. Apply retention policy (keep/delete)                            │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 5. Interview Script System

### 5.1 Script Format

**Canonical Format:** YAML or JSON (schema-validated)
**Optional:** Markdown import/export for convenience

### 5.2 Script Schema

```yaml
# interview-script.yaml
meta:
  id: "tech-interview-senior-eng"
  title: "Senior Engineer Technical Interview"
  type: "technical"
  duration_target: 60  # minutes
  language: "en"
  version: "1.0"

speakers:
  - role: "interviewer"
    label: "Interviewer"
  - role: "candidate"
    label: "Candidate"
  - role: "observer"
    label: "Observer"

sections:
  - id: "intro"
    title: "Introduction"
    time_budget: 5
    questions:
      - id: "intro-1"
        primary: "Tell me about your background and what brings you to this role."
        signals:
          - "career progression"
          - "motivation"
          - "relevant experience"
        follow_ups:
          - "What specifically attracted you to our company?"
          - "How does this role fit your career goals?"

  - id: "system-design"
    title: "System Design"
    time_budget: 25
    questions:
      - id: "sd-1"
        primary: "Design a URL shortening service like bit.ly."
        signals:
          - "scalability considerations"
          - "database choice rationale"
          - "API design"
          - "caching strategy"
        rubric:
          - level: "strong"
            criteria: "Discusses horizontal scaling, consistent hashing, read replicas"
          - level: "acceptable"
            criteria: "Covers basic components, mentions caching"
          - level: "weak"
            criteria: "Only describes happy path, no scale considerations"
        constraints:
          - "Do not provide hints about specific technologies"

  - id: "behavioral"
    title: "Behavioral"
    time_budget: 20
    questions:
      - id: "beh-1"
        primary: "Tell me about a time you had to make a difficult technical decision with incomplete information."
        signals:
          - "decision-making process"
          - "stakeholder management"
          - "outcome reflection"
        follow_ups:
          - "What would you do differently?"
          - "How did you get buy-in from the team?"

policy:
  do_not_ask:
    - "age"
    - "family status"
    - "health conditions"
    - "religious beliefs"
    - "political views"
  bias_warnings:
    - pattern: "culture fit"
      warning: "Consider rephrasing to focus on specific behaviors"
```

### 5.3 Script Operations

| Operation | Description |
|-----------|-------------|
| Validate | Schema validation on upload |
| Import | Convert from Markdown to YAML/JSON |
| Export | Convert to Markdown for sharing |
| Clone | Create new script from template |
| Version | Track script revisions (git-based MVP) |

### 5.4 Script Progress Tracking

The system tracks:
- **Section Status:** Not Started / In Progress / Completed / Skipped
- **Question Coverage:** Asked / Partially Covered / Skipped
- **Signal Detection:** Which expected signals were mentioned
- **Time Allocation:** Actual vs. budgeted time per section

---

## 6. Speaker Diarization

### 6.1 STT Provider Selection

**Primary: Speechmatics**

| Capability | Speechmatics | Deepgram | AssemblyAI |
|------------|--------------|----------|------------|
| Pipecat Integration | Native, first-class | Native | Native |
| Real-time Diarization | ✅ Best-in-class | ✅ Good | ✅ Good |
| Known Speaker Profiles | ✅ Yes | ❌ No | ❌ No |
| Speaker Sensitivity Tuning | ✅ Yes | Limited | Limited |
| Latency | Low | Very Low | Low |

**Recommendation:** Speechmatics for MVP due to superior diarization accuracy and known speaker support.

### 6.2 Diarization Configuration

```python
# Pipecat Speechmatics configuration
from pipecat.services.speechmatics import SpeechmaticsSTTService

stt_service = SpeechmaticsSTTService(
    api_key=os.environ["SPEECHMATICS_API_KEY"],
    language="en",
    enable_diarization=True,
    max_speakers=3,
    speaker_sensitivity=0.7,  # 0.0-1.0, higher = more sensitive to speaker changes
    known_speakers=[
        {"label": "Interviewer", "identifier": "interviewer_profile_id"},
    ],
    enable_partials=True,
    enable_entities=True,
)
```

### 6.3 Speaker Management

| Feature | Description |
|---------|-------------|
| Auto-Detection | Diarize up to 3 speakers automatically |
| Known Speakers | Pre-register interviewer voice profile (optional) |
| Manual Relabel | Swap/correct speaker labels during or after |
| Label Stability | Avoid frequent label flipping mid-conversation |
| Confidence Display | Show uncertainty for ambiguous attribution |

### 6.4 Speaker Metrics

Track per session:
- Speaking time per participant (%)
- Interruption count (best-effort)
- Long monologue detection (> 2 min continuous)
- Overlap frequency

---

## 7. Real-Time Suggestion Engine

### 7.1 Trigger Conditions

| Trigger | Priority | Description |
|---------|----------|-------------|
| End-of-Turn | Primary | After interviewee finishes speaking |
| On-Demand | Secondary | Hotkey/button press |
| Time Nudge | Optional | Section time running low |
| Coverage Gap | Optional | Key topic not yet addressed |

### 7.2 Suggestion Types

```typescript
type SuggestionType =
  | "probe"      // Dig deeper into topic
  | "clarify"    // Resolve ambiguity
  | "redirect"   // Return to script
  | "research"   // Trigger web search
  | "flag"       // Risk warning (bias, off-limits)

interface Suggestion {
  id: string;
  type: SuggestionType;
  text: string;
  rationale: string;        // Why this suggestion
  confidence: number;       // 0.0-1.0
  scriptRef?: string;       // Related script question ID
  timestamp: number;
}
```

### 7.3 Suggestion Display

- **Count:** 1-3 ranked suggestions
- **Format:** Type label + question text + short rationale
- **Actions:** Copy | Use | Dismiss | Rate (thumbs up/down)
- **Behavior:** Session-local feedback only (no cross-session learning)

### 7.4 Context Window

The suggestion engine receives:

```typescript
interface SuggestionContext {
  // Always included
  script: {
    currentSection: ScriptSection;
    currentQuestion: ScriptQuestion;
    coveredTopics: string[];
    remainingTime: number;
  };

  // Recent conversation
  recentTurns: TranscriptTurn[];  // Last 6-12 turns

  // Research context (if provided)
  researchSnippets: RetrievedChunk[];

  // Constraints
  policy: {
    doNotAsk: string[];
    biasWarnings: BiasPattern[];
  };
}
```

### 7.5 Web Search Agent

**Behavior:** Gated, on-demand only

- Triggered by explicit user action or "Research" suggestion type
- Sanitizes query before search
- Returns summarized results, not raw pages
- Results displayed in collapsible panel
- Never auto-included in suggestions without user confirmation

---

## 8. LLM Integration

### 8.1 Provider Architecture

```typescript
interface LLMProvider {
  id: string;
  name: string;
  endpoint: string;
  model: string;
  maxTokens: number;
  temperature: number;
}

// Pluggable configuration
const providers = {
  realtime: {
    // Low-latency for suggestions
    provider: "anthropic",
    model: "claude-3-5-haiku-20241022",
    maxTokens: 256,
    temperature: 0.7,
  },
  summary: {
    // Higher quality for post-interview
    provider: "anthropic",
    model: "claude-sonnet-4-20250514",
    maxTokens: 2048,
    temperature: 0.3,
  },
};
```

### 8.2 Latency Targets

| Operation | Target | Hard Limit |
|-----------|--------|------------|
| Suggestion generation | p50 < 2s | p95 < 5s |
| Summary generation | < 30s | < 60s |

### 8.3 Prompt Architecture

```
prompts/
├── system/
│   ├── suggestion_base.md      # Core suggestion prompt
│   ├── safety_policy.md        # Do-not-ask rules
│   └── style_guide.md          # Question formatting
├── templates/
│   ├── probe.md                # Depth probe template
│   ├── clarify.md              # Clarification template
│   └── redirect.md             # Script redirect template
└── evaluation/
    ├── test_transcripts/       # Canned transcripts
    └── expected_outputs/       # Expected suggestions
```

### 8.4 Safety & Policy

All LLM outputs are checked against:
1. **Denylist:** Prohibited topics (age, family, health, etc.)
2. **Bias Patterns:** Flagged phrases with warnings
3. **Format Validation:** Must be a question, not a statement
4. **Length Limits:** Max 2 sentences per suggestion

### 8.5 Cost Control

- Suggestions only at end-of-turn (not continuous)
- Context window limited to recent turns + relevant script
- Research retrieval reduces need for large context
- Web search gated (never auto-triggered)
- Smaller model for real-time, larger for summary only

---

## 9. User Interface

### 9.1 Design Principles

- **Second-Screen Optimized:** Minimal distraction from conversation
- **Glanceable:** Key info visible at a glance
- **Keyboard-First:** Hotkeys for common actions
- **Dark/Light Mode:** Reduce eye strain

### 9.2 Layout

```
┌─────────────────────────────────────────────────────────────────────────┐
│ [Logo] Interview Copilot    │ Timer: 23:45 / 60:00    │ [Settings] [End]│
├─────────────────────────────┴───────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────┐  ┌────────────────────────────┐│
│  │         LIVE TRANSCRIPT             │  │      SUGGESTIONS           ││
│  │                                     │  │                            ││
│  │  [Interviewer] 23:42                │  │  ┌────────────────────────┐││
│  │  Tell me about your experience      │  │  │ 🔍 PROBE               │││
│  │  with distributed systems.          │  │  │ "Can you walk me      │││
│  │                                     │  │  │  through a specific    │││
│  │  [Candidate] 23:43                  │  │  │  scaling challenge?"   │││
│  │  I worked on a microservices        │  │  │ [Copy] [Dismiss] [👍👎]│││
│  │  architecture at my previous        │  │  └────────────────────────┘││
│  │  company where we had to handle     │  │                            ││
│  │  millions of requests per day...    │  │  ┌────────────────────────┐││
│  │                                     │  │  │ 🎯 CLARIFY             │││
│  │  ▊ (listening...)                   │  │  │ "What was the peak    │││
│  │                                     │  │  │  QPS you handled?"     │││
│  │                                     │  │  └────────────────────────┘││
│  │                                     │  │                            ││
│  └─────────────────────────────────────┘  │  [Request Suggestion ⌘S]   ││
│                                           └────────────────────────────┘│
│  ┌─────────────────────────────────────┐  ┌────────────────────────────┐│
│  │         SCRIPT PROGRESS             │  │         NOTES              ││
│  │                                     │  │                            ││
│  │  ✅ Introduction (5:00)             │  │  📌 23:43 - Good example   ││
│  │  🔄 System Design (15:22 / 25:00)   │  │     of scaling thinking    ││
│  │     ├─ ✅ URL Shortener             │  │                            ││
│  │     └─ ⬚ Caching Strategy           │  │  [+ Add Note]              ││
│  │  ⬚ Behavioral (0:00 / 20:00)        │  │                            ││
│  │  ⬚ Closing (0:00 / 10:00)           │  │                            ││
│  │                                     │  │                            ││
│  └─────────────────────────────────────┘  └────────────────────────────┘│
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────────┐│
│  │ 🎙️ Recording │ Speaker A: 45% │ Speaker B: 52% │ Overlap: 3% │ 🟢 Good ││
│  └──────────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────┘
```

### 9.3 Key Components

| Component | Description |
|-----------|-------------|
| Transcript Panel | Scrolling live transcript with speaker labels, timestamps |
| Suggestion Panel | 1-3 ranked suggestions with type badges |
| Script Progress | Checklist view with time tracking |
| Notes Panel | Timestamped notes and bookmarks |
| Status Bar | Audio quality, speaking time, recording status |
| Timer | Total time + section time remaining |

### 9.4 Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘/Ctrl + S` | Request suggestion now |
| `⌘/Ctrl + N` | Add note at current time |
| `⌘/Ctrl + B` | Add bookmark |
| `⌘/Ctrl + 1-3` | Copy suggestion 1/2/3 |
| `⌘/Ctrl + Enter` | Mark current question complete |
| `Space` | Toggle pause (suggestions only) |
| `Esc` | Dismiss suggestions |

### 9.5 Responsive Behavior

| Viewport | Behavior |
|----------|----------|
| Desktop (>1200px) | Full layout with all panels |
| Tablet (768-1200px) | Stacked layout, collapsible panels |
| Mobile (<768px) | Read-only transcript view (v2) |

### 9.6 Accessibility (MVP Baseline)

- Keyboard navigation for all interactive elements
- ARIA labels for key controls
- Readable contrast ratios (WCAG AA)
- Screen reader compatible transcript

---

## 10. Audio Pipeline

### 10.1 Transport Options

| Transport | Use Case | Latency | Complexity |
|-----------|----------|---------|------------|
| WebRTC | Production, best latency | Lowest | Higher |
| Small WebRTC | Lightweight WebRTC variant | Low | Medium |
| WebSocket | Prototyping, simple setup | Medium | Lower |

**MVP Default:** WebRTC with WebSocket fallback

### 10.2 Pipecat Pipeline Configuration

```python
from pipecat.pipeline.pipeline import Pipeline
from pipecat.pipeline.runner import PipelineRunner
from pipecat.pipeline.task import PipelineTask
from pipecat.transports.services.daily import DailyTransport
from pipecat.services.speechmatics import SpeechmaticsSTTService

async def create_interview_pipeline(config: InterviewConfig) -> Pipeline:
    # Transport layer
    transport = DailyTransport(
        room_url=config.room_url,
        token=config.token,
        bot_name="Interview Copilot",
    )

    # STT with diarization
    stt = SpeechmaticsSTTService(
        api_key=config.speechmatics_api_key,
        language=config.language,
        enable_diarization=True,
        max_speakers=config.max_speakers,
        speaker_sensitivity=0.7,
    )

    # Suggestion engine (custom processor)
    suggestion_engine = SuggestionProcessor(
        llm_client=config.llm_client,
        script=config.script,
        research_index=config.research_index,
    )

    # Build pipeline
    pipeline = Pipeline([
        transport.input(),
        stt,
        TranscriptBuffer(),
        TurnDetector(),
        suggestion_engine,
        WebSocketOutput(config.client_ws),
    ])

    return pipeline
```

### 10.3 Audio Quality Monitoring

| Metric | Threshold | Action |
|--------|-----------|--------|
| Volume | < -40dB | "Low volume" warning |
| Clipping | > 5% samples | "Audio clipping" warning |
| Silence | > 30s | "No audio detected" |
| Noise Floor | > -20dB | "High background noise" |

### 10.4 Pre-Recorded Audio Support

For practice and evaluation:
1. Upload audio/video file
2. Process through same pipeline (non-real-time)
3. Generate diarized transcript + retrospective suggestions
4. Useful for testing and model evaluation

---

## 11. Data & Privacy

### 11.1 Data Flow

```
Audio → STT (Cloud) → Transcript → LLM (Cloud) → Suggestions
                          │
                          ▼
                  Session Storage
                   (Ephemeral)
                          │
                          ▼
                  Export → User Download
                          │
                          ▼
                  Retention Policy Applied
```

### 11.2 Storage Model

| Data Type | Storage | Retention |
|-----------|---------|-----------|
| Audio Stream | Not stored (processed only) | N/A |
| Transcript | Session memory → optional DB | Configurable |
| Suggestions | Session memory only | Session lifetime |
| Notes | Session memory → export | Configurable |
| Research Pack | Session memory only | Session lifetime |

### 11.3 Consent Requirements

**Before Recording:**
- [ ] "I confirm I have consent to record this interview"
- [ ] "I have informed the participant about AI assistance" (recommended)
- [ ] Visible recording indicator throughout session

### 11.4 Retention Options

| Option | Behavior |
|--------|----------|
| `delete_immediately` | Delete all data after export |
| `retain_7_days` | Auto-delete after 7 days |
| `retain_30_days` | Auto-delete after 30 days |
| `retain_custom` | User-specified retention |

### 11.5 Compliance

**MVP:** GDPR-ready
- Right to deletion (immediate delete option)
- Data portability (export formats)
- Purpose limitation (interview assistance only)
- Data minimization (no unnecessary storage)

**Future:** SOC2 for enterprise

### 11.6 No-AI Mode

If required (e.g., candidate preference):
- Disable suggestion engine
- Transcript-only mode
- All other features remain functional

---

## 12. Post-Interview Features

### 12.1 Auto-Generated Summary

```markdown
# Interview Summary

**Candidate:** [Name]
**Date:** 2026-01-30
**Duration:** 58 minutes
**Script:** Senior Engineer Technical Interview

## Section Summaries

### Introduction (5 min)
- Background: 8 years experience, last 3 at [Company]
- Motivation: Interested in distributed systems challenges
- Key signal: Strong career progression ✅

### System Design (27 min)
- Covered URL shortener design comprehensively
- Discussed horizontal scaling, caching, database sharding
- Mentioned experience with Redis, PostgreSQL
- **Rating:** Strong

### Behavioral (20 min)
- Decision-making example: Migration project with tight deadline
- Demonstrated stakeholder management skills
- Could improve: More specific metrics/outcomes

## Key Moments
- 12:34 - Excellent explanation of CAP theorem tradeoffs
- 23:45 - Mentioned open source contribution to [project]
- 45:12 - Thoughtful reflection on past mistake

## Coverage Analysis
- Topics covered: 8/10 (80%)
- Skipped: Closing questions (time constraint)

## Speaking Time
- Interviewer: 35%
- Candidate: 62%
- Overlap: 3%
```

### 12.2 Rubric-Assisted Scoring

Optional feature for structured evaluation:
- Display rubric criteria per section
- Interviewer selects level (Strong/Acceptable/Weak)
- Auto-suggest based on detected signals
- Human confirmation required

### 12.3 Export Formats

| Format | Content | Use Case |
|--------|---------|----------|
| Markdown | Summary + transcript + notes | Documentation |
| JSON | Structured data (all fields) | Integration, analysis |
| PDF | Formatted report (v2) | Sharing |
| SRT/VTT | Subtitles with timestamps (v2) | Video sync |

### 12.4 Deferred Features (v2)

- Cross-candidate comparison
- Highlight reel (key moment clips)
- Analytics dashboard
- Trend analysis across interviews

---

## 13. Technical Specifications

### 13.1 Technology Stack

| Layer | Technology | Notes |
|-------|------------|-------|
| Frontend | Next.js 14+ (App Router) | React 18, TypeScript |
| Styling | Tailwind CSS | Dark/light mode |
| State | Zustand or Jotai | Lightweight state management |
| Real-time | WebSocket + WebRTC | Via Pipecat transports |
| Backend | Python 3.11+ | Pipecat workers |
| STT | Speechmatics | Primary diarization |
| LLM | Pluggable (Anthropic, OpenAI) | Provider-agnostic |
| Vector Store | In-memory (FAISS/ChromaDB) | Ephemeral per session |
| Database | PostgreSQL (optional) | Scripts, session metadata |
| Deployment | Docker, fly.io/Railway | Ephemeral workers |

### 13.2 Project Structure

```
interview-copilot/
├── apps/
│   ├── web/                    # Next.js frontend
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   ├── interview/
│   │   │   │   ├── [sessionId]/
│   │   │   │   │   ├── page.tsx
│   │   │   │   │   └── components/
│   │   │   │   └── new/
│   │   │   └── scripts/
│   │   ├── components/
│   │   │   ├── transcript/
│   │   │   ├── suggestions/
│   │   │   ├── script-tracker/
│   │   │   └── notes/
│   │   └── lib/
│   │       ├── websocket.ts
│   │       └── audio.ts
│   │
│   └── worker/                 # Python Pipecat backend
│       ├── pipelines/
│       │   ├── interview.py
│       │   └── processors/
│       │       ├── suggestion.py
│       │       ├── transcript.py
│       │       └── turn_detector.py
│       ├── services/
│       │   ├── llm.py
│       │   ├── stt.py
│       │   └── research.py
│       └── main.py
│
├── packages/
│   ├── schema/                 # Shared types (TypeScript + Python)
│   │   ├── script.ts
│   │   └── messages.ts
│   └── prompts/                # LLM prompts
│       ├── suggestion.md
│       └── summary.md
│
├── scripts/
│   ├── validate-script.ts
│   └── evaluate-prompts.py
│
└── docker/
    ├── web.Dockerfile
    └── worker.Dockerfile
```

### 13.3 API Communication

**WebSocket Messages (Client ↔ Worker):**

```typescript
// Client → Worker
type ClientMessage =
  | { type: "start_session"; config: SessionConfig }
  | { type: "request_suggestion" }
  | { type: "dismiss_suggestion"; id: string }
  | { type: "rate_suggestion"; id: string; rating: "up" | "down" }
  | { type: "add_note"; text: string; timestamp: number }
  | { type: "mark_question"; questionId: string; status: "complete" | "skip" }
  | { type: "end_session" }

// Worker → Client
type WorkerMessage =
  | { type: "transcript_update"; turns: TranscriptTurn[] }
  | { type: "suggestion"; suggestions: Suggestion[] }
  | { type: "script_progress"; progress: ScriptProgress }
  | { type: "audio_quality"; metrics: AudioMetrics }
  | { type: "session_ended"; summary: InterviewSummary }
  | { type: "error"; code: string; message: string }
```

### 13.4 Performance Requirements

| Metric | Target |
|--------|--------|
| Transcript latency | < 500ms from speech end |
| Suggestion latency | p50 < 2s, p95 < 5s |
| UI responsiveness | < 100ms for interactions |
| Memory (worker) | < 2GB per session |
| Startup time | < 5s session initialization |

### 13.5 Scalability

**MVP:** 1-5 concurrent sessions
**Design:** One worker per session (horizontal scaling)

```
Load Balancer → Worker Pool → Session Workers (1:1)
```

---

## 14. API Design

### 14.1 REST Endpoints

```
# Scripts
GET    /api/scripts              # List scripts
POST   /api/scripts              # Create script
GET    /api/scripts/:id          # Get script
PUT    /api/scripts/:id          # Update script
DELETE /api/scripts/:id          # Delete script
POST   /api/scripts/validate     # Validate script schema

# Sessions
POST   /api/sessions             # Create session
GET    /api/sessions/:id         # Get session status
DELETE /api/sessions/:id         # End session
GET    /api/sessions/:id/export  # Export session data

# Research
POST   /api/sessions/:id/research  # Upload research docs
```

### 14.2 WebSocket Endpoint

```
WS /api/sessions/:id/stream
```

Handles real-time:
- Audio streaming (via WebRTC/WebSocket transport)
- Transcript updates
- Suggestion delivery
- UI events

### 14.3 Webhooks (Optional)

```typescript
interface WebhookPayload {
  event: "session.started" | "session.ended" | "transcript.final";
  sessionId: string;
  timestamp: string;
  data: Record<string, unknown>;
}
```

---

## 15. Error Handling & Edge Cases

### 15.1 Audio Issues

| Issue | Detection | Response |
|-------|-----------|----------|
| Low volume | < -40dB average | Show warning, suggest mic adjustment |
| Clipping | > 5% clipped samples | Show warning |
| No audio | > 30s silence | "No audio detected" alert |
| Poor quality | Low confidence scores | Mark transcript segments, pause suggestions |

### 15.2 Speaker Overlap

- Detect overlapping speech (best-effort)
- Show "overlap" indicator in transcript
- Pause suggestion generation until speech stabilizes
- Allow manual correction of speaker labels

### 15.3 Multi-Language Support

| Scenario | Handling |
|----------|----------|
| Session language set | Transcribe in that language |
| Auto-detect | Detect and confirm with user |
| Mixed language | Transcribe in detected language, suggestions in interviewer language |
| Translation | Optional translate suggestions (v2) |

### 15.4 Connection Failures

```
STT Disconnect → Retry (3x, exponential backoff) → Fallback to local buffer
LLM Timeout → Show "thinking" → Retry → Degrade to transcript-only
WebSocket Drop → Auto-reconnect → Resync transcript state
```

### 15.5 Degraded Mode

If services fail:
1. **Transcript-first:** Continue recording, buffer locally
2. **Suggestions paused:** Hide suggestion panel, show status
3. **Post-process:** Offer to reprocess after session ends

### 15.6 LLM Safety

| Risk | Mitigation |
|------|------------|
| Inappropriate question | Denylist check, policy prompt, "Report" button |
| Bias in suggestions | Bias pattern detection, warnings |
| Off-topic suggestion | Script alignment scoring, dismiss tracking |
| Hallucinated facts | Research retrieval grounding, web search verification |

---

## 16. Success Metrics

### 16.1 Primary Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Suggestion Latency | p50 < 2s | Time from turn-end to suggestion display |
| Suggestion Use Rate | > 30% | Suggestions copied/used vs. shown |
| Script Coverage | > 80% | Topics/questions addressed |
| Transcript Accuracy | < 5% correction rate | User edits / total turns |
| Speaker Attribution | < 10% "unknown" | Unattributed turns |

### 16.2 Secondary Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Session Completion | > 95% | Sessions ended normally |
| Post-Interview Time | -50% | Time to complete write-up |
| User Satisfaction | > 4/5 | Post-session rating |
| Suggestion Quality | > 3.5/5 | Thumbs up rate |

### 16.3 Instrumentation

```typescript
interface SessionAnalytics {
  sessionId: string;
  duration: number;
  suggestionsShown: number;
  suggestionsUsed: number;
  suggestionsDismissed: number;
  suggestionsRated: { up: number; down: number };
  scriptCoverage: number;
  transcriptEdits: number;
  speakerSwaps: number;
  audioQualityScore: number;
}
```

---

## 17. MVP Scope & Roadmap

### 17.1 MVP Features (v1.0)

**Must Have:**
- [ ] Pipecat real-time pipeline (WebRTC/WebSocket)
- [ ] Speechmatics STT with 3-speaker diarization
- [ ] Live transcript with speaker labels
- [ ] Script ingestion (YAML/JSON) + progress tracking
- [ ] End-of-turn suggestion generation (1-3 ranked)
- [ ] Research pack ingestion (session-local retrieval)
- [ ] Notes and bookmarks with timestamps
- [ ] Post-interview summary generation
- [ ] Export (Markdown, JSON)
- [ ] Consent capture + retention controls
- [ ] Session isolation (ephemeral workers)

**Should Have:**
- [ ] On-demand suggestion hotkey
- [ ] Gated web search agent
- [ ] Audio quality warnings
- [ ] Timer with section tracking
- [ ] Speaking time statistics
- [ ] Dark/light mode

### 17.2 v2.0 Features

- Video platform integration (Zoom/Teams/Meet)
- Panel interviewer shared view
- Cross-candidate comparison
- Highlight reel generation
- Team/organization features
- RBAC + SSO
- ATS/calendar integrations
- Advanced analytics dashboard
- AI-generated script drafts

### 17.3 Development Phases

```
Phase 1: Foundation (Weeks 1-3)
├── Pipecat pipeline setup
├── Speechmatics integration
├── Basic Next.js UI shell
└── WebSocket communication

Phase 2: Core Features (Weeks 4-6)
├── Script system implementation
├── Suggestion engine + LLM integration
├── Transcript UI with diarization
└── Research pack ingestion

Phase 3: Polish & Export (Weeks 7-8)
├── Notes and bookmarks
├── Post-interview summary
├── Export functionality
└── Consent and retention

Phase 4: Pilot & Iterate (Weeks 9-12)
├── Internal pilot testing
├── Prompt optimization
├── UX refinements
└── Performance tuning
```

### 17.4 Pilot Group

- You + 2-5 trusted interviewers
- Varied interview types (technical, behavioral, research)
- Diverse speaking styles and paces
- Feedback loop for suggestion quality

---

## Appendix A: Script Schema (JSON Schema)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["meta", "sections"],
  "properties": {
    "meta": {
      "type": "object",
      "required": ["id", "title", "type"],
      "properties": {
        "id": { "type": "string" },
        "title": { "type": "string" },
        "type": { "type": "string", "enum": ["technical", "behavioral", "research", "discovery"] },
        "duration_target": { "type": "integer", "minimum": 1 },
        "language": { "type": "string", "default": "en" },
        "version": { "type": "string" }
      }
    },
    "speakers": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "role": { "type": "string" },
          "label": { "type": "string" }
        }
      }
    },
    "sections": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "title", "questions"],
        "properties": {
          "id": { "type": "string" },
          "title": { "type": "string" },
          "time_budget": { "type": "integer" },
          "questions": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["id", "primary"],
              "properties": {
                "id": { "type": "string" },
                "primary": { "type": "string" },
                "signals": { "type": "array", "items": { "type": "string" } },
                "follow_ups": { "type": "array", "items": { "type": "string" } },
                "rubric": { "type": "array" },
                "constraints": { "type": "array", "items": { "type": "string" } }
              }
            }
          }
        }
      }
    },
    "policy": {
      "type": "object",
      "properties": {
        "do_not_ask": { "type": "array", "items": { "type": "string" } },
        "bias_warnings": { "type": "array" }
      }
    }
  }
}
```

---

## Appendix B: Message Types Reference

See `packages/schema/messages.ts` for full TypeScript definitions.

---

## Appendix C: STT Provider Comparison

| Feature | Speechmatics | Deepgram | AssemblyAI |
|---------|--------------|----------|------------|
| Pipecat Native | ✅ | ✅ | ✅ |
| Real-time Diarization | ✅ Best | ✅ Good | ✅ Good |
| Known Speakers | ✅ | ❌ | ❌ |
| Speaker Sensitivity | ✅ | Limited | Limited |
| Latency | Low | Very Low | Low |
| Cost | $$$  | $$ | $$ |

**Recommendation:** Speechmatics for MVP (best diarization accuracy)

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-01-30 | - | Initial PRD |

---

## References

- [Pipecat Documentation](https://docs.pipecat.ai/)
- [Speechmatics + Pipecat Integration](https://www.speechmatics.com/company/articles-and-news/pipecat-and-speechmatics-building-voice-agents-that-know-exactly-who-said-what)
- [Pipecat GitHub](https://github.com/pipecat-ai/pipecat)
- [Next.js Documentation](https://nextjs.org/docs)
