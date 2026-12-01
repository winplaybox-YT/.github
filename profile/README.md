<div align="center">

# Winplaybox Studio

**Automated short-video channels: written, voiced, rendered, checked and published by code.**

Hindi and multilingual Shorts for YouTube, Instagram and Facebook: mythology, puzzles, fables, devotional and mystery.

[![Ecosystem progress](https://img.shields.io/badge/ecosystem-progress-6f42c1?style=for-the-badge)](https://github.com/winplaybox-YT/ecosystem-hub/blob/main/progress.json)
[![Plan](https://img.shields.io/badge/build-plan-0969da?style=for-the-badge)](https://github.com/winplaybox-YT/ecosystem-hub/blob/main/docs/PLAN.md)
[![New channel](https://img.shields.io/badge/new%20channel-template-2ea043?style=for-the-badge)](https://github.com/winplaybox-YT/channel-template)

</div>

---

## How a video is made

Every channel follows the same path. A channel only goes live after it passes every gate.

```mermaid
flowchart LR
  subgraph S["1 · Shared code"]
    vcore["video-core<br/>render · voice · QA"]
    styles["style-*<br/>visual styles"]
    act["video-actions<br/>secure CI runner"]
  end
  subgraph C["2 · One repo per channel"]
    tpl["channel-template"] --> ch["channel-&lt;name&gt;"]
  end
  subgraph G["3 · Gates"]
    g1["Voice"] --> g2["Frame parity"] --> g3["7-day dry run"] --> g4["Shared ledger"] --> g5["Upload + switch"]
  end
  subgraph P["4 · Publish"]
    yt["YouTube"]; ig["Instagram"]; fb["Facebook"]
  end
  subgraph W["5 · Watch"]
    ci["Creator Intelligence<br/>audits · pipelines · buffer"]
  end
  vcore --> ch; styles --> ch; act --> ch
  ch --> g1
  g5 --> yt & ig & fb
  yt & ig & fb --> ci
```

## Quality rules

- **Fail closed:** a missing script, cast, voice line or broken frame stops the post. Nothing half-finished is uploaded.
- **Script-driven casts:** each episode uses the characters its script names, with the same name in every language.
- **Published posts never change:** new episodes are always added at the end.
- **Days written ahead:** every channel tracks how many days of posts are ready, and CI fails when that falls too low.
- **Secure by default:** secrets are used only on scheduled or manual runs, never on pull requests.

## Repositories

| Repository | What it does |
|---|---|
| [ecosystem-hub](https://github.com/winplaybox-YT/ecosystem-hub) | Plan, channel registry, progress, daily security and config audits |
| [channel-template](https://github.com/winplaybox-YT/channel-template) | Starting point for every channel: `channel.json`, posts, schedule, dry-run publish |
| [channel-chakra-puzzle](https://github.com/winplaybox-YT/channel-chakra-puzzle) | First channel on the new path (pilot) |
| [video-actions](https://github.com/winplaybox-YT/video-actions) | Public GitHub Actions that run the private engine safely |
| [daily-devotional-shorts](https://github.com/winplaybox-YT/daily-devotional-shorts) | Pavitra Panchang daily devotional Shorts |
| `video-core`, `style-*` | Private: shared engine and visual styles |

## Channels

| Theme | Channels |
|---|---|
| Mythology and stories | EpicBharatSaga · Dharm Sankat · Kaun Hoon Main (Digital Immortals) |
| Puzzles and games | Chakra Puzzle · Dimaag Lock · Kaali Peeli Chase · Jasoos Bhai |
| Fables, 11 languages | MindNest Tales |
| Devotional | Pavitra Panchang 365 |
| Mystery and more | Indian Horror Tapes · AllTrainReels · Unpaper |

<div align="center"><sub>Built with Remotion, FFmpeg, WhisperX, librosa and three.quarks · managed from Creator Intelligence</sub></div>
