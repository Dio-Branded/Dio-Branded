# AI for YouTube scripting and video editing (late 2026): what Claude Code can automate vs. GUI tools, and a solo-creator workflow

Research date: 2026-12-13. Note on method: several primary pages (tubefilter.com, chatprd.ai, thariqs.github.io) could not be fetched from this research environment (network blocked), so some findings rely on search-result summaries of those pages; this is flagged where relevant. Many pricing figures come from third-party pricing trackers, not vendor pages; verify at checkout (prices also vary by region, relevant for Peru).

## Q1. What editing tasks can be fully automated with Python/ffmpeg/auto-editor/Whisper/Remotion today, and with what quality?

### Takeaway
The "mechanical" 70-80% of a talking-head/screen-recording edit (silence and filler removal, transcription, burned or sidecar captions, chapters, clip extraction to 9:16, intro/outro and lower-third overlays, loudness normalization, batch export) is reliably scriptable, and Claude Code is now widely used as the orchestrator that writes and runs these ffmpeg/Python commands. What remains weak is anything requiring judgment about the *picture* (pacing, which take is best visually, B-roll that actually matches meaning, framing of screen zooms), because the agent works from transcripts and timestamps, not from watching the video.

### Cited Findings
- Claude Code is used as an orchestrator for repetitive tasks such as subtitling, silence removal, exporting and batch processing with FFmpeg, rather than as a replacement for an NLE (non-linear editor) — [st-hakky guide](https://book.st-hakky.com/en/docs/claude-code-video-editing-automation)
- Kapwing published a free "video editing skill" for Claude Code claiming it can transcribe footage, identify cuts, organize clips, generate graphics, mix audio and render a video — [Kapwing](https://www.kapwing.com/resources/how-to-edit-videos-with-claude-code-free-ai-video-editing-skill/)
- The common pattern is transcript-based cutting: speech-to-text timestamps, Claude decides which segments to drop, FFmpeg executes; the source notes the agent works on transcripts, not on the image itself — [json2video](https://json2video.com/claude-video/claude-video-editing/)
- A documented short-form workflow (ChatPRD "How I AI") uses a TSV cut list for human timing review, then renders vertical video with captions and graphics via FFmpeg, Whisper and Python — [ChatPRD](https://www.chatprd.ai/how-i-ai/workflows/claude-code-short-form-video-editing) (summary via search; page not fetchable here)
- Motion graphics: Remotion and Hyperframes are being driven by Claude Code from natural-language prompts for animated text/subtitles — [MindStudio](https://www.mindstudio.ai/blog/claude-code-video-editing-motion-graphics); a creator post claims "automating 95% of my video editing with Claude Code" — [Skool post](https://chat.skool.com/ai-automation-society/how-im-automating-95-of-my-video-editing-with-claude-code) (anecdotal, unverified)
- Open-source MCP servers (e.g. mcp-video) expose FFmpeg operations as tools so an agent need not write raw filter graphs — [mcp-video](https://kyanitelabs.github.io/mcp-video/llms.txt); a critic notes such "skills" are only documentation unless FFmpeg is actually installed locally — [Level Up Coding](https://levelup.gitconnected.com/i-tried-turning-claude-into-a-video-editor-with-15-free-github-repos-c7937125c35e)
- A June 2026 deck titled "Claude Code video editing" exists (thariqs.github.io/cc-video-editing-deck) — [link](https://thariqs.github.io/cc-video-editing-deck/) (could not fetch; content unverified)
- No official Anthropic documentation specifically on video workflows was found — [search summary, same result set as st-hakky/kapwing above](https://www.kapwing.com/resources/how-to-edit-videos-with-claude-code-free-ai-video-editing-skill/)

**auto-editor (silence cutting)**
- `--margin` pads kept sections (default 0.2s; asymmetric values like `0.3s,1.5sec` allowed) and is the main control for pacing; `--edit audio:threshold=-19dB` (dB syntax) sets what counts as silence; older versions used `--silent-threshold`/`--frame-margin` and percentage thresholds, so flags differ between versions — [auto-editor GitHub README](https://github.com/wyattblue/auto-editor), [README 31.9.0](https://raw.githubusercontent.com/WyattBlue/auto-editor/31.9.0/README.md)
- auto-editor can preview what it would remove by inverting `--when-active cut --when-inactive nil` — [auto-editor README](https://github.com/wyattblue/auto-editor)
- Users ask how to define "silent" (threshold tuning is room/mic dependent) — [GitHub discussion #398](https://www.github.com/WyattBlue/auto-editor/discussions/398)

**Whisper / faster-whisper (transcription, captions, chapters)**
- faster-whisper large-v3 on GPU: 13 min of audio in ~52 s fp16 (~4.5 GB VRAM) or ~53 s int8 (~3 GB VRAM) — [SYSTRAN issue #1030](https://github.com/SYSTRAN/faster-whisper/issues/1030)
- On an RTX 3070 Ti, large-v3 fp16 ~1m03s, dropping to ~17s with batch size 8 (for the benchmark clip) — [DEV comparison 2026](https://dev.to/jovan_chan_9500711396d4e6/faster-whisper-vs-whispercpp-vs-whisperx-2026-o29)
- faster-whisper gives native word timestamps (`word_timestamps=True`); WhisperX adds wav2vec2 forced alignment + diarization at extra cost — [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [WhisperX PyPI](https://pypi.org/project/whisperx)
- WhisperX claims 70x realtime (large-v2, batched) — vendor figure — [WhisperX README](https://github.com/m-bain/whisperx); an independent Dutch benchmark found WhisperX slower than faster-whisper (~31 min vs ~10 min on one dataset) and using 9-13 GB vs 4-8 GB VRAM — [ASR_NL results](https://opensource-spraakherkenning-nl.github.io/ASR_NL_results/NISV/cts_nl/res_labelled.html)
- Modal's comparison frames the same trade-off: faster-whisper for throughput, WhisperX for alignment/diarization — [Modal](https://modal.com/blog/choosing-whisper-variants)

**Remotion (motion graphics in React)**
- Free license covers individuals and for-profit organizations with up to 3 people, including commercial use, with full functionality — [Remotion License FAQ](https://www.remotion.dev/docs/license/faq), [License](https://remotion.dev/docs/license)
- Company license options: "Remotion for Creators" $25/seat/month; "Automators" $0.01/render with $100/month minimum; Enterprise from $500/month; as of Nov 2026, still renders don't count as renders; license will "slightly change" in Remotion 5.0 — [Remotion pricing](https://www.remotion.dev/docs/license/pricing), [LICENSE.md](https://raw.githubusercontent.com/remotion-dev/remotion/HEAD/LICENSE.md)

### Inferences
- For a Python/data-tutorial channel, transcript-driven automation is unusually strong because the content is speech-led and screen recordings rarely need picture-based judgment. Tasks best automated end-to-end: (1) auto-editor silence pass; (2) faster-whisper transcript with word timestamps; (3) Claude-suggested removal of retakes/false starts from the transcript (human approves a cut list); (4) SRT generation + upload as YouTube captions (better than burned-in for long-form); (5) chapter timestamps from transcript; (6) Shorts candidate selection + 9:16 crop (face cam top / screen bottom stacked layout via ffmpeg) + burned-in word-level captions (ASS subtitles); (7) EBU R128 loudness normalization (`loudnorm`); (8) templated Remotion intro/lower-thirds/code-callout animations; (9) description, tags, pinned comment drafts.
- Quality limits: auto-editor at aggressive thresholds produces "jump-cut fatigue" and clips word tails — a 0.15-0.3s margin is typical; Whisper mis-hears code identifiers (`df.groupby`, library names) — a custom vocabulary/initial prompt and a find-replace pass is needed; Spanish technical terms mixed with English will need review. Zoom-ins on screen recordings (cursor-following) are not well handled by pure ffmpeg; Screen Studio-style tools or OBS + manual keyframes do it better.
- Solo creator qualifies for Remotion's free license (headcount <= 3), so Remotion cost is $0.
- With an Nvidia GPU of 6-8 GB VRAM, transcribing a 20-min video takes about 1-2 minutes with faster-whisper large-v3; on CPU only, expect several times realtime-slower — use `medium`/`turbo` or int8 on CPU (inference; CPU figures not sourced).

### Gaps
- No rigorous, independent benchmark of "agent-edited vs. human-edited" retention/quality was found; claims like "95% automated" are anecdotal.
- Could not verify Whisper large-v3 WER on Peruvian/Latin-American Spanish with code jargon.
- Could not read the thariqs deck or the ChatPRD page in full (network-blocked).

## Q2. What do creators report about Descript, CapCut, Opus Clip, Submagic, DaVinci in 2025-2026 (pricing, strengths)?

### Takeaway
For a budget creator who can code, the only GUI tool worth paying for is probably none at first: DaVinci Resolve free + scripts covers long-form; Opus Clip ($15-29/mo) and Submagic ($19-39/mo) mainly buy convenience for Shorts that Claude Code + ffmpeg can replicate. Descript is the best "edit-by-text" GUI but costs $16-35/mo with media-minute caps. CapCut is cheap and fast but has license/terms concerns.

### Cited Findings
**Descript**
- Free (~60 media minutes/mo); Hobbyist ~$16/user/mo annual ($24 monthly); Creator ~$24 annual ($35 monthly); Business ~$50 annual ($65 monthly); Enterprise custom. Media minutes and AI credits are separate allowances; plan overhauled Sept 2025, so older figures ($12/$24) are outdated — [Castmagic](https://www.castmagic.io/blog/descript-pricing), [Sonix](https://sonix.ai/resources/descript-pricing/), [shade.inc](https://shade.inc/blog/descript-pricing)

**Opus Clip**
- Free $0; Starter $15/mo (150 credits); Pro $29/mo or $14.50/mo annually (300 credits); Business custom. 1 credit = 1 minute of source video imported (a 30-min video = 30 credits). Conflicting reports on credit expiry (60 days vs 12 months) — [Castmagic](https://www.castmagic.io/blog/opus-clip-pricing), [Creatify](https://creatify.ai/blog/opusclip-pricing-plans-and-what-you-ll-actually-pay-in-2026), [eesel](https://eesel.ai/blog/opusclip-pricing)

**Submagic**
- Starter $19/mo (15 videos <= 2 min, 1080p30, no watermark); Pro $39/mo (40 videos <= 5 min); Business $69/mo (100 videos, API); up to 41% off annual (Starter ~$12/mo yearly); Magic Clips is a paid add-on (~$12-19/mo, unconfirmed) — [Toolradar (confirmed on submagic.co Nov 20, 2026)](https://toolradar.com/tools/submagic/pricing), [Hooked](https://www.hooked.so/compare/submagic-pricing), [Activepieces](https://www.activepieces.com/blog/submagic-pricing-plans-costs-and-limits-2026.md)
- Conflicts: CostBench says $19-$88/mo range — [CostBench](https://www.costbench.com/software/ai-video-editing-saas/submagic/)

**CapCut**
- Pricing conflicts and regional variation: Pixflow says new Pro is $19.99/mo or $179.99/yr, with the old price becoming "Standard"; eesel cites ~$9.99/mo for the cheaper tier; CapCut help pages say price varies by region/platform/promotion — [Pixflow](https://pixflow.net/blog/capcut-pro-price/), [eesel](https://www.eesel.ai/en/blog/capcut-pricing), [CapCut help](https://www.capcut.com/help/pricing-change)
- June 2025 terms update criticized for granting ByteDance broad perpetual, royalty-free rights over uploaded content including drafts — [VEED review](https://www.veed.io/learn/capcut-review) (competitor source; caution)
- Pro AI credits raised from 550 to 1200 in updated plan — [CapCut help (UK)](https://www.capcut.com/uk-ua/help/new-capcut-subscription-pricing)

**DaVinci Resolve**
- Resolve Studio 20 = $295 one-time (free upgrade for existing users); Yahoo reported $325 (outlier) — [Blackmagic release](https://www.blackmagicdesign.com/media/partial/release/20250404-02), [CineD](https://cined.com/davinci-resolve-20-released-with-handful-of-ai-assisted-features)
- Resolve 20 added AI IntelliScript (builds a timeline/rough cut from a written script matched to takes), AI Animated Subtitles, IntelliCut, Dialogue Matcher etc. — [Engadget](https://www.engadget.com/apps/davinci-resolve-20s-latest-ai-feature-can-create-an-entire-timeline-based-on-a-script-120009351.html), [Stark Insider](https://starkinsider.com/2025/05/davinci-resolve-20-drops-with-ai-powered-upgrades.html)
- IntelliScript reported as Studio-only; transcription/text-based editing claimed available in free version, running locally — [Blitzcut guide](https://blitzcutai.com/blog/davinci-resolve-text-based-editing) (competitor-affiliated; not confirmed against Blackmagic feature list)

**Claude Code itself (cost of the "agent editor")**
- Claude Pro $20/mo (~$17 annual); Max 5x $100/mo; Max 20x $200/mo; Claude Code included on Pro+ sharing the same usage pool; 5-hour limits doubled May 6, 2026; since June 15, 2026 headless/automated Claude Code usage draws from a separate monthly credit pool ($20 Pro / $100 Max 5x / $200 Max 20x) — [Claude support](https://support.claude.com/en/articles/11049741), [DEV cost guide](https://dev.to/nishilbhave/claude-code-cost-in-2026-honest-pro-vs-max-vs-api-guide-4fef), [Superblocks](https://www.superblocks.com/blog/claude-code-pricing) (third-party; verify on anthropic.com)

### Inferences
- Opus Clip cost for this creator: 6-8 long videos/month x ~20 min = 120-160 credits → Starter ($15) is borderline, Pro ($29) comfortable. But for tutorial content, Opus's "viral moment" selection is tuned for podcasts/talk shows; a transcript-aware Claude prompt ("pick 6 self-contained 30-50s tips with a hook in the first line") likely selects better clips for educational content, at zero marginal cost.
- Submagic's value is caption styling (animated word-highlight, emojis, auto B-roll). Animated word captions are reproducible with ASS subtitles via ffmpeg or Remotion; the cheapest path is to build one reusable caption template once.
- Recommended minimal stack (budget, Peru): DaVinci Resolve free (or Studio $295 one-time later) + OBS (free) + Python pipeline driven by Claude Pro ($20/mo). Optional month-to-month Opus Clip Starter or Submagic Starter as a benchmark during the first 1-2 months to compare against the scripted output.
- Avoid CapCut for the master workflow due to terms concerns and price instability; acceptable for quick mobile Shorts tweaks.

### Gaps
- Official vendor pricing pages were not fetched directly; local (PEN) pricing and regional discounts for Peru not found.
- No first-hand quantitative creator surveys comparing Opus Clip vs Submagic clip-selection quality found.

## Q3. Realistic weekly workflow for one person (webcam talking-head + screen recordings, Python/data tutorials), 1-2 long videos + 5-7 Shorts per week: time budget per step

### Takeaway
With an automated pipeline, a realistic budget is ~8-11 hours for one long video plus 5-7 Shorts derived from it, and ~14-18 hours/week for two long videos. Recording and the creator's own review/judgment (script accuracy, code correctness, final watch-through) remain the irreducible core; editing drops from the typical 4-8h per tutorial to ~1-2h of supervision.

### Cited Findings
- AI scripting/edit assistance is allowed for monetization as long as videos provide unique value; YouTube says use of AI for editing, production, scripting is not disqualifying — [TechRepublic](https://techrepublic.com/article/news-youtube-ai-video-monetization-rules), [eWeek](https://www.eweek.com/news/youtube-responds-to-ai-concerns/)
- DaVinci IntelliScript can assemble a rough cut by matching a written script to recorded takes — useful if recording scripted segments in multiple takes — [Engadget](https://www.engadget.com/apps/davinci-resolve-20s-latest-ai-feature-can-create-an-entire-timeline-based-on-a-script-120009351.html)
- Human-in-the-loop cut list (TSV reviewed before render) is the pattern used in published Claude Code workflows — [ChatPRD](https://www.chatprd.ai/how-i-ai/workflows/claude-code-short-form-video-editing)
- YouTube native "Test & Compare" allows up to 3 titles/thumbnails per long-form video, winner chosen by watch time, within ~2 weeks; titles added Dec 2025 — [YouTube Help](https://support.google.com/youtube/answer/16391400), [vidIQ](https://vidiq.com/es/blog/post/youtube-launches-new-thumbnail-testing-tool)
- Ask Studio gained AI thumbnail generation globally on desktop in July 2026, using transcript and past channel content; Shorts custom thumbnails launched July 2026 without A/B testing — [Uppbeat](https://uppbeat.io/blog/creator-news/youtube-studio-adds-custom-shorts-thumbnails-and-ai-thumbnail-generation), [ppc.land](https://ppc.land/youtube-to-test-up-to-3-versions-of-one-video-on-real-viewers-shorts-too/)

### Inferences (time budget — estimates, not sourced)
Per long video (15-25 min tutorial) + 3-4 derived Shorts:

| Step | Who/what | Time |
|---|---|---|
| Topic research + keyword/competitor scan (Claude + YouTube search/vidIQ free) | Claude drafts, creator selects | 30-45 min |
| Script/outline + runnable notebook (Claude drafts outline, hook options, code; creator rewrites in own voice and **runs all code**) | Mixed | 1.5-2.5 h |
| Title + 3 thumbnail concepts (Claude ideation; image via Ask Studio/Canva/Gemini, face photo shot by creator) | Mixed | 30-45 min |
| Recording: OBS separate tracks (webcam + screen + mic), section by section | Creator | 1-1.5 h (for ~20 min final) |
| Automated pass: loudnorm → auto-editor silence cut → faster-whisper → Claude cut-list of retakes/flubs → ffmpeg render; SRT, chapters, description drafted | Script (unattended 5-15 min) | 15 min creator time |
| Review cut list + polish in DaVinci (zooms on code, B-roll/callouts, Remotion intro template) | Creator | 1-2 h |
| Final watch-through at 1.5x + fix captions (code terms) | Creator | 30-40 min |
| Shorts: Claude picks 3-4 segments from transcript → ffmpeg 9:16 stacked layout + burned captions → review | Script + creator | 30-45 min total |
| Upload, Test & Compare thumbnails, schedule, pinned comment | Creator | 20-30 min |
| **Total** | | **~7-10 h per long + 3-4 Shorts** |

- Weekly: 1 long + 5-7 Shorts ≈ 9-12 h (extra 2-3 standalone Shorts recorded in one 45-min batch); 2 long + 6-7 Shorts ≈ 15-20 h. Batch recording (e.g., record both long videos on one day) saves setup/lighting time.
- Best automated: silence cutting, transcription, captions, chapters, loudness, clip extraction, 9:16 reformatting, description/tags drafts, thumbnail text variants. Keep human: code correctness, final narrative pacing, hook delivery, thumbnail face shot/final choice, community replies.
- Start in month 1 with fully manual-ish edits in Resolve to establish the "house style", then encode it into scripts/Remotion templates; the automation payoff appears from about video 5-10 onward.

### Gaps
- No sourced time-per-step data specific to coding-tutorial creators was found; table is reasoned estimate.

## Q4. AI for scripting, title/thumbnail ideation, research, thumbnail generation, and YouTube policy risks around AI voices/visuals

### Takeaway
LLMs are strong for research synthesis, outlines, hook/title variants and code examples; YouTube allows this. The real risk is "inauthentic content" (templated, repetitive, AI-persona/voice channels) which is non-monetizable, plus mandatory disclosure of realistic synthetic media (e.g., cloned voice). A face-on-camera, own-voice tutorial channel using AI behind the scenes is low-risk.

### Cited Findings
- July 15, 2025: YouTube renamed "repetitious content" to "inauthentic content" and said it would better identify mass-produced/repetitive videos; YouTube (Rene Ritchie) called it a minor update to long-standing rules — [TechCrunch 2025](https://techcrunch.com/2025/07/09/youtube-prepares-crackdown-on-mass-produced-and-repetitive-videos-as-concern-over-ai-slop-grows)
- July 2026 clarification: three non-monetizable categories — generic/repetitive (looks template-made, repetitive across several videos from the same channel), unsatisfying/off-putting content, and AI personas discussing sensitive topics; YouTube says not a new policy — [TechCrunch 2026](https://techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/), [Engadget](https://engadget.com/2226445/youtube-explains-ai-slop-policy-why-some-creators-wont-get-paid/), [Tubefilter](https://www.tubefilter.com/2026/07/13/youtube-inauthentic-content-monetization-policy-update/) (Tubefilter not fetchable here; summary via search)
- Using AI for editing, production, scripting or creative assistance does not by itself disqualify monetization if the video provides unique value — [TechRepublic](https://techrepublic.com/article/news-youtube-ai-video-monetization-rules), [Windows Central](https://www.windowscentral.com/software-apps/youtube-ramps-up-campaign-against-ai-slop-with-stricter-monetization-caveats-on-inauthentic-and-repetitive-videos)
- Disclosure required for realistic altered/synthetic content; examples include generating a realistic person's voice to narrate a video and face swaps — [YouTube Help: Disclosing GenAI content](https://support.google.com/youtube/answer/14328491)
- May 27, 2026: labels moved below the player for long-form and as an overlay on Shorts; YouTube auto-detects and labels significant photorealistic AI content even without disclosure (C2PA, SynthID); likeness-detection complaints opened to any adult; voice-clone detection reported as pending/later in 2026 — [YouTube Blog](https://blog.youtube/news-and-events/improving-ai-labels-viewers-creators/), [The Next Web](https://thenextweb.com/news/youtube-will-now-automatically-label-ai-generated-videos-whether-creators-disclose-them-or-not), [Uppbeat](https://uppbeat.io/blog/creator-news/youtube-is-now-labeling-ai-content-automatically-heres-what-that-means-for-your-channel)
- Thumbnails: Ask Studio generates thumbnails from transcript + channel history (July 2026); Adobe Express (Firefly) gives 4 ideas per credit; Canva Magic Media + templates; testing tools include native Test & Compare, TubeBuddy, ThumbnailTest, CTR Studio — [Uppbeat](https://uppbeat.io/blog/creator-news/youtube-studio-adds-custom-shorts-thumbnails-and-ai-thumbnail-generation), [Opus blog list](https://www.opus.pro/blog/best-youtube-thumbnail-ab-testing-tools)
- Vendor claims of 37-110% CTR lifts from testing are unverified — [Toptal](https://www.toptal.com/creator/post/youtube-thumbnail-ab-testing)
- Native vs third-party testers can give conflicting results — [YouTube Help](https://support.google.com/youtube/answer/16391400)

### Inferences
- Risk ranking for this creator: (low) AI-written outlines, titles, descriptions, code, captions, auto-edits; (medium) fully AI-written scripts read verbatim, generic stock B-roll, identical template every episode — could drift toward "generic/repetitive"; (high) AI voice clone narration, AI avatar presenter, faceless mass-produced tutorials — triggers disclosure and inauthentic-content scrutiny.
- Thumbnails: best practice is real face photo (shot during recording) + AI-generated/edited background or code visual + 2-4 words; generate 3 variants and use Test & Compare. Fully AI-generated photoreal faces may be auto-labeled as synthetic.
- Scripting: give Claude the transcript of the creator's own best videos as a style reference; ask for outlines + hooks, not final prose, to keep own voice (also mitigates "inauthentic" risk). Fact-check all library/version claims and run all code (LLM hallucination risk for APIs).

### Gaps
- No public data on how YouTube's auto-detection treats AI-generated non-photoreal elements (diagrams, animated code) — presumably not labeled (only "significant photorealistic").
- Status of voice-clone detection rollout at Dec 2026 not confirmed.

## Q5. Hardware/software minimums (webcam, mic, lighting) to look acceptable

### Takeaway
Priority is audio > light > camera. An acceptable talking-head + screen setup costs ~US$150-250: a dynamic/USB mic (~$50-80), one soft key light or ring light (~$40-80), Logitech C920-class webcam or a smartphone, plus room echo treatment. Software is free: OBS, DaVinci Resolve, faster-whisper, auto-editor, Remotion (free license <= 3 people).

### Cited Findings
- Multiple 2026 guides: smartphone is "more than enough" to start; Logitech C920 is the budget webcam benchmark, Brio the 4K step-up — [Streams Charts](https://streamscharts.com/news/best-budget-livestreaming-setup-beginners-2026), [Blitzcut under-$200](https://blitzcutai.com/blog/youtube-studio-setup-under-200)
- "Great audio is more important than great video"; budget mics cited include Fifine AM8 and NearStream AM25X (~$80); echo/reverb is the "#1 audio killer" — [Blitzcut](https://blitzcutai.com/blog/youtube-studio-setup-under-200), [Descript studio guide](https://www.descript.com/blog/article/how-to-set-up-a-youtube-studio)
- Neewer 18" ring light ($60-80) for soft even illumination; three-point lighting (key/fill/back) for depth — [Streams Charts lighting](https://streamscharts.com/news/best-webcam-lighting-setup-YouTube-2026), [Imaging Resource](https://www.imaging-resource.com/guides/ultimate-youtube-studio-buyers-guide/)
- Budget tiers commonly given: ~$200 starter, ~$500 next tier — [EarnifyHub](https://www.earnifyhub.com/creator-economy/creator-studio-setup-guide-2026), [Fluxnote](https://fluxnote.io/guides/youtube-home-studio-setup-2026)

### Inferences
- For a screen-heavy coding channel, the webcam occupies a small corner most of the time, so a C920/phone is fine; invest first in the mic (dynamic mic rejects room noise better in untreated rooms) and a soft key light from a window-side angle.
- Screen recording: record at native 1080p/1440p, increase IDE font size (~18-22pt) and use high-contrast theme so text survives 9:16 crops on Shorts.
- PC: an Nvidia GPU (>= 6 GB VRAM) makes faster-whisper large-v3 near-instant and speeds Resolve/NVENC exports; without GPU, use Whisper `small/medium`/turbo int8 on CPU or a cheap cloud API.
- Total year-1 cash cost estimate: ~$200 gear + Claude Pro $240/yr (~$20/mo) + optional Opus/Submagic $0-180/yr; Resolve Studio $295 is optional.

### Gaps
- No Peru-specific gear prices (Mercado Libre/local import costs) found.
- No sourced test of C920 vs phone image quality in low light.
