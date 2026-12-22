# Awesome YouTube Automation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools to automate a YouTube channel, ordered by each step: ideas, scripts, video creation, editing, Shorts, captions, thumbnails, upload and analytics.

Every project here has an open-source license, a commit in the last six months and a README that explains how to install it. Tools that only work with a paid plan, or that need an unofficial way to upload, are left out.

Projects marked **Tested** or **Tested, with fixes** were installed and run following only their own README. The checks and each report are in [tested](tested/README.md).

## Contents

- [All-in-one](#all-in-one)
- [Ideas, research and scripts](#ideas-research-and-scripts)
- [Video creation](#video-creation)
- [Voice and dubbing](#voice-and-dubbing)
- [Video editing and rendering](#video-editing-and-rendering)
- [Short clipping](#short-clipping)
- [Captions and transcripts](#captions-and-transcripts)
- [Thumbnails, titles and SEO](#thumbnails-titles-and-seo)
- [Upload and scheduling](#upload-and-scheduling)
- [Analytics](#analytics)
- [Official APIs and samples](#official-apis-and-samples)
- [Related lists](#related-lists)

## All-in-one

Open-source tools that automate several steps of a YouTube channel, from the topic to the upload.

- [youtube-automation-agent](https://github.com/darkzOGx/youtube-automation-agent) - Self-hosted agent that researches topics, writes scripts, makes the video, publishes after approval and reads the analytics. Works with several AI providers.
- [youtube-channel-automation](https://github.com/PalmerFly/youtube-channel-automation) - Agent skill that plans, writes, makes and schedules long videos and Shorts through the official YouTube API, and reports each video against the channel's median.
- [claude-youtube-editor](https://github.com/hassancs91/claude-youtube-editor) - Takes a raw recording to a published video: cut, visuals, voice, thumbnail and a private upload through the YouTube API.
- [video-agent-skills](https://github.com/Melvynx/video-agent-skills) - Claude Code skills to script, edit, translate and publish Shorts and long videos, with a local render engine.
- [YAAS](https://github.com/raunakpatil/youtube-agentic-ai-studio) - Local app that researches and fact-checks a topic, writes and voices the script, renders the video and schedules the upload.

## Ideas, research and scripts

Find video ideas, research a niche and write the script.

- [YouTube Pro](https://github.com/AgriciDaniel/youtubepro) - Local app that researches a topic with the YouTube Data API, suggests ideas, writes the script and makes the thumbnail.
- [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) - Claude skills that write scripts from hook formulas, score the hook and read the retention export.
- [Trend Research Toolkit](https://github.com/web3wesley/trend-research-toolkit) - Compares Google Trends demand with YouTube competition to pick long-video topics.

## Video creation

Faceless video generators: a whole video, with voice, images and captions, from a topic or a script.

- [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) - Generates a short video from a topic or keyword, with script, stock footage, voice, captions and music.
- [faceless-youtube-video-creator-skill](https://github.com/zentesimal/faceless-youtube-video-creator-skill) - Claude Code skill that makes faceless videos on your computer, from the topic to the thumbnail.
- [RedditVideoMakerBot](https://github.com/elebumm/RedditVideoMakerBot) - Turns Reddit threads into narrated videos with one command.
- [NarratoAI](https://github.com/linyqh/NarratoAI) - Writes a commentary for an existing video and edits the video to match it.
- [Stickman Video Director](https://github.com/doorlessai/stickman-video-director) - Agent skill that turns a script or article into a narrated, captioned stickman video in 20 styles, for faceless channels.
- [Explainer Video](https://github.com/doorlessai/explainer-video) - Renders explainer videos in code (Three.js, WebGL, Canvas) in 100+ styles, with voice, captions and sound.
- [cinecode](https://github.com/sarpstar/cinecode) - A coding agent writes the script, builds every frame in code and renders a finished MP4, for Shorts or long videos.
- [Shorts Studio Skills](https://github.com/fahniazz/shorts-studio-skills) - Agent skills for vertical 3D and Minecraft story Shorts with word-synced captions, rendered locally with Remotion.
- [LumReels](https://github.com/lumtekvn/lumreels) - Turns a piece of text into a vertical video in 160+ animated styles, with music and voice-over.
- [AI Faceless Video Generator](https://github.com/SamurAIGPT/AI-Faceless-Video-Generator) - Generates a script, voice and animated talking face from a topic.
- [claude-faceless-shorts-creator](https://github.com/hassancs91/claude-faceless-shorts-creator) - Claude Code pipelines for faceless Shorts with ElevenLabs voice, word-synced captions and frame-by-frame checks.
- [shorts-kit](https://github.com/howznguyen/shorts-kit) - Coding-agent kit for narrated vertical Shorts with Remotion, from facts and script to voice, render and cover.

## Voice and dubbing

Translate a video and dub it into other languages.

- [pyvideotrans](https://github.com/jianchang512/pyvideotrans) - Translates a video to another language with new captions and dubbed voice.
- [VideoLingo](https://github.com/Huanshere/VideoLingo) - Cuts, translates and aligns captions, and can dub the video.
- [SoniTranslate](https://github.com/R3gm/SoniTranslate) - Translates and dubs a video with the voices kept in sync.

## Video editing and rendering

Edit, cut and render video from code or with an open-source editor. Comparison, test results and commands: [open-source video editors for YouTube Shorts](docs/open-source-video-editors-for-youtube-shorts.md).

- [FFmpeg](https://github.com/FFmpeg/FFmpeg) - Command-line tool behind almost every video pipeline: cut, join, convert and burn captions.
- [MoviePy](https://github.com/Zulko/moviepy) - Python library to edit video from code.
- [Concat](https://github.com/jub0t/Concat) - Open-source video editor, as an alternative to CapCut, with an MCP server.
- [Shotcut](https://github.com/mltframework/shotcut) - Cross-platform video editor whose engine, melt, renders projects from the command line ([Tested](tested/mltframework--shotcut.md)).
- [OpenShot](https://github.com/OpenShot/openshot-qt) - Video editor with a command line made for agents and a YouTube Shorts export preset ([Tested](tested/openshot--openshot-qt.md)).
- [Drift](https://github.com/CutWire-Studios/Drift) - Desktop video editor with a headless mode that exposes an MCP server ([Tested, with fixes](tested/cutwire-studios--drift.md)).
- [Shorts](https://github.com/MarioRodrigues10/shorts) - Local short-form editor with auto captions and editing by transcript, as an alternative to CapCut ([Tested, with fixes](tested/mariorodrigues10--shorts.md)).
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) - CLI and MCP tools for coding agents to trim footage, add captions and render a checked MP4.
- [Editkin](https://github.com/Hao0321/Editkin) - Local video editor with an editable timeline and an MCP server so AI tools can edit through structured commands.
- [Claude Remotion Skill](https://github.com/haidrrrry/claude-remotion-skill) - Claude skill for motion graphics and word-synced captions with Remotion.
- [ghost-editor](https://github.com/kurbaitaev/ghost-editor) - Claude Code skill that edits a raw talking-head recording into a vertical reel in 21 styles, rendered on a Mac.

## Short clipping

Turn long videos and streams into YouTube Shorts, as open-source alternatives to OpusClip.

- [AutoClip](https://github.com/zhouxiaoka/autoclip) - Local clipping tool with an MCP server, as an alternative to OpusClip.
- [OpenShorts](https://github.com/mutonby/openshorts) - Detects the strongest moments, follows faces and exports 9:16 clips with captions ([Tested, with fixes](tested/mutonby--openshorts.md)).
- [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) - Turns long YouTube videos into Shorts with AI highlight detection.
- [PeakCut](https://github.com/haziqahmedqasmi/PeakCut) - Captioned 9:16 clips from long videos and live streams.
- [Clips Studio](https://github.com/ColinGPT9/clips-studio) - Local AI clipper that cuts long videos into captioned Shorts and can publish them to your channel through YouTube OAuth.
- [HotClip](https://github.com/xixihhhh/hotclip) - Local alternative to OpusClip that finds highlights in long videos and turns them into captioned vertical Shorts.
- [Clip Anything](https://github.com/SamurAIGPT/Clip-Anything) - Finds and cuts any moment in a video from a plain-language prompt.
- [ViralMint](https://github.com/openclaw-easy/ViralMint) - Desktop app that turns long videos into captioned vertical clips, as an alternative to OpusClip.

## Captions and transcripts

Transcribe a video and add captions.

- [Whisper](https://github.com/openai/whisper) - Speech recognition model used by most of the tools in this list.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Faster version of Whisper that runs well on a normal computer.
- [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) - Python library to get the captions of a YouTube video, including auto-generated ones.

## Thumbnails, titles and SEO

Make YouTube thumbnails and write titles, descriptions and tags.

- [YouTube Thumbnail Generator](https://github.com/jordicor/youtube_thumbnail_generator_with_AIs) - Makes thumbnails, titles and descriptions for a folder of videos, using the people who appear in them.
- [youtube-skills](https://github.com/sergebulaev/youtube-skills) - Claude Code and Codex skills for titles, SEO descriptions, retention hooks and thumbnail briefs.
- [claude-youtube](https://github.com/AgriciDaniel/claude-youtube) - Claude Code skill for channel audits, video SEO, scripts and thumbnail briefs.

## Upload and scheduling

Upload and schedule YouTube videos through the official API.

- [youtubeuploader](https://github.com/porjo/youtubeuploader) - Command-line tool to upload videos with title, description, thumbnail and publish date.
- [Postiz](https://github.com/gitroomhq/postiz-app) - Self-hosted scheduler for social networks, YouTube included.
- [Brightbean Studio](https://github.com/brightbeanxyz/brightbean-studio) - Self-hosted social media manager that schedules and publishes to YouTube and 10+ networks, with an API and an MCP server.
- [TryPost](https://github.com/trypostit/trypost) - Self-hosted scheduler for YouTube, TikTok, Instagram and more, made to be driven by AI agents through MCP.
- [postiz-cheap](https://github.com/SamurAIGPT/postiz-cheap) - Self-hosted scheduler with a content calendar and an API, as a lighter alternative to Postiz.
- [Postmill](https://github.com/postmill-ai/postmill-app) - Self-hosted social media manager with a design editor that schedules posts to YouTube and 10+ networks.
- [Cogsend](https://github.com/cogsend/cogsend) - Scheduler that runs on your own Cloudflare account and publishes to YouTube, X, LinkedIn and more.

## Analytics

Follow how each video and channel performs.

- [Open Analytic YT](https://github.com/Gunfather/open-analytic-yt) - Local dashboard to follow views, watch time and competitors across several channels.
- [YouTube MCP Server](https://github.com/ZubeidHendricks/youtube-mcp-server) - Lets an AI agent read video, channel and transcript data through the YouTube API.

## Official APIs and samples

- [YouTube API samples](https://github.com/youtube/api-samples) - Google's code samples for the YouTube Data, Analytics and Reporting APIs.
- [Google API Python client](https://github.com/googleapis/google-api-python-client) - Official Python library to call the YouTube APIs.

## Related lists

- [Awesome Video Automation](https://github.com/renezander030/awesome-video-automation#readme) - Programmatic and AI video tools, not only for YouTube.
- [Awesome Faceless](https://github.com/sasharun/awesome-faceless#readme) - Paid and open-source tools for faceless channels.

## Contributing

Read the [contribution guidelines](contributing.md) first.
