# Roblox Vehicle Prototype Playtest

## Guide the hands-on Studio session

- Give one concrete click or one file at a time when the user is inside Roblox Studio, and wait for the verdict or screenshot before the next step.

- Name every version in plain words with its exact values, such as the first setting, the second setting, or v3, so a revert is one word from the user.

- Swap back to the named version at once on a terse verdict, without arguing for the newer setting.

- Keep the last version the user judged playable saved and published, and never overwrite it with an untested replacement before Play proves the replacement drives well.

- Let the user set the stop for the session, and record the next step before closing.

## Check geometry and forces before tuning numbers

- Inspect the obstacle profile first when a vehicle flips on contact, because a square upright bump acts as a small wall rather than a mound the wheel can climb.

- Verify each wheel cylinder axis against the direction of travel before changing weight, because a wheel turned from its true axle cannot roll the vehicle up and over.

- Confirm the drive force has a way to lift the vehicle over the obstacle profile, through wheel contact, a climb force that follows the profile, or nose pitch, before raising speed to force the climb.

- Check the input route when a drive key does not respond, and prefer the seat throttle and steer values the engine already reads over a separate keyboard script that may never see the key.

- Check spawn orientation and centre of mass when the vehicle starts tilted or flips on the first obstacle, before blaming the tuning values.

- Stop the weight and speed loop after two reversals between flipping and failing to climb, and diagnose the geometry, axle, and force model instead of sending another number change.

## Tune one variable per playtest

- Change one value per paste, such as speed, density, or bump height, and state the old value, the new value, and the one test to run.

- Ask for the smallest decisive test first, such as the first bump taken slowly, before a full track run judges the change.

- Record each version with its values and the user verdict in the project notes, so the next session starts from the chosen setting rather than from memory.

- Ship a reset or upright recovery with the first drivable version, so one flip does not end the playtest.

- List exactly which old scripts and models to delete when a replacement file supersedes them, and have the replacement clean its own leftovers where it safely can.

## Sequence the build after the drive feel

- Prove the vehicle drives well over the full obstacle set before adding coins, upgrades, or any monetisation.

- Add progress counting in the output or on screen with the first scoring feature, so a playtest verdict rests on obstacles cleared rather than on feel alone.

- Report an untested fix as untested with the exact paste and Play steps, and keep the feature queue behind its playtest verdict.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Roblox Creator Documentation](https://create.roblox.com/docs) for the current class and property behaviour behind seats, physics movers, and Luau input. Carry the exact class or property name into the browser task and verify its current behaviour there before writing it into a script.

## Alternatives for better results

- Prototype on a short track with a few bumps at the final heights before generating the full set, so geometry and axle faults surface in one short Play run.

- Keep a known good vehicle from a proven pattern as the comparison when a custom vehicle keeps flipping, and copy its axle, seat, and force arrangement rather than tuning blind.
