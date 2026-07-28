# Bonsai

A multimodal note-taking system that captures what you hear *and* what you see during lectures, presentations, and meetings, then generates structured notes that link spoken explanation to the visual moment it belongs to.

## The problem

Audio-based note-taking tools (Otter, Google Recorder, speech-to-text) capture what was said. They don't capture what was on the whiteboard, what changed on the slide, or what diagram was being explained at that exact moment. That visual context is lost the second the presentation ends.

## What Bonsai does

Given a video input (lecture recording, screen share, or eventually first-person wearable capture), Bonsai:

1. Transcribes the spoken audio
2. Detects key visual change events (slide transitions, new whiteboard content, on-screen changes)
3. Pairs each visual event with the concurrent spoken explanation
4. Outputs structured notes: topic, summary, and the relevant visual snapshot, timestamped

Not a transcript with screenshots bolted on. The visual and spoken content are linked at the moment they happened together.

## MVP scope (v1)

- Input: standard video file (lecture recording, screen share, phone camera)
- Transcription: Whisper or similar
- Visual change detection: frame-diffing / scene-change detection to flag new slides or whiteboard content
- Alignment: match each detected visual event to the transcript segment spoken concurrently
- Output: structured notes (topic, summary, snapshot, timestamp) rendered in a simple UI

No glasses integration in v1. Wearable capture (Meta Ray-Bans via their Wearables Device Access Toolkit) is a stated future direction, not a dependency, the core pipeline works identically regardless of camera source.

## Why this scope, not broader

The differentiator isn't "AI notes from a camera", that space has real, funded competition (Based Hardware's `omi`, Otter's slide-sync feature). The differentiator is the alignment mechanism itself: linking visual *events* to spoken content at the moment of change, rather than a continuous transcript with occasional images. Narrowed on purpose, this is intentionally not pitched as a general-purpose AI assistant.

## Stack (proposed)

- Transcription: Whisper API or local model
- Frame extraction / scene-change detection: OpenCV
- Alignment logic: custom, timestamp-based matching between transcript segments and detected visual events
- Note generation: LLM summarization pass over each aligned (transcript, frame) pair
- Frontend: simple note viewer, summary + snapshot side by side

## What's next (post-MVP)

- Wearable capture via Meta's developer toolkit, once v1's alignment pipeline is proven on standard video
- Filtering logic for what counts as a "meaningful" visual change vs. noise (camera shake, irrelevant background motion)
- Export to Notion/Obsidian/standard note formats

## Status

Early scoping. Not yet started.
