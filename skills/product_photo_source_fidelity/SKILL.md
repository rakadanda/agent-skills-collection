# Product Photo Source Fidelity

## Establish the source truth first

- Start from a clear photo of the real item the buyer will receive, and keep that source photo unchanged beside every generated or edited version.

- Write a short source checklist before you generate or edit, covering silhouette, neckline, sleeves, closures, pockets, seams, pattern, embroidery motif, embroidery color and placement, fabric type, fabric drape, layer count, opacity, and the exact variant color.

- Mark any checklist item the source photo does not show as unknown instead of filling it from the product name, category, supplier description, or a similar product.

- Stop and ask for a clearer source photo when a selling feature is unknown or the source images disagree with each other.

- Treat a supplier photo as source truth only for the exact variant it shows, and do not transfer details across colors or sizes without a source for that variant.

## Generate or edit without inventing the product

- Carry the source checklist into the generation or edit brief as fixed constraints, and name the details that must not change.

- Change only the background, lighting, pose, or presentation the user approved, and keep the product itself identical to the source.

- Do not add a zipper, button, slit, pocket, lining, inner layer, motif, or accessory that the source does not show, even when the product name suggests that feature.

- Label every generated or materially edited preview as AI edited so the user can tell it from a real product photo.

- Keep the original source file and each candidate version separate so a rejected candidate never overwrites the source.

## Verify side by side before publishing

- Compare the candidate against the source photo item by item using the source checklist, and record a pass, mismatch, or unknown verdict for each item.

- Reject or regenerate any candidate with a mismatch in silhouette, closure, motif, motif color, placement, or variant color, and do not describe it as verified.

- Hold the listing and show the user the source and candidate side by side when any selling feature stays unknown or the comparison is uncertain.

- Publish only a candidate with no mismatch and no unknown selling feature, or the real source photo itself when generation cannot match it.

- Read back the published listing gallery and confirm each variant shows its own verified image before you report the listing complete.

## Apply the same check to generated video ads

- Treat a generated video ad made from a product photo as a product photo for fidelity purposes, and carry the same source checklist into the video generation brief as fixed constraints.

- Lock the fabric type, the layer count, the opacity and the exact variant color from the source into the brief, and name them as details that must not change across scenes.

- Check representative frames from the finished video against the source photo item by item, including whether the fabric reads sheer or opaque and whether inner layers appear or disappear between scenes.

- Reject and regenerate any video whose frames invent a layer, a tier, a closure or a translucency the source does not show, and do not describe it as matching the material.

- Hold the video from posting and show the user the source photo beside a frame grab when any material detail stays uncertain, and post only a video with no mismatch.

## Ground captions, narration, and report claims in the source

- Write every caption and narration line only from what the source photo or video actually shows or says, and trace each brand, product, benefit, and specification noun in the draft back to a source frame, transcript line, or checklist item.

- Name a specific brand or product only when the source names or shows that exact brand or product, and keep the caption neutral and generic to the topic shown when the source refers to no specific brand.

- Hold and rewrite any caption or narration that invents a brand, product, or claim absent from the source instead of showing it as ready, and show the corrected neutral version when the user flags an invented detail.

- Trace every claim in a research report or account study back to a source frame, transcript line, post, or record you actually read, including claims about how a creator earns money or why a format works.

- Name a business model, revenue source, or motive only when the source states or shows it, and mark the claim unknown or leave it out when the source does not settle it.

- Enumerate the points and outputs when you claim a source was studied, checked, or done, and state what is not yet done instead of answering with a one line completeness claim.

## Verify the edited video file before you show it

- Probe every edited video file with `ffprobe` before you show or post it, and confirm a video stream, an audio stream when sound is intended, the expected duration, and `pix_fmt` yuv420p for phone and social playback.

- Decode or play the whole file after the edit, and reject a file that will not open, stalls, or changes duration unexpectedly instead of presenting it for review.

- Run `ffmpeg` silencedetect over the audio track when clips were joined or extended, and reject any unintended silent gap or silent tail before presenting the file.

- Extract frames at the start, the middle, and the end after joining or extending clips, and check the join points for forced slow motion, frozen frames, or incoherent cuts.

- Hold any file that fails a technical check, fix the edit, and recheck the fixed file from the start instead of showing the failed version as a preview.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the supplier for one flat front photo, one back photo, and one close detail photo per variant before a photo batch, because three source views remove most unknown features.

- Use the real source photo with a cleaned background when repeated generation keeps changing the product, since an accurate plain photo sells the item the buyer will actually receive.
