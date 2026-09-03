<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MyTranscript</h1><h2>Google Meet Recorder &amp; Local Transcript</h2><p><strong>MyTranscript</strong> is a privacy-first, local-first Google Chrome extension for recording Google Meet sessions, capturing live captions, and exporting transcripts and recordings without sending meeting data to external servers.</p><hr><h2>Project Principles</h2><ul><li><p>🔒 Privacy-first</p></li><li><p>💻 Local-first</p></li><li><p>🚫 No backend</p></li><li><p>🚫 No cloud storage</p></li><li><p>🚫 No AI/STT API</p></li><li><p>🚫 No telemetry or analytics</p></li><li><p>📦 User-controlled data retention</p></li><li><p>🛡️ Minimal permissions</p></li></ul><hr><h2>Project Documentation</h2>
Document | Purpose
-- | --
PRD | Product requirements and acceptance criteria
Architecture | Technical architecture and data flow
Design | UI/UX and design specifications
Rules | Engineering rules and coding standards
Phases | Development roadmap and milestones
Wiki / SOP | Development and project operating procedures

<hr><h2>Technology</h2><ul><li><p>React 18</p></li><li><p>TypeScript</p></li><li><p>Chrome Extension Manifest V3</p></li><li><p>Vite</p></li><li><p>Tailwind CSS</p></li><li><p>IndexedDB</p></li><li><p>MediaRecorder API</p></li><li><p>Web Audio API</p></li><li><p>jsPDF</p></li><li><p>DOCX</p></li><li><p>Vitest</p></li></ul><hr><h2>Application Architecture</h2><pre><code class="language-text">Google Meet
     │
     ▼
Content Script
     │
     │ Captions
     ▼
Service Worker
     │
     ├──────────────► Offscreen Document
     │                       │
     │                       ▼
     │                  MediaRecorder
     │                       │
     ▼                       ▼
Transcript             IndexedDB
     │                       │
     └───────────┬───────────┘
                 ▼
            React Popup
                 │
        ┌────────┼────────┐
        ▼        ▼        ▼
       PDF      DOCX      TXT
                          │
                         WebM
</code></pre><hr><h2>Development Lifecycle</h2><pre><code class="language-text">Requirement
     ↓
GitHub Issue
     ↓
Planning
     ↓
Development
     ↓
Pull Request
     ↓
Code Review
     ↓
Testing
     ↓
Merge
     ↓
Release
     ↓
Verification
</code></pre><hr><h2>Important Links</h2><ul><li><p>Repository: MyTranscript</p></li><li><p>Issues: Project Issues</p></li><li><p>Releases: Project Releases</p></li><li><p>Project Board: GitHub Projects</p></li></ul><hr><h2>Definition of Done</h2><p>A feature is considered complete only when:</p><ul><li><p>Implementation is completed</p></li><li><p>Acceptance criteria are satisfied</p></li><li><p>Tests are completed</p></li><li><p>Code review is completed</p></li><li><p>No critical regression exists</p></li><li><p>Required documentation is updated</p></li><li><p>PR is merged</p></li><li><p>Feature is verified in the target environment</p></li></ul></body></html><!--EndFragment-->
</body>
</html># MyTranscript

## Google Meet Recorder & Local Transcript

**MyTranscript** is a privacy-first, local-first Google Chrome extension for recording Google Meet sessions, capturing live captions, and exporting transcripts and recordings without sending meeting data to external servers.

---

## Project Principles

* 🔒 Privacy-first
* 💻 Local-first
* 🚫 No backend
* 🚫 No cloud storage
* 🚫 No AI/STT API
* 🚫 No telemetry or analytics
* 📦 User-controlled data retention
* 🛡️ Minimal permissions

---

## Project Documentation

| Document                                     | Purpose                                      |
| -------------------------------------------- | -------------------------------------------- |
| [[PRD](https://chatgpt.com/blob/main/prd.md)](../blob/main/prd.md)                   | Product requirements and acceptance criteria |
| [[Architecture](https://chatgpt.com/blob/main/architecture.md)](../blob/main/architecture.md) | Technical architecture and data flow         |
| [[Design](https://chatgpt.com/blob/main/design.md)](../blob/main/design.md)             | UI/UX and design specifications              |
| [[Rules](https://chatgpt.com/blob/main/rules.md)](../blob/main/rules.md)               | Engineering rules and coding standards       |
| [[Phases](https://chatgpt.com/blob/main/phases.md)](../blob/main/phases.md)             | Development roadmap and milestones           |
| **Wiki / SOP**                               | Development and project operating procedures |

---

## Technology

* React 18
* TypeScript
* Chrome Extension Manifest V3
* Vite
* Tailwind CSS
* IndexedDB
* MediaRecorder API
* Web Audio API
* jsPDF
* DOCX
* Vitest

---

## Application Architecture

```text
Google Meet
     │
     ▼
Content Script
     │
     │ Captions
     ▼
Service Worker
     │
     ├──────────────► Offscreen Document
     │                       │
     │                       ▼
     │                  MediaRecorder
     │                       │
     ▼                       ▼
Transcript             IndexedDB
     │                       │
     └───────────┬───────────┘
                 ▼
            React Popup
                 │
        ┌────────┼────────┐
        ▼        ▼        ▼
       PDF      DOCX      TXT
                          │
                         WebM
```

---

## Development Lifecycle

```text
Requirement
     ↓
GitHub Issue
     ↓
Planning
     ↓
Development
     ↓
Pull Request
     ↓
Code Review
     ↓
Testing
     ↓
Merge
     ↓
Release
     ↓
Verification
```

---

## Important Links

* Repository: MyTranscript
* Issues: Project Issues
* Releases: Project Releases
* Project Board: GitHub Projects

---

## Definition of Done

A feature is considered complete only when:

* Implementation is completed
* Acceptance criteria are satisfied
* Tests are completed
* Code review is completed
* No critical regression exists
* Required documentation is updated
* PR is merged
* Feature is verified in the target environment