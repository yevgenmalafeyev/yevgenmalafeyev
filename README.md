# Yevgen Malafeyev

Fractional CTO and AI architect. Founder and CEO of [SMISS](https://smissltd.com) since 2006. From Kharkiv, based in Lisbon.

I stopped writing code by hand for a living in 2010 and started again in 2025, with Claude Code. Everything below is built that way: I decide what to build and where the boundaries are, the agent types, I read what goes to production. Each tool exists because I needed it myself; the ones still in daily use say so.

## Public projects

| Project | What it is | For whom | In use since | Licence |
|---|---|---|---|---|
| [cbot](https://github.com/yevgenmalafeyev/cbot) | Self-hosted AI assistants on Claude Code, with Telegram or Google Chat as the interface. Each assistant gets its own Linux desktop with a real Chrome, mail and schedules, and works like a person: looks, clicks, types. The part I spent longest on is what an assistant may do without asking. | Anyone who wants an always-on assistant they fully control, on their own server and their own Claude subscription | Oct 2026, daily | MIT |
| [mRecorder](https://github.com/yevgenmalafeyev/mrecorder) | Menu-bar screen recorder for macOS 15+: screens or a window, system audio (both sides of a Zoom or Meet call) plus mic as mixed and separate tracks, camera bubble, pause, crash-safe fragments; optional local subtitles (mlx-whisper) and a Claude-written summary and file name. | People who record calls and demos and want the files on their own Mac | Nov 2026, daily, v1.1.0 | MIT |
| [mTranslate](https://github.com/yevgenmalafeyev/mtranslate) | macOS menu-bar translator: double Cmd-C on any selected text opens translations per language and clickable word cards (part of speech, IPA, forms, examples), with history in SQLite. Intelligence rented from the Claude CLI, nothing else installed. Signed and notarized DMG, v0.2.0. | Anyone learning a language on a Mac | Nov 2026, daily | MIT |
| [telegram-cleaner](https://github.com/yevgenmalafeyev/telegram-cleaner) | Command-line tool that cleans up your own Telegram history: deletes your old messages and leaves inactive groups. | Anyone who wants a quieter Telegram | Jul 2025, ran once and the job was done | see repo |
| [saunashare](https://github.com/yevgenmalafeyev/saunashare) | PWA that shares the cost of sauna sessions between the admin and the people who come. Built for my friends, used by them. | Small groups that split a recurring cost | Jan 2026 | see repo |

## How I build

- One need, one tool, one day where possible. If it survives a month of my own use, it gets a README; if not, it is deleted.
- Before building, twenty minutes of looking for an open-source alternative to use or fork. Licence first, maintenance second, stars last.
- The intelligence lives in a CLI I already pay for; the tool is a thin native shell around it.

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/yevgenmalafeyev) · [SMISS](https://smissltd.com) · [Book a free 30-minute evaluation call](https://calendly.com/yevgen-malafeyev-smissltd/30min)
