# brendan-plugins

Brendan Ejike's personal Claude plugin marketplace. Add it once, then install either plugin.

| Plugin | What it does | Where its files come from |
|---|---|---|
| `video-use` | Edit raw footage by chatting: transcribe, cut, grade, subtitles, overlays | Skill and helpers from [browser-use/video-use](https://github.com/browser-use/video-use) at commit `43cfc56` (8 Oct 2026, MIT), copied into `plugins/video-use/` |
| `agent-reach` | Read-only search and reading for X, Reddit, YouTube, Bilibili, Xiaohongshu, GitHub, V2EX, Xueqiu, LinkedIn/Boss jobs and more, through one CLI | English skill text from [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) v1.6.2 (MIT), copied into `plugins/agent-reach/` |
| `watermarks-remover` | Find and remove AI provenance marks (invisible Unicode, text watermarks, C2PA/EXIF/XMP) | Upstream [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) v0.7.0, pinned to commit `43f0c34` (11 Dec 2026) |
| `watch` | Watch a video from a URL or a local file: frames plus transcript, or Gemini | Upstream [bradautomates/claude-video](https://github.com/bradautomates/claude-video) v0.3.2, pinned to commit `03ceb42` (25 Sep 2026) |

**If you already installed any of these some other way** (from its own marketplace, or as a saved
skill), remove that copy first. Otherwise Claude loads two copies of the same skill.

## Add the marketplace

**Claude desktop app (Code / Cowork):** open **Plugins** in the sidebar (or **Customize → Plugins** on
the older layout). Choose **Add → Add marketplace** (some builds say **Add from a repository**), enter
`definitelyme/brendan-plugins`, and sync. Then install the plugins you want.

**Claude Code CLI:**
```bash
claude plugin marketplace add definitelyme/brendan-plugins
claude plugin install video-use@brendan-plugins   # same for agent-reach, watermarks-remover, watch
```

---

## video-use

**Why it's copied here.** Upstream has no plugin manifest, and upstream closed PR #66, which would
have added one. Its main `SKILL.md` is at the top level, with a second skill nested inside it. Claude
web and desktop don't document how they handle that layout, so this copy uses the standard plugin
layout instead (`plugins/video-use/skills/video-use/`). One upstream change was needed:
claude.ai rejects a nested `SKILL.md`, so the bundled manim guide is renamed `skills/manim-video/GUIDE.md`,
and the two lines in `SKILL.md` that point to it are updated. As a result, Manim is read on demand
rather than offered as a separate skill.

**Mac setup:**
- `brew install ffmpeg uv` (add `yt-dlp` if you want to pull footage from URLs).
- Put `{"env": {"ELEVENLABS_API_KEY": "sk_..."}}` in `~/.claude/settings.json`.
- Don't keep the key in a `.env` inside the plugin folder. That folder is replaced on every update.

**Update:** copy the new upstream files (`SKILL.md`, `helpers/`, `skills/manim-video/`) into
`plugins/video-use/skills/video-use/`. Redo the `GUIDE.md` rename, push, then click **Update** on the
marketplace.

---

## agent-reach

**Why it's copied rather than pointed at.** Upstream's skill lives at `agent_reach/skill/` as a
template. The default file is in Chinese and has `{{VERSION}}` / `{{CHANNEL_TABLE}}` placeholders,
which the CLI fills when it installs the skill. This copy makes three changes:
- It uses the English template (`SKILL_en.md`).
- It fills the placeholders. The version is `1.6.2`, and the channel table comes from upstream's README.
- It adds a "Prerequisite" section with the pinned CLI install command.

The `references/` files are upstream's originals, in Chinese. Claude reads them fine.

**The plugin is only the instructions.** The `agent-reach` CLI must be installed on the machine. Claude
offers to do this the first time, or you can run it yourself:
```bash
brew install uv
uv tool install https://github.com/Panniantong/Agent-Reach/releases/download/v1.6.2/agent-reach.zip
agent-reach setup
agent-reach skill unlink ~/.claude/skills   # setup also links its own copy for Claude Code; remove it so you don't load two
```
Don't `pip install agent-reach`. The PyPI package with that name is a different project.

**Things to know before you use it:**
- Channels that need a login use a dedicated browser. They can copy one site's login from your Chrome
  (through the OpenCLI extension), and that's usually your main account. Platforms may restrict accounts
  used for automation, so upstream recommends a secondary account.
- The `web` channel sends the URLs and queries you look up to Jina Reader (`r.jina.ai`) and Exa
  (`mcp.exa.ai`).
- Transcription needs a Groq or OpenAI key. Enter it in your own terminal with
  `agent-reach configure groq-key`, not in chat.

**Update agent-reach:**
1. Bump the release in the install command and run `agent-reach update`.
2. Refresh `plugins/agent-reach/skills/agent-reach/` from that release's `SKILL_en.md` and `references/`.
3. Set `version` in `plugins/agent-reach/.claude-plugin/plugin.json`, push, and click **Update** in the app.

---

## watermarks-remover

It comes with two skills and a hook:
- **`clean-user-facing-text`** runs on its own and only needs Python 3.10+. It checks text for
  hidden Unicode and rewrites prose while keeping facts, code and required disclosures as they are.
- **`remove-ai-marks`** does the actual cleaning by calling the repo's own service at
  `http://127.0.0.1:8765`. You have to start that service yourself (`docker compose up -d` or
  `make serve` in a clone of the repo). If it isn't running, the skill stops and changes nothing.
- **The hook runs after every file Claude writes or edits.** By default (`hook_mode = check`) it only
  reports marks and leaves the file alone. `clean` removes them in place, so switch to it only on
  purpose. The hook needs `node` and Python 3.10+. To change the setting, run
  `/plugin configure watermarks-remover@brendan-plugins`.

**Update:** change `sha` in the `watermarks-remover` entry, push, then click **Update**.

---

## watch (claude-video)

**Mac setup:** `brew install ffmpeg yt-dlp`. The first time you run `/watch`, it runs `setup.py` and
asks which engine to use:
- **`local`** uses frames plus captions. If a video has no captions, it falls back to WhisperX on
  your Mac, or to Groq or OpenAI with your key.
- **`gemini`** (needs a free `GEMINI_API_KEY`) lets Gemini watch the whole video. YouTube links are sent
  to Google, and local files are uploaded to Google, then deleted after the answer.

A session-start hook only checks the setup. If something is missing, it prints a one-line reminder.

**Update:** change `sha` in the `watch` entry, push, then click **Update**.
