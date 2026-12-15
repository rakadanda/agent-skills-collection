# YouTube CLI Publishing

## Authorize one channel at a time

- Treat YouTube OAuth as per channel rather than per Google account, and complete the one time authorization once for each channel that will publish from the VM.

- Request the three scopes together in that first authorization, namely `https://www.googleapis.com/auth/youtube.upload`, `https://www.googleapis.com/auth/youtube.readonly` and `https://www.googleapis.com/auth/youtube.force-ssl`, because a token made without the comment scope must be rebuilt from the start.

- Generate one authorization link with `PYTHONPATH=$HOME/.local/lib/python3.12/site-packages python3 ~/workspace/youtube-cli/yt_upload.py auth-url` and send that single link to the user.

- Name the single channel that link is for in plain words in the same message, and ask the user to choose that exact channel on the Google channel picker before consenting.

- Never generate a second authorization link while a code from the first link is still outstanding, because the script stores one PKCE verifier and a new link overwrites it and burns the first code.

- Tell the user that the browser landing on a failed `http://localhost:8765/...` page after consent is normal, and ask for the full address from the address bar.

- Exchange the returned address promptly with `OAUTHLIB_INSECURE_TRANSPORT=1 PYTHONPATH=$HOME/.local/lib/python3.12/site-packages python3 ~/workspace/youtube-cli/yt_upload.py auth-code <channel> '<full localhost address>'`.

- Verify the new token before any upload by reading the channel with `mine=true` and matching the channel title, channel ID and subscriber count against the channel you intended, and delete the token and repeat the one time process when the channel does not match.

- Never show token contents or the client secret file in chat, reports or logs, and record only the channel name, authorization date and channel ID.

## Upload and schedule from the VM

- Upload and schedule YouTube videos from the VM with the CLI script when a verified token exists for that channel, and do not route the upload through the PC browser or YouTube Studio for that work.

- Check the channel uploads list for a duplicate title before every upload, and stop and report the duplicate instead of uploading a second copy.

- Schedule with a private upload plus a publish time, using the form `python3 ~/workspace/youtube-cli/yt_upload.py upload <channel> <file.mp4> --title "<title>" --privacy private --publish-at <time with timezone> --made-for-kids <true or false>`, and add the thumbnail option only after you confirm the channel accepts custom thumbnails.

- Set `--synthetic-media true` for every AI assisted video in the upload itself, because a caption sentence does not count as the native disclosure.

- Respect the shared project upload quota of 100 uploads per day across all channels on the project, and when the API returns `uploadLimitExceeded` wait for the next window instead of forcing retries.

- Read the uploaded video back by its video ID after scheduling and confirm the title, privacy state, publish time and disclosure state before you report the schedule complete.

- Post polling and follow up comments with the comment command on the same token, after checking that the video is public and that the channel has not already posted the same comment.

## Handle expiry and the remaining Studio work

- Treat an expired Testing mode token as a repeat of the one time authorization for that channel, and never answer expiry with a password, code entry or recovery flow.

- Keep pinning a comment as Studio work on the PC browser, because the YouTube Data API has no pin operation.

- Record a custom thumbnail rejection for an unverified phone number as a user only blocker, and do not retry the same thumbnail upload in a loop.

- Keep Facebook, Instagram, TikTok, Shopee, LinkedIn, X and KDP work on their standing browser routes, because this CLI route covers YouTube only.

## Available connectors

- [Youtube Analytics](~/workspace/custom-connectors/custom.youtube-analytics/CONNECTOR.md) for reading public channel and latest video statistics without opening Studio.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [YouTube Studio](https://studio.youtube.com/) for pinning a comment and for the channel phone verification step only. Carry the exact video ID into the browser task and verify the pinned comment or the verification state it returns.

## Alternatives for better results

- Batch a filler set of uploads inside one quota window so a schedule gap is filled in one run instead of day by day retries.

- Reuse the verified token read back as the preflight check for a whole batch, so a wrong channel or an expired token stops the batch before any file uploads.
