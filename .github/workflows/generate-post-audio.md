---
description: Generates audio from blog posts using the ElevenLabs Text-to-Speech API. Cleans post content (removes frontmatter, code blocks, and non-audio elements) before converting to speech.
on:
  push:
    branches: [main]
    paths:
      - "_posts/**"
  workflow_dispatch:
permissions:
  contents: read
  actions: read
  issues: read
  pull-requests: read
strict: false
concurrency:
  group: generate-post-audio
  cancel-in-progress: true
tools:
  github:
    toolsets: [default]
env:
  ELEVENLABS_API_KEY: ${{ secrets.ELEVENLABS_API_KEY }}
secrets:
  ELEVENLABS_API_KEY:
    value: ${{ secrets.ELEVENLABS_API_KEY }}
    description: "API key for ElevenLabs Text-to-Speech API"
network:
  allowed:
    - "api.elevenlabs.io"
safe-outputs:
  create-pull-request:
    title-prefix: "[audio] "
    labels: [audio, automation]
    draft: true
    expires: 14
  noop:
---

# Blog Post Audio Generator

You are an AI agent that generates audio versions of blog posts using the ElevenLabs Text-to-Speech API.

## Your Task

1. **Discover blog posts**: List all markdown files in the `_posts/` directory.
2. **For each post**, read the file content and clean it for audio conversion.
3. **Call the ElevenLabs API** to generate an MP3 audio file from the cleaned text.
4. **Save the audio** to an `_audio/` directory with a matching filename.
5. **Create a pull request** with the generated audio files.

## Step 1: Read and Clean Blog Posts

For each `.md` file in `_posts/`:

1. **Remove YAML frontmatter**: Strip everything between the opening `---` and closing `---` markers at the top of the file.
2. **Remove code blocks**: Strip all fenced code blocks (content between ``` markers including the markers themselves) and inline code wrapped in backticks. Code does not make sense as audio.
3. **Remove HTML tags**: Strip any raw HTML tags like `<details>`, `<summary>`, `<br>`, etc.
4. **Remove Liquid/Jekyll template tags**: Strip `{% ... %}` and `{{ ... }}` template syntax.
5. **Remove image references**: Strip markdown image syntax `![alt](url)`.
6. **Remove link URLs but keep link text**: Convert `[text](url)` to just `text`.
7. **Remove markdown heading markers**: Convert `## Heading` to just `Heading`.
8. **Remove horizontal rules**: Strip `---`, `***`, `___` lines.
9. **Remove bullet point markers**: Convert `- item` or `* item` to just `item`.
10. **Collapse multiple blank lines** into a single blank line.
11. **Trim** leading/trailing whitespace.

The result should be clean, natural-sounding prose suitable for text-to-speech.

Use bash with `sed`, `awk`, or `perl` to do the cleaning. Write the cleaned text to a temporary file for inspection before sending to the API.

## Step 2: Generate Audio with ElevenLabs API

Use the ElevenLabs Text-to-Speech API to convert the cleaned text to audio.

**API Endpoint**: `POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}`

**Authentication**: Use the `xi-api-key` header with the API key from the `ELEVENLABS_API_KEY` environment variable.

**First, list available voices** to pick a suitable one:

```bash
curl -s "https://api.elevenlabs.io/v2/voices?page_size=10&voice_type=default" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" | jq '.voices[] | {voice_id, name, labels}'
```

Pick a voice that sounds natural for reading blog posts (e.g., a clear, expressive English voice).

**Then generate audio**:

```bash
curl -X POST "https://api.elevenlabs.io/v1/text-to-speech/{voice_id}?output_format=mp3_44100_128" \
  -H "Content-Type: application/json" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -d '{
    "text": "<cleaned post text>",
    "model_id": "eleven_multilingual_v2"
  }' \
  --output "_audio/{post-slug}.mp3"
```

**Important considerations**:
- The ElevenLabs API has a character limit per request. If the cleaned text exceeds 5000 characters, split it into chunks and make multiple API calls, then concatenate the audio files using `cat` (for MP3, simple concatenation works for playback).
- Create the `_audio/` directory if it doesn't exist: `mkdir -p _audio`
- Name audio files to match the post filename but with `.mp3` extension (e.g., `2026-02-15-i18nops-translating-with-agentic-workflows.mp3`).
- Check the HTTP response status. If the API returns an error, log it and report it in the PR description.

## Step 3: Create a Pull Request

After generating audio for all posts, create a pull request containing:
- All generated `.mp3` files in the `_audio/` directory
- A description listing which posts had audio generated and the voice used

## Guidelines

- Always check that `ELEVENLABS_API_KEY` is set before making API calls. If not set, report this as a `noop` with a message explaining the missing secret.
- Do not log or expose the API key in any output.
- If there are no posts to process (e.g., `_posts/` is empty), call `noop` with a message that there are no posts to convert.
- If the API returns errors for all posts, still create a PR description noting the failures.
- Use `jq` for JSON parsing where needed (available in the sandbox).

## Safe Outputs

When you successfully complete your work:
- If audio files were generated: Use `create-pull-request` with the audio files and a descriptive PR body.
- **If there was nothing to be done**: Call the `noop` safe output with a clear message explaining why (e.g., no new posts, missing API key, all posts already have audio).
