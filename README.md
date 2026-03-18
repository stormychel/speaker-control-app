# Speaker Control App (Placeholder Name)

> Granular volume control for HomePods & AirPlay speakers — because Apple's built-in controls are embarrassingly imprecise.

---

## Name Candidates

| Name | Vibe |
|------|------|
| **SoundDial** | Physical, tactile — like turning a real knob |
| **GainPod** | Technical + HomePod wordplay |
| **Knobby** | Fun, playful, memorable |
| **VelvetVolume** | Smooth, premium feel |
| **SoundStep** | Precise, incremental control |
| **HushPod** | Quiet control, HomePod reference |
| **DeciPod** | Decibel + Pod |
| **PodKnob** | Direct, obvious |
| **AudioReign** | Taking control back from Apple |
| **TuneDeck** | Dashboard/control surface feel |
| **SilkSound** | Smooth, refined |
| **MuteStep** | Precise stepping through volume levels |

---

## The Problem

Apple's volume control for HomePods and AirPlay speakers is frustratingly bad:

- **Too coarse** — volume jumps are huge, especially at low levels. Going from "barely audible" to "too loud" is one tick apart
- **No haptic feedback** — adjusting volume feels disconnected, no tactile confirmation
- **No presets** — every time you want "quiet morning coffee" or "dinner party" volume, you're manually guessing
- **Multi-speaker is painful** — adjusting volume across grouped speakers is clunky
- **No quick access** — buried in Control Center or Home app, too many taps

## The Solution

A native Apple app (iOS + macOS) that gives you **real control** over your speakers.

---

## Core Features

### 1. Precision Volume Control
- **1% increment slider** with optional 0.5% fine-tuning mode
- **Logarithmic curve** that matches human hearing — more steps at low volumes where it matters
- Large, thumb-friendly dial UI (not a tiny slider)
- Digital readout showing exact percentage
- Long-press on system volume buttons to activate fine mode (iOS)

### 2. Haptic Feedback
- Subtle tick on each volume step (CoreHaptics)
- Stronger detent feel at preset levels (like notches on a physical knob)
- Different haptic pattern when hitting min/max
- Haptic confirmation when a preset is applied
- Customizable haptic intensity

### 3. Volume Presets
- **Save named presets** with per-speaker volume levels (e.g., "Morning" = kitchen 25%, bedroom 15%)
- **Quick-apply** from widget, menu bar (macOS), or Shortcuts
- **Scheduled presets** — automatically switch at certain times (quiet hours, wake-up)
- **Preset sharing** — export/import between devices or share with household
- Built-in starter presets: Silent, Whisper, Background, Comfortable, Loud, Max

### 4. Multi-Speaker Dashboard
- See all HomePods + AirPlay speakers in one view
- Individual volume per speaker
- Group control with relative offset (raise all by 10%, keep balance)
- Visual indicator of which speakers are active/playing
- Quick mute per speaker or group

### 5. Quick Access
- **iOS Widget** — small (single speaker dial), medium (presets grid), large (full dashboard)
- **macOS Menu Bar** — click for quick slider, right-click for presets
- **Apple Watch** — Digital Crown for fine volume, presets on tap
- **Siri Shortcuts** — "Set speakers to dinner mode"
- **Control Center integration** (if APIs allow)
- **Live Activity** — persistent volume control on lock screen while playing

---

## Technical Architecture

### Platform & Stack
- **Swift 6 + SwiftUI**
- iOS 17+ / macOS 14+ / watchOS 10+
- Minimum deployment targets chosen for latest HomeKit + MediaPlayer APIs

### Key Frameworks
| Framework | Purpose |
|-----------|---------|
| **HomeKit (HMHome)** | Discover & control HomePods, smart speakers |
| **MediaPlayer** | AirPlay route discovery, volume control |
| **AVFoundation / AVRouteDetector** | Audio route detection |
| **CoreHaptics** | Custom haptic feedback patterns |
| **WidgetKit** | Home screen & lock screen widgets |
| **AppIntents** | Siri Shortcuts + Shortcuts app integration |
| **ActivityKit** | Live Activities on lock screen |
| **SwiftData** | Persist presets, settings, speaker configs |
| **CloudKit** | Sync presets across devices |

