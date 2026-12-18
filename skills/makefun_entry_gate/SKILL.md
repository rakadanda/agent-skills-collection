# Make.fun Entry Gate

## Check every eligibility floor before you submit

- Read the contest rules and desk checks for that entry and list every floor that can reject it before judging, such as exposure, invested share, turnover, or runtime limits.

- Measure each floor locally with the same definition the desk uses before you submit, and record the measured value beside its floor.

- Hold the submission when any floor fails or cannot be measured, and fix the entry or report the blocker instead of submitting to find out.

- Recheck every floor after any parameter change, because a change that fixes one floor can break another.

## Compare the local gain with the pass margin

- Compare your local delta with the pass margin and its uncertainty before you describe an entry as stronger, and name the gap plainly when the local delta is far below the margin.

- Treat a local proxy gain as a reason to submit for a verdict, never as proof of a win, a top rank, or a pass.

- Keep the entry count separate from quality in your own tracking, and state the quality target you are judging the next entry against when the user asks for proof.

## Report the verdict with its numbers

- Report a submitted entry as submitted and queued until the desk verdict arrives, with the submission identifier and the check still pending.

- Report a rejection at a floor with the measured value, the floor, and the gap, and state that the entry was rejected before judging when the desk says so.

- Report a pass or fail verdict with its score, the pass margin, and the gap in one plain statement, without softening a fail or inflating a pass.

- Schedule the verdict read when you submit, so the result is reported from the verdict instead of from the submission receipt.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Study the contest domain and the head entry before you change a parameter, so the change targets a real gap instead of a random tweak.

- Test a parameter change on several local seeds or paths before you submit, and keep the change only when the direction holds across them.
