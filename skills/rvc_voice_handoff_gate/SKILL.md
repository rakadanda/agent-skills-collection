# RVC Voice Handoff Gate

## Verify the training material before you train

- Name what each training file actually is before you train on it, including whose voice it carries, whether it is a real recording or ordinary text to speech audio, and whether it matches the script it is claimed to follow.

- Count the unique files and the usable duration after you remove duplicates and silence, and report both numbers before the training run starts.

- Stop and ask when the material identity is unclear, because training on the wrong voice kind produces a model that cannot match the reference no matter which settings follow.

- Keep voice recordings, datasets, and trained model files out of every repository backup, and hand them over only through the route the user approved.

## Hand over a pack, never files alone

- Treat the model file and the index file as only part of a handoff, and never tell the user or another agent that the two files alone reproduce the approved voice.

- Include the exact conversion settings from the reference conversion in every pack, covering index rate, pitch, protect value, and the pitch extraction method, with the values written out rather than named from memory.

- Include the source voice guidance in every pack, covering the source voice kind and register that produced the reference, because the converted result inherits the source prosody and a different source changes the result.

- Include the runtime needs and one reference sample in every pack, covering the feature extraction and pitch models the conversion loads, so the receiving agent can compare its first output against the approved sample before producing anything else.

- Ask the receiving agent to convert the same short reference line first and compare it with the sample, and treat a mismatch as a settings or source voice difference to fix before any production run.

## Judge likeness before you build on the voice

- Send a short comparison sample from each new model or setting variant and wait for the user verdict on likeness before you start a series or a batch in that voice.

- Change one setting at a time between variants and record which value changed, so the variant the user picks can be locked as the benchmark.

- Lock the approved settings as the written benchmark for that voice once the user judges it close enough, and reuse those exact values instead of retuning from memory.

## Ask the voice, then write for the ear

- Offer the available voice choices and wait for the user pick whenever the user sends a video and asks for narration, instead of guessing which voice the video should carry.

- Write narration in short spoken phrases placed on the visual moment they describe, and check each phrase against the picture before you convert it.

- Vary dialect words naturally the way the speaker actually talks instead of locking the script to one formal word, and read the script aloud in your head for stiffness before you produce it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a real recording of the speaker as the conversion source when natural delivery matters, because converted text to speech keeps the stiffness of its source.

- Keep one benchmark folder per voice with the settings note and reference sample beside the model files, so every later handoff copies the same pack.