### Architecture Pattern
- **MVVM** with SwiftUI
- `SpeakerManager` — singleton service discovering and managing all speakers
- `VolumeEngine` — handles logarithmic scaling, haptic triggers, rate limiting
- `PresetStore` — SwiftData-backed preset management with CloudKit sync
- `HapticEngine` — wrapper around CoreHaptics with predefined patterns

### Key Technical Challenges
1. **HomeKit volume granularity** — HomeKit may quantize volume to integer percentages. Need to test actual resolution on HomePod hardware and potentially use interpolation/smoothing
2. **AirPlay latency** — volume changes over AirPlay have inherent delay. UI should feel instant (optimistic updates) while actual speaker catches up
3. **Background execution** — scheduled presets need reliable background triggers (BGTaskScheduler + push notifications as backup)
4. **Rate limiting** — rapid volume changes must be debounced to avoid flooding the network/speaker

---

## UI Concept

### iOS Main Screen
```
┌─────────────────────────┐
│  ☰  SoundDial    ⚙️     │
├─────────────────────────┤
│                         │
│    ┌───────────────┐    │
│    │               │    │
│    │   ◉ 42%       │    │  ← Large circular dial
│    │               │    │     Rotate gesture to adjust
│    └───────────────┘    │
│                         │
│  Kitchen HomePod    ▼   │  ← Speaker selector
│                         │
├─────────────────────────┤
│  PRESETS                │
│  ┌──────┐ ┌──────┐     │
│  │☀️ AM  │ │🌙 PM │ ... │  ← Scrollable preset chips
│  └──────┘ └──────┘     │
├─────────────────────────┤
│  ALL SPEAKERS           │
│  🔊 Kitchen    ━━━● 42% │
│  🔊 Bedroom    ━━● 30%  │
│  🔊 Office     ━● 15%   │
│  🔈 Living     ○  0%    │
└─────────────────────────┘
```

### macOS Menu Bar
```
┌──────────────────────┐
│ 🔊 42%               │
├──────────────────────┤
│ Kitchen    [━━━━●──] │
│ Bedroom    [━━●────] │
│ Office     [━●─────] │
├──────────────────────┤
│ ● Morning            │
│ ○ Dinner Party       │
│ ○ Movie Night        │
├──────────────────────┤
│ Open SoundDial...    │
└──────────────────────┘
```

---

## Implementation Plan

### Phase 1 — MVP (v0.1)
- [ ] iOS app with single-speaker volume dial
- [ ] HomeKit integration — discover HomePods
- [ ] Precision slider with 1% steps
- [ ] Basic haptic feedback on volume change
- [ ] 3 hardcoded presets (Low / Medium / High)

### Phase 2 — Presets & Multi-Speaker (v0.2)
- [ ] Custom preset creation (name, icon, per-speaker levels)
- [ ] Multi-speaker dashboard view
- [ ] Group volume control
- [ ] SwiftData persistence
- [ ] AirPlay speaker support (beyond just HomePods)

### Phase 3 — Widgets & Quick Access (v0.3)
- [ ] iOS widgets (small, medium, large)
- [ ] Siri Shortcuts / AppIntents
- [ ] Lock screen Live Activity
- [ ] Scheduled presets

### Phase 4 — macOS & Watch (v0.4)
- [ ] macOS menu bar app
- [ ] watchOS app with Digital Crown control
- [ ] CloudKit sync for presets across devices

### Phase 5 — Polish & Ship (v1.0)
- [ ] Onboarding flow
- [ ] Preset sharing / export
- [ ] Accessibility audit
- [ ] App Store assets & listing
- [ ] TestFlight beta

---

## Revenue Model

Options to consider:
- **Free with tip jar** — lowest friction, relies on goodwill
- **Freemium** — free for 1 speaker + 3 presets, paid unlock for unlimited
- **One-time purchase** — $3.99–$5.99, simple and honest
- **Free** — portfolio piece / goodwill builder

---

## Open Questions

- [ ] What's the actual volume resolution HomePod supports via HomeKit? Need hardware testing
- [ ] Can we intercept/override the system volume buttons on iOS for fine mode?
- [ ] Is there a way to get "now playing" info per speaker to show in the dashboard?
- [ ] Should we support Sonos / other non-Apple speakers via their APIs?
- [ ] Final app name — see candidates above
