# AI Label Pre-Publish Gate

## Decide what counts as AI assisted

- Treat a post as AI assisted when realistic image, video, or audio in it was AI generated or AI altered, and do not treat plain text alone as needing the label.

- Apply the native platform label for AI assisted posts on Facebook, YouTube, TikTok, and Instagram.

- Do not count a caption sentence or a hashtag as the label, because the platform label is a separate control in the upload flow.

## Check the label before you schedule

- Open the upload or schedule flow for the exact Page, channel, or account that will publish the post.

- Find the native AI generated or AI disclosure control in that flow before you enter the final caption.

- Turn the label on and confirm the control stays on after you attach the media.

- Set the schedule time before you touch caption or hashtag suggestions, and confirm the final button offers scheduling rather than immediate sharing before any click near it, because dismissing a suggestion can hit the share control and publish an unlabelled post at once.

- Delete an accidentally published unlabelled post at once, verify it is gone from the profile, and rebuild it through the labelled scheduled route instead of leaving it live while you prepare the replacement.

- Stop the schedule and report the blocker when the route you use has no label control.

- Use the facebook.com Reel creator route for Facebook Reels when Business Suite shows no AI label control.

- Use YouTube Studio disclosure for YouTube uploads and TikTok Studio AI disclosure for TikTok uploads.

## Handle group posts with no native label control

- Check whether the group composer offers a native AI label before posting, and put the disclosure in the caption when the composer has no label control, because the group route is the exception to the native label rule.

- Skip a group whose rules ban AI content instead of posting there with a caption disclosure.

- Apply disclosure to realistic AI photo, video, and audio alike, not video only.

## Rebuild unlabelled scheduled posts

- List every scheduled post that lacks the native label and sort the list by nearest air date first.

- Rebuild each unlabelled scheduled post through a route that can apply the label before its air date.

- Delete the old unlabelled schedule only after the rebuilt labelled schedule shows the label in the scheduled list.

- Queue any post you cannot rebuild before airing as a blocker for the user instead of letting it air unlabelled.

## Handle aired posts that were flagged

- Delete and reupload an aired post that received an AI label warning, and apply the native label on the reupload.

- Leave aired posts that were not flagged as they are, because a mass reupload creates duplicate and reach loss.

- Check the scheduled list for duplicates after a rebuild or a delete and reupload, and remove the duplicate before the next air time.

## Verify and record the result

- Read the scheduled or published post back in the platform list and confirm the label is visible for the exact post identifier.

- Record the post identifier, the account, the air date, and the label state in the publishing record for that programme.

- Report the count of labelled, rebuilt, and still blocked posts after each batch instead of reporting a batch as complete from the upload screen alone.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for Page posts, Reels, scheduling, and cancelling a schedule by post identifier.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling videos and setting the AI disclosure. Carry the exact approved video, title, and publication time into the browser task and verify the disclosure state it returns.

- [TikTok Studio](https://www.tiktok.com/tiktokstudio/) for uploading and scheduling TikTok videos and setting the AI disclosure. Carry the exact approved clip, caption, and publication time into the browser task and verify the disclosure state it returns.

- [Facebook](https://www.facebook.com/) for the Reel creator route that can apply the AI label when Business Suite cannot. Carry the exact approved Reel, caption, and publication time into the browser task and verify the label in the scheduled list.

## Alternatives for better results

- Inventory by nearest air date first so the post most likely to air unlabelled gets fixed first.

- Keep a short label note per account with the route that applies the label, the last verified date, and the posts still blocked.
