# TypeTale · Release notes

[简体中文](../../README.md#更新日志) · [繁體中文](../zh-Hant/CHANGELOG.md) · **English** · [日本語](../ja-JP/CHANGELOG.md) · [한국어](../ko-KR/CHANGELOG.md) · [Español](../es-ES/CHANGELOG.md)<br>
[Português](../pt-BR/CHANGELOG.md) · [Tiếng Việt](../vi-VN/CHANGELOG.md) · [Français](../fr-FR/CHANGELOG.md) · [Deutsch](../de-DE/CHANGELOG.md) · [Bahasa Indonesia](../id-ID/CHANGELOG.md) · [Русский](../ru-RU/CHANGELOG.md)

[Back to TypeTale](./README.md) · [Full archive in Simplified Chinese](../../README.md#更新日志)

## v9.1.103

### 1. Models and generation

**1.1** HappyWan now offers discounted, standard and Prime versions. All three support 480p, 720p and 1080p for clips of 2–45 seconds.

| CNY per second at release | 480p | 720p | 1080p |
| --- | ---: | ---: | ---: |
| HappyWan (Discounted) | 0.15 | 0.30 | 0.60 |
| HappyWan | 0.26 | 0.51 | 1.02 |
| HappyWan Prime | 0.43 | 0.86 | 1.71 |

**1.2** The Fast and High Quality image presets select an available model and switch automatically if generation fails. Added MiniMax H3 and omni-image-2.6 (flare and sunburst).

**1.3** Language models now have High Quality and Economy presets. The shorter recommended list includes MiniMax-M4 and step-5. Older selections still work.

**1.4** Both the full reference mode and reference-to-video now support prompts for the first and last frames. Model family names are clearer in Jimeng CLI.

**1.5** Videos are transcoded for wider playback support. Black screens can be repaired on demand, and final frames are extracted more accurately.

**1.6** Fixed shots getting stuck in progress after the platform reported a video generation failure.

### 2. Text-to-video pipeline

**2.1** New projects use a single shot prompt. Videos use that prompt directly with the visual style and instructions to omit subtitles. Existing projects are unchanged.

**2.2** Adjacent shots in the same scene now use a still of the previous setting instead of automatically attaching a reference video.

**2.3** Rate a result below the video versions. Larger displays now give more space to the video and the live output for ideas and extraction.

**2.4** Idea generation resumes when you reopen its project. Batch video generation no longer has a two-hour total duration limit.

**2.5** Fixed assets crossing between projects during simultaneous generation, model and estimate timeouts during slow price lookups, and errors in scene merging and lighting extraction.

### 3. TypeTale Agent and AI creation

**3.1** Drag images, videos and other media into the new project screen. The Agent identifies the content and creates a project.

**3.2** The Agent supports MiniMax-M4 and step-5. The conversation list loads much faster.

### 4. Custom views and the View Workshop

**4.1** Continue work in a new conversation. Previous chats are archived for reading, and shorter context reduces usage.

**4.2** Views can declare required plugins. Enable or install missing ones in one click, and publish private dependencies alongside the view in the marketplace.

### 5. Canvas, Jimeng CLI and Skills

**5.1** Fixed local canvas image generation, expired login renewal and file saving. Submitting a canvas task can now take up to 3 minutes.

**5.2** Jimeng CLI now waits for a result or manual cancellation instead of timing out.

**5.3** Fixed the jumping progress indicator, reconnection to ongoing Skill tasks and false project creation errors.

### 6. Video remixing, scripts and export

**6.1** Set a maximum shot length for video remixes. Reworked duration detection, frame extraction and subtitle and audio extraction for more reliable analysis.

**6.2** Script conversion shows progress and handles stream timeouts. Fixed overwritten separators in encrypted templates, recovery from parsing errors and resuming after a restart.

**6.3** Fixed subtitle rendering in MP4 exports and reference images in image tools. Empty folders no longer open when there is no media to export.

## v9.1.88

### 1. Custom views and marketplace

**1.1** The new Custom page lets you add views to projects, the sidebar, settings, the asset library and the project creation screen.

**1.2** Create and edit views by chatting with AI in the View Workshop. You can request changes after installation.

**1.3** Publish, buy, install, update and uninstall custom views in the marketplace.

**1.4** Press and hold to reorder buttons in the sidebar, view switcher, library and settings. Hide or restore built-in buttons.

### 2. Canvas

**2.1** The built-in local canvas opens and switches faster and can host custom views.

### 3. Editing and export

**3.1** Export MP4 directly from the editor. Choose resolution and frame rate, then include original audio, voice tracks, music and subtitles individually.

**3.2** Added transitions, speed controls, subtitles, fades and local media imports.

**3.3** Switch between Eleven Music v2 and MiniMax Music 2.6 and see estimated usage in real time.

**3.4** Previews and thumbnails preserve the full aspect ratio, including portrait images.

**3.5** Fixed truncated long videos, playback continuing after leaving the page, and music volume and mute settings being ignored.

**3.6** Video upscaling is faster during export. Fixed unintended multiple selections in export columns.

### 4. Languages

**4.1** Added Traditional Chinese, English, Japanese, Korean, Spanish, Portuguese, French, German, Vietnamese, Indonesian and Russian, bringing the total to 12 languages.

**4.2** Export templates and import custom language packs in Settings. Updates preserve imported packs.

### 5. Models and video tools

**5.1** Added Seedance 2.5 Flash for video and these language models on the TypeTale platform.

- OmniO-6.2-astra / OmniO-6.2-sol
- qwen4-max / qwen3.8-flash / qwen3.8-omni-flash
- GLM 5.2 / 5.3 / 5.3 Flash

**5.2** Added video continuity and automatic subtitle detection and removal. Video tools now support cloud upscaling.

### 6. TypeTale Agent

**6.1** Agent mode is available to everyone. The title bar switch is gone. Press F1 to switch between the workspace and the Agent.

**6.2** Added light and dark themes, @ mentions, automatic context from selected cards on the right, tab cards and input completion.

**6.3** Run tasks in the background, see costs per turn and receive completion alerts. By default, only billable actions require confirmation.

**6.4** Copy a Skill to an external AI tool in one click. Import archives and folders by dragging or pasting.

### 7. Text-to-video pipeline

**7.1** Choose image and video models and maximum clip length in the pipeline. If a new model has a shorter limit, switch back or generate only clips that fit.

**7.2** Download all asset images and save them automatically. Switch between video versions for each shot. Pause and resume prompt generation.

**7.3** Character variants can use the main character image. Shots missing references are skipped with a warning, and you can confirm to continue.

**7.4** Fixed silent voice previews, stale progress when returning to the pipeline and occasional disconnections during long conversions.

### 8. Creating with Skills

**8.1** The workflow now has three stages for scripts, asset extraction and shots. The quality check was removed and prompt refinement remains available.

**8.2** The official list now shows only selected official Skills and assistant tools.

### 9. Other improvements and fixes

**9.1** Removed the text processing page from the sidebar and its shortcut.

**9.2** Filter prompt templates by official status, encryption or model category. Create custom model categories.

**9.3** Attach up to 9 images or videos to feedback. View media from support in My Feedback.

**9.4** Faster startup. Fixed unresponsive shot filters with a collapsed sidebar, duplicate characters, scenes and props during extraction, and incorrect cost summaries.

**9.5** Added 80 voice presets.

**9.6** Edit shot duration below the generation button in the main view.

**9.7** Right-click a single shot action in the main view to open the matching batch dialog.

## v9.1.69

### 1. Canvas

**1.1** The embedded web canvas uses the same account and features as the web version.

**1.2** All shots appear when the canvas opens. Right-click a shot to locate it on the canvas.

**1.3** Create shots on the canvas. Character, scene and prop images sync in both directions.

### 2. Video models

**2.1** MiniMax H3 Express costs CNY 0.01 per second. This fast, low-cost version offers basic image quality and supports only text and visual references at 480p or 608p. Audio references are unavailable.

**2.2** Added MiniMax H3 Pro in 480p, 768p, 1080p and 2K. Selecting 768p no longer switches to 480p.

**2.3** The limited offer version now requires at least 3 seconds and no longer supports first and last frames or lip sync. Older settings adjust automatically.

**2.4** Resolution, aspect ratio and duration sync across open projects using the same model.

### 3. Characters, scenes and props

**3.1** Delete multiple items together and move images to the recycle bin.

**3.2** Import and export JSON to transfer assets between computers.

**3.3** Reopening a project no longer resubmits images still being generated.

### 4. Text-to-video pipeline

**4.1** Styles are grouped into live action, 3D and 2D. Existing projects retain discontinued styles.

**4.2** Shots follow your chosen aspect ratio. When duration is missing, dialogue determines timing instead of combining shots into fixed blocks of 5 seconds.

**4.3** Retries, disconnections and pending tasks no longer cause repeated generation or duplicate charges for completed or submitted shots.

**4.4** Using the previous video as a reference keeps existing reference images.

**4.5** Generated videos remain visible after completion and reopening. If you close the project during generation, you can resume later.

**4.6** Buttons are disabled while the previous run is active, replacing repeated notifications.

**4.7** The pipeline pauses and explains missing reference images, insufficient balance or a missing API key.

### 5. Creating with Skills

**5.1** Write the script first, then extract assets, plan shots and create the project.

**5.2** Each shot receives the corresponding source text. The combined text matches the script. When several Skills are used, the first determines the format.

**5.3** Cancelling stops charges immediately. Unfinished work can resume.

### 6. AI assistant

**6.1** Compare edited text and prompts, then undo changes individually.

**6.2** Once generation enters the queue, the current turn ends and the result returns to the conversation when ready.

**6.3** The assistant can search the web.

### 7. Inference, generation and accounts

**7.1** Previous and next shots once again include prompts from adjacent shots.

**7.2** Truncated output no longer saves incomplete prompts. Results already received are written to the shot even if the window disconnects.

**7.3** Invalid video downloads are flagged as failures. Damaged videos can be downloaded again.

**7.4** The balance now appears when using a TypeTale key. Repeated top-ups within a short interval no longer prompt repeated logins.

**7.5** Progress on the home screen counts shots with generated videos as complete.

[Full archive in Simplified Chinese](../../README.md#更新日志) · [Back to TypeTale](./README.md)
