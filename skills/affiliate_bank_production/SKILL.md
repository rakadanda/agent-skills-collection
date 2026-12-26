# Affiliate Bank Production

## Produce the first artifact before reporting progress

- Produce the first bank video for the day before you report the bank, the queue, or the framework as ready or progressing.

- Report a bank as a count of produced videos that passed QC and are waiting unscheduled, per account, never as a count of planned products, folders, or batches.

- Name the exact blocker and the next production step when the produced count is zero, and keep bank production at the front of the PC window queue ahead of lower value queued work while the produced count is still below the day target the user ordered.

- Log each produced, QC failed, and filter rejected item in the bank log on the day it happens so the nightly report reads from the log instead of memory.

- Prepare the next bank batch in idle time outside the PC window, including reference research, prompts, and captions, instead of waiting for the next PC slot when the preparation needs no PC browser.

- Find reference products wherever the user allows, including outside Shopee, and keep the affiliate link as the verified own Shopee link for that exact product.

- Plan each day production to use the full daily generation allowance the user ordered, currently 5 videos per day, instead of letting the allowance lapse while the bank is below target.

## Select hero products from dashboard proof

- Read each candidate in the Shopee affiliate dashboard on the PC browser and record the price, the XTRA commission total, the rating, and the proven sales count from that listing before you select it.

- Reject a candidate whose proven sales count is zero or in single digits even when its commission is high, and replace it with a proven seller of the same kind instead of building a video around an unproven listing.

- Treat a proven sales count in the thousands as proven for bank selection.

- Keep the standing filters of XTRA commission total at least 10 percent and price at least Rp50,000 unless the user changes them, and record the filter verdict per product.

- Execute a batch the user supplies and orders run as picked exactly as picked, flagging any item under the standing filters once with its numbers, then ordering the batch by rupiah commission and saving overflow past the daily generation allowance for the next day instead of relitigating his pick.

## Harvest the user's own affiliate link

- Create the affiliate link in the Shopee affiliate offer dashboard for the exact selected product, and verify the link carries the user's own affiliate parameters before you use it.

- Return to the Shopee main page and pause briefly like a human visitor when the offer page shows a traffic verification, then retry the same product instead of switching to a web research link or a direct product page link.

- Open the offer list or the exact product detail address directly after a full human pause when clicks inside the verification page retrigger it, because a direct address can load the list and detail for reading while category, search, pagination, and create link clicks may still trigger verification.

- Make one create link attempt per product after that pause, and stop on a fresh verification page instead of clicking through it repeatedly, because repeated action clicks keep the block alive and burn the PC window.

- Stop retrying after repeated traffic blocks on the same product and report the blocker once with the product title, instead of asking the user for links one product at a time.

- Accept a link harvest the user supplies as the link source for that batch, verify each link against its product title, and record which products still have no link.

- Never invent an affiliate link, reuse another person's link, or post a video whose link was not verified for that exact product.

## Produce and gate each bank video

- Turn the product image into a storyboard in ChatGPT first, then let Flow connect the storyboard scenes into the video, and never prompt Flow directly without that storyboard step.

- Write the listing image details exactly into the storyboard brief when the browser cannot upload the product image to ChatGPT or Flow, report that substitution in the batch report, and apply stricter visual QC because a written description drifts more than the real photo.

- Apply a mid batch production correction to the videos not yet generated and keep finished QC passed videos as they are unless the user orders a remake, so a correction does not waste the daily generation allowance on work already done.

- Carry the source checklist and the locked material details into the generation brief, and apply the `product_photo_source_fidelity` check to the finished video before you post it.

- Apply the `ai_label_prepublish_gate` check in the platform upload flow for every bank video, and verify the native label on read back before you count the video as posted.

- Check the paid partnership control in the same composer before you schedule an affiliate Reel, because the native Reel composer can carry the AI label without a paid partnership option while another route can lack the AI label, and hold the video from scheduling until a route carries both labels or the user orders it scheduled anyway, reporting a missing label plainly instead of counting that video complete.

- Schedule a day batch apart at spaced times even when the videos go to different Pages, and never publish the whole batch at once, because a simultaneous blast reads as spam.

- Place the verified affiliate link as the first Page comment only after its own video has aired at its scheduled time, using the `social_publishing_scheduled_ids` placement rule, read it back as the Page, and recheck every group crosspost for the link before you count that video complete.

- Hold any video that fails a fidelity, technical, label, or link check from posting, and record the failure reason in the bank log instead of counting it as produced stock.

- Treat a photo picker that only the user can operate as a single product blocker, never a whole batch blocker, and prepare every other product in the batch, its storyboard brief, caption, and schedule slot, while that pick waits.

- Surface the picker pick early in the PC window with one tab open, the exact product named, and the file to choose, and state plainly that the produced count is still zero until he picks, instead of letting the task time out parked and reporting the stall hours later.

## Report the bank with numbers

- Report each night per account the produced count that passed QC, the count posted that day with its link verified, and the count rejected by filter or QC with the reason.

- State the shortfall against the day target plainly when production fell behind, with the blocker that caused it, instead of reporting preparation work as production progress.

- Report a zero production day in that night report and again in the next morning report with the produced count stated as zero, so the user never has to ask whether yesterday production happened.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for Page posts, Reels, scheduling, rescheduling, and cancelling a schedule by post identifier.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Shopee Affiliate offer page](https://affiliate.shopee.co.id/offer/product_offer) for verifying a selected product and creating the user's own affiliate link for it on the PC browser. Carry the exact product title into the browser task and verify the commission, the proven sales count, and the link parameters it returns.

## Alternatives for better results

- Fill the share of the daily quota beyond the Flow credit limit with slideshow videos made from the real product photos, and name the format honestly instead of stopping production at the credit limit.

- Keep the bank log and the production queue in one workspace folder per account so the nightly report and the next production run read one source.

- Open the workspace SOP at `~/workspace/bank-konten-afiliasi/SOP-IKLAN-SINEMATIK.md` for the storyboard, Flow prompt, credit split, and caption detail behind these gates.
