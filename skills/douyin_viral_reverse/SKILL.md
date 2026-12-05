# Douyin viral reverse

## Anchor the search to proven examples

- Search Douyin with the keywords ai视频, muse视频, seedance视频, and 可灵视频 before you look at any other topic.

- Anchor the search to reference links the user supplied and to proven Muse, Seedance, and Kling tested material before you build the candidate list.

- Gather 15 to 20 candidates each day and score up to 10 of them for the daily handbook.

- Deliver fewer than 10 items when verified candidates or parser quotas run out and do not add an unverified item to reach 10.

- Exclude long AI drama compilations and scenery or short drama material that does not show a Muse, Seedance, or Kling tested result.

## Score and classify the candidates

- Score each kept candidate out of 100 points with 25 for hook, 25 for aesthetics, 30 for Muse reproduction, and 20 for value.

- Exclude a candidate with fast cuts, more than 3 lines of on screen text, hand close ups, interaction among 3 or more people, celebrity or IP material, or a precise landmark or logo.

- Classify each kept item as track A for visual spectacle or track B for contrast and keep both tracks in the daily set when possible.

- Hunt deliberately for track B material when the previous issue came out thin on track B.

- Dedup by video identifier and by motif with no repeat within 7 days and at most one repeat within 30 days.

- Slice each kept video to one continuous 5 to 10 second shot and record its start and end timestamps.

- Say plainly when a kept slice is not strictly one take and name what the cut does instead of calling it one take.

- Check every visual claim against the original frames and do not invent a moon, a timestamp, a brand logo, a city, or any other element the original does not show.

- Note a watermark, bilingual subtitles, or any other element to strip out when you describe a kept item.

## Write each slice as a reverse prompt and do not generate it

- Write each remake as one 10 second one shot prompt for Muse with a single continuous action.

- Generate no remake clip in the daily run and generate one only when the user explicitly asks for it.

- State the Muse limits plainly in the handbook with 10 seconds per clip, at most 6 clips, 1280 by 720, and no native music or 4K output.

- Lock the camera in every prompt with a fixed position for the full 10 seconds and forbid any upward drift or overhead view in the last seconds.

- Lock the camera inside the vehicle for car and train scenes and name the fixed viewpoint in the prompt.

- Keep at most 2 people in a slice and use a still reference image to lock a character when faces must stay stable.

- Give a title, Douyin tags, and a comment hook for each item so the user can publish from the handbook.

- When the user asks you to generate a remake, check the generated clip frame by frame with at least 10 frames for a 10 second clip and face checks at 3, 5, and 9 seconds.

- Compare the generated clip with the original slice for camera position, faces, text, logos, and timestamps and disclose every defect you find.

## Download the original and research the tools

- Download the original through the parser routes in order starting with hellotik and then mggymm, xiazaitu, and SnapAny and record the parser, the saved file size, and the duration before you analyse it.

- Treat a parser page that claims success as a claim only and check the saved file on disk before you move on.

- Remember that the mggymm route allows 2 free parses per day and try another parser when that limit is reached.

- Dismiss the unlock popup on the hellotik page, clear the link field, and repaste the full link when the first paste truncates to the Douyin home page.

- Take the author and duration from the original Douyin page and from ffprobe because the hellotik parse page shows neither.

- Try SnapAny when hellotik asks for a QR code ad unlock for a clip.

- Research which tools can generate each item and record the platform, the ratio, the title, and the Douyin tags for it.

- Attach the full original Douyin link and the downloaded original video for every item in the handbook.

## Deliver the handbook and carry over failures

- Deliver a PDF handbook with the full Douyin link for each item without truncation or fabrication, its score, its classification, its slice timestamps, its reverse prompt, its tool research, and its verification notes.

- State the delivered count plainly in the report when it is fewer than 10 and name the parser or verification limit that caused the shortfall.

- Embed only real keyframes from the downloaded original with timestamps and captions.

- Check the finished PDF before sending and confirm that its text is dark and large enough to read and that bookmarks exist for the overview and each item.

- Mark an item unverified when its download failed and carry it as the first item in the next daily run instead of dropping it silently.

- List any item that failed to parse or download at the end of the report with its reason.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Douyin](https://www.douyin.com/) for searching trending videos and checking a candidate. Carry the search keywords and the reference links into the browser task and verify the title, author, likes, and duration there.

## Alternatives for better results

- Ask the user to send the original link directly when every download route fails for a candidate.

- Use the last frame of one clip as the first frame of the next clip when a remake needs more than one 10 second shot.

- Ask the user for fresh reference links when the search drifts away from Muse, Seedance, and Kling tested material.
