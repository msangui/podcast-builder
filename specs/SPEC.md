# SPEC.md — Circuit Breakers

Single source of truth for what to build.

## Problem
Internal technical leaders are overwhelmed by AI and agentic engineering news scattered across newsletters, blogs, social feeds, and releases. The organization needs a daily, reliable, high signal briefing that compresses reading time and strengthens shared narratives, without sacrificing credibility or cost control.

## Goals
- Deliver a daily (Mon–Fri) episode ready before 07:30 ET.
- Generate native EN and ES versions (not translations).
- Provide Mission Control for full agent configurability.
- Reliability > Completion > Cost.

## Non Goals
- No public distribution in v1.
- No mobile native app in v1.
- No personalized mutation of core content.

## Personas
Admin (Mission Control operator)
Internal Listener (invite-only leadership)

## Functional Requirements
- Core segment 14–18 minutes dynamic.
- 8–15 headlines with source references.
- Intro banter <= 7 seconds, hosts greet each other.
- Industry chunks configurable by admin.
- Newsletter HTML with timestamps + links.
- EN and ES script, transcript, audio generation.
- Safe mode + fallback publish before SLA.

## Non Functional Requirements
Reliability:
- Publish before 07:30 ET Mon–Fri.
Latency:
- End-to-end pipeline < 30 minutes typical.
Security:
- Google SSO invite-only.
- Tool allowlists enforced.
Cost:
- Daily cap enforced with degradation logic.

## Key Entities
User, Invite, Episode, EpisodeAsset, Headline, Source, WorkflowRun,
AgentConfig, ToolConfig, MemoryEntry, CostRecord.

## Integrations
Temporal, LLM Gateway, Serper, RSS, ElevenLabs, Object Storage, Google SSO.

## Out of Scope
Public release, native mobile, advanced ML personalization.

## Open Questions
Cloud default (AWS/Azure), budget cap, voice IDs, seed source list.
