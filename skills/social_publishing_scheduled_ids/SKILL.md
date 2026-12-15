# Record Publishing Identities

## Record each scheduled post at scheduling time

- Record the scheduled post identity in the publishing record for that account or programme as soon as the scheduling command returns it.

- Record the post identifier, the Page or account, the scheduled date and time with its timezone, the topic or first line of the caption, the media file used, and the state as scheduled.

- Record the identifier before you report the schedule as complete, so a later session can find it without asking the user.

- Treat an identifier returned with an unknown outcome as unconfirmed, and verify the schedule before you record it as scheduled.

## Change a scheduled post from the record

- Find the scheduled post identifier in the publishing record before you reschedule, edit, or cancel a scheduled post.

- Use that identifier with the connector reschedule or cancel command for the scheduled post.

- Update the record with the new scheduled time, the new state, or the cancellation as soon as the command returns.

- Mark the record as published once the post goes out, and keep the identifier until the post has published or the schedule is cancelled.

- Tell the user when no identifier exists in the record, and ask them to find the post in the publishing app before you attempt a change, instead of guessing an identifier.

## Reply and comment as the Page

- Identify the Page that owns the post before you write any comment or reply, and use that Page identity for the comment.

- Reply as the Page with the Facebook connector command `pages comments reply --page-id <id> --post-id <id> [--comment-id <id>] --text <teks>` using the Page identifier and the post identifier from the publishing record.

- Never post a comment or a reply as the personal profile when the work belongs to a Page, even when the Page command is unavailable or the instruction that asked for the comment is vague.

- Skip the comment and report the blocker when the Page command fails or when a group does not allow comments as a Page, instead of switching to the personal profile.

- Read the comment back after you post it and check that the author shown is the Page, then correct a comment posted under the wrong identity by deleting it and reposting it as the Page.

## Place the product link where Facebook keeps it

- Try the native Facebook product tag only with a link on a domain Facebook accepts, such as the affiliate short link, and stop after the platform rejects the URL as not an approved domain instead of retrying the same rejected URL.

- When the native product tag rejects an ordinary store URL, publish the post and then send the product link as the first comment from the owning Page right away, using `pages comments reply --page-id <id> --post-id <id> --text <teks>`.

- Read the first comment back after posting and check that the author shown is the Page and that the link text is complete before you report the post as linked.

- After crossposting a product post to a group, open the crossposted result and check whether the product tag or link actually appears there, because the overlay on the main post does not carry over on its own.

- When the crosspost shows no product link, comment the affiliate link on that crosspost as the Page at once and read it back, instead of assuming the main post link travelled with it.

- Record where the link ended up for each surface, native tag, first Page comment, or crosspost comment, in the publishing record for that post.

## Protect finite stock and scan the horizon

- Count the unscheduled stock and the already scheduled posts for the account before you fill a weekly platform counter, and state both counts in your plan.

- Fill a weekly post counter with light photo, text and poll posts spread across the remaining days, and keep hero Reels and videos at their planned cadence instead of spending them to chase the counter.

- Never report a weekly target as met by burning the finite Reel or video stockpile, because an emptied stockpile breaks the following weeks of planned airings.

- Scan the next seven days of the publishing record for empty slots before you report an account healthy, and list every empty day with its date.

- Produce and schedule a filler batch for any empty day you find, and confirm each filler by read back in the scheduled list before you report the gap closed.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for Page drafts, posts, Reels, scheduling, rescheduling, and cancelling a schedule by post identifier.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep the publishing record in the same workspace location as the content calendar, so scheduled work and later sessions read one source.
