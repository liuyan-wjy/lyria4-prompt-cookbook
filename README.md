# Lyria 4 Prompt Cookbook & Multi-Turn Interactions Reference

A practical open-source reference of tested prompt structures, `[Verse]`/`[Chorus]` section tags, BPM/key formatting, and `v1beta/interactions` multi-turn editing patterns for Google DeepMind's official **`lyria-4`** music generation model (Gemini API, Paid Tier only).

> Want to audition real 48 kHz Turn 1 → Turn 2 `chunk_mask` splices or generate songs in your browser without setting up Google Cloud billing or async polling workers? Try **[Lyria 4 Music Studio](https://lyria4music.com/)** (includes 5 free starter credits for new Google logins and pay-as-you-go credit packs on [Pricing](https://lyria4music.com/pricing)).

---

## 1. Official `v1beta/interactions` REST Quickstart

`lyria-4` is available on the Paid Tier only and is served on `v1beta`. Google's REST examples send the `Api-Revision: 2026-05-20` header. Pricing is $0.10 per request, including each edit turn; blocked requests are not billed ([official music generation docs](https://aistudio.google.com/docs/music-generation), [pricing](https://aistudio.google.com/docs/pricing)):

```bash
curl -X POST "https://generativelanguage.googleapis.com/v1beta/interactions" \
  -H "Content-Type: application/json" \
  -H "Api-Revision: 2026-05-20" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -d '{
    "model": "lyria-4",
    "input": "Warm indie electronic anthem at 114 BPM in A minor with analog polysynth arpeggios, Fender Rhodes chords, punchy live drums, and expressive female vocals.",
    "response_format": { "type": "audio", "mime_type": "audio/wav" }
  }'
```

Read the base64 audio from the `model_output` step in `steps[]` (default: 48 kHz stereo 192 kbps MP3; with the `response_format` above: 48 kHz stereo 16-bit PCM WAV). The server also keeps a labeled song plan that carries across edit turns.

### Multi-Turn Localized Editing (`previous_interaction_id`)

Stored `lyria-4` interactions (`store` defaults to `true`) follow the standard Paid Tier **55-day** retention window. If Turn 1 used audio uploaded through the Files API, follow-up turns fail once that file expires (48 hours). To edit a single section without regenerating the rest of the track, pass `previous_interaction_id` plus a targeted producer directive:

```json
{
  "model": "lyria-4",
  "previous_interaction_id": "<turn_1_interaction_id>",
  "input": "Keep the intro, verse, vocal performance, and outro identical, but replace the synth lead during the chorus (0:24-0:41) with an expressive overdrive electric guitar solo."
}
```

---

## 2. Five-Layer Prompt Anatomy

| Layer | Purpose | Example |
| :--- | :--- | :--- |
| **Genre & Era** | Locks harmonic & mix aesthetic | `1980s nocturnal synth-pop with modern crisp pop mix` |
| **Instrumentation** | Names 2–4 specific acoustic/synth timbres | `Juno pad, gated snare, slap bass, chorused guitar` |
| **Tempo & Key** | Eliminates timing drift | `112 BPM in F minor, driving 16th-note pulse` |
| **Vocal / Lyrics** | Sets voice timbre or forces instrumental | `warm alto vocal, [Verse] close-mic, [Chorus] wide harmony` |
| **Dynamic Arc** | Guides tension & mix width | `sparse 8-bar intro swelling into widescreen final chorus` |

---

## 3. Tested Copy-Paste Prompt Templates

### Midnight Synthwave (Vocal · 112 BPM · F minor)
```text
Atmospheric 1980s nocturnal synth-pop at 112 BPM in F minor. Lush analog polysynth chords, warm sub bass, punchy gated reverb snare, clean chorused rhythm guitar. Smooth breathy male tenor vocals. [Verse 1] understated over pulsing bass. [Chorus] wide soaring hook with shimmering synth octaves.
```

### Lo-Fi Rhodes Study Beat (Instrumental · 82 BPM · C major)
```text
Warm instrumental lo-fi jazz-hop beat at 82 BPM in C major. Dusty Fender Rhodes chords, gentle vinyl crackle, swung brushed boom-bap drums, round upright bass, mellow jazz guitar countermelody in the second half. Purely instrumental, zero vocals.
```

### Orchestral Hybrid Film Cue (Instrumental · 96 BPM · D minor)
```text
Widescreen orchestral trailer cue at 96 BPM in D minor. Opens with sparse solo cello ostinato and deep sub-bass pulse, builds with brass swells, taiko drums, and soaring legato strings to a heroic climax at 1:40, resolving to a quiet solo piano outro.
```

### Modern Indie Folk Acoustic (Vocal · 94 BPM · G major)
```text
Intimate acoustic indie folk track at 94 BPM in G major. Close-mic fingerpicked steel-string guitar, soft brushed snare, warm upright bass, delicate mandolin countermelody entering at the second chorus. Natural warm female alto vocals.
```

### Multi-Turn Spot Edit Directives
- **Stem swap:** `Keep chords, melody, and vocals identical, but replace the electronic kick and snare with live acoustic studio drums.`
- **Bridge breakdown:** `Remove all drums between 1:15 and 1:40 so only warm Rhodes piano and bass carry the bridge, then re-enter cleanly on the final chorus.`
- **Vocal translation:** `Translate the lead vocals into Spanish while preserving the original vocal timbre, melody, tempo, and full instrumental backing.`

---

## 4. Safety Filter Checklist (`prohibited_content`)

- **Never name copyrighted artists or bands** — describe production eras, synth families, and vocal timbres instead.
- **Instrumental-only reference audio** — one WAV or MP3 per call, 3 s to ~5 min (307 s), with no singing, speech, or humming; otherwise the request fails with HTTP 400 `prohibited_content`.
- **Provenance** — all `lyria-4` outputs embed Google SynthID audio watermarks and C2PA metadata.

---

## Online Zero-Code Console

If you prefer an interactive browser mastering desk with visual `chunk_mask` COPY/EDIT waveform timelines, 1-click section splicing, and 48 kHz MP3/WAV exports on desktop or mobile, visit **[lyria4music.com](https://lyria4music.com/)**.

## License

MIT
