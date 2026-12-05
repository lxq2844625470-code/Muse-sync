# Douyin video summaries

## Parse the link and download the video first

- Resolve the shared short link to the video page, video identifier, and duration before you describe any content.

- Download the video file before you analyse it and do not summarise from watching it in the browser alone.

- Try the download routes in order, record which worked and which failed, and use an online parser for a watermark free MP4 when direct download fails.

- Treat a browser watch as a way to confirm title and topic only, never as the source of the summary or its images.

- State plainly when a route failed, such as a 403, a timeout, or a page with no video element, and move to the next route instead of filling the gap with generic knowledge.

- Do not claim an official Douyin API or connector exists and do not present automatic favourites sync as settled.

- In a batch, track each link separately and record the parser used, saved file size, and duration before you analyse it.

- Treat a parser page that says download succeeded as a claim only and check the saved file on disk before you move on.

- If a parser stops after a daily free limit, note the limit and try a different parser for the remaining links instead of waiting silently.

- Check the video identifier before you treat two links as the same video and analyse each identifier separately even when titles match.

- When a link is a photo post, read the images it returns directly, say plainly that no video file exists, and mark counts as unconfirmed when sources disagree.

- When a browser page is blocked by a login popup, use the parser route and record any images you could not confirm.

## Analyse the frames and the audio

- Extract audio and capture a frame every 20 seconds across the full duration, then read every frame in order and ground each point in the frames and on-screen text.

- Attempt transcription when the file allows it and use it only when you have it, and say clearly when it did not complete.

- Never present a summary as a full spoken transcript when you worked from frames alone.

## Write a summary the reader can follow

- Open with one short plain-language paragraph that says what the video is about and what the viewer should take from it.

- Follow the video in time order, give each section a one sentence conclusion before its detail, and keep the layout scannable with short sections and lists.

- Keep the source link, title, author, and duration with the summary, and check every name, number, tool, and step against the frames before you send it.

## Deliver images that display

- Use only real keyframes from the downloaded video, never schematic or stock style illustrations as if they came from the video.

- Embed each keyframe in the delivered PDF with its timestamp and a short caption, and do not rely on relative path image references in Markdown because the app did not display them.

- Verify before sending that every intended image is embedded and visible in the finished file and count them against the captions.

- Before you send a collection PDF, open the finished PDF and check that the text is dark and large enough to read and that bookmarks exist for the overview, each video, and each subsection.

- Before you send a collection zip, list the top level of the finished zip and check that it opens directly onto the files with no folder wrapper and no category, draft, or image folders.

- Do not claim a PDF is dark or bookmarked or a zip is flat until you have checked the finished files in the form the user will open them, and if a check fails, fix the files and check them again before you send a corrected claim.

## Handle the daily routine honestly

- Offer the two collection routes the user has not yet chosen between and wait for their choice before you create a schedule.

- Describe the first route as a one time browser login and the second as the user sending new favourite links each day for a summary at an agreed time such as 20:00.

- List any link that failed to parse or download at the end of a daily report with its reason instead of dropping it silently.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Summarise how-to videos with a fixed framework

Most saved videos are practical how-to videos. Treat each one as a task to do, not knowledge to know, and answer what problem it solves, how exactly to do it, what goes wrong if done wrong, and what you can do today.

Use this six-part structure in order: 1. One sentence conclusion in plain language, who it is for, and what the viewer gets. 2. Core method, the one model or loop the video teaches. 3. Hands-on steps in video order, each with what to click, type, or open, grounded in a frame and timestamp, with unconfirmed steps marked unconfirmed. 4. Pitfalls in its own section: what not to do, prerequisites, risks, and who the method is not for. 5. Today, at most three small actions the reader can do today. 6. Sources and limits: title, author, link, duration, and what could not be verified.

Adapt the weight by video type: a tutorial leans on the steps, a method video leans on the model with examples, a tool video adds a short comparison of who each tool suits, and an opinion video states the claim, the evidence shown, and what is unproven.

Production steps: parse and download first, extract audio and frames, read every frame in order, transcribe when possible, draft against the six parts, check names, numbers, tools, and steps against the frames, embed real keyframes with timestamps and captions, and verify the finished file before sending. For a 10-20 minute video, split it into timed sections when one pass loses the thread.

## Supplement incomplete videos and explain key terms

Short videos often leave gaps. Search the web for a plain explanation of a term or step the video did not explain fully and add it as a supplement with a source link. Keep video content, supplemented material, and unconfirmed gaps labelled separately and never fill a gap by guessing.

Note: file writes have stripped the video, supplement, and unconfirmed markers from outlines before. After writing an outline, count the markers with grep. If any are missing, restore them with a script using exec, not another file write, and count again before delivering.

Worked example with supplements and the reusable template: `~/workspace/your_files/douyin-digests/2026-11-05-从零搭建AI知识库-分析大纲.md`

## Alternatives for better results

- Ask the user to share the saved video file directly from the app when every download route fails for a link.

- Split a long video into timed sections and summarise each section from its own frames when one pass loses the thread.

- Use the documents skill when the reader needs an editable source kept beside the delivered PDF.
