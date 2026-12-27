# Material Estimate Sanity Gate

## Source every coefficient before it enters a total

- Give every need coefficient a named source in its item note, such as a standard work analysis, a manufacturer coverage sheet, or a measured field rate the user confirmed.

- Mark any coefficient without such a source as a field estimate in the item note, and keep it out of a customer facing total until the user accepts that estimate.

- Answer plainly which parts are sourced and which are estimated when the user asks whether a calculator is research or guesswork, separating real prices from unverified formulas.

- Verify the price unit before you multiply, checking whether the catalogue price is per sheet, per box, per square metre, per bag, or per length, and compare it with the market range for that unit when the total looks off.

- Store a unit price and a bulk price as separate prices and never derive one from the other, because bulk buying is cheaper per piece and a converted bulk total overstates the job by half or more.

- Match the price form to the buy form, pricing a wall package at the per cubic bulk price and keeping the per piece price only for small patch buying, and ask the user for a missing bulk price by variant instead of converting the unit price.

- Propagate a corrected price to every surface that shows it in the same sitting, such as the script, the calculator, the till package, and the cloud version, and verify each surface so the user never has to ask for them to be synced.

- Check the input unit the same way, because an input read as packages of ten square metres when the user entered square metres multiplies the whole estimate.

## Build the default as the realistic job, not the maximum job

- Set the default package to the standard realistic scope a buyer is closing on, and put frame, accessories, waterproofing, doors, fixtures, and other optionals off by default behind explicit choices.

- Count wall tile on the wet area at a chosen height instead of full height all round, and let tile and granite size be a buyer choice with its own price per size.

- Subtract door and window openings from wall and tile areas, and offer the door itself as a priced option rather than silently including or omitting it.

- Keep waste mandatory with a 5 percent editable default, apply it once from net need to need after waste and then round once to the buy unit, and show net need, need after waste, and buy suggestion as separate layers so waste is never added again after rounding and rounding never hides inside the headline total.

- Keep a contingency reserve mandatory and separate from waste in a full estimate, with a 5 percent editable default on materials plus labour, shown on its own line in the summary, print, and message versions instead of folded into material quantities.

- Keep the package list to the core store packages first, grouped in a dropdown when it grows, and add exotic packages only when the user asks for them in that sitting.

## Sanity check the total per square metre before showing it

- Divide every package total by its area and show the rate per square metre beside the total, so an inflated result is visible at a glance.

- Recompute sheet goods from effective coverage after overlap, not nominal sheet area, and state sheets needed, effective coverage per sheet, and sheet cost before accessories.

- Compare the result with a cheaper material for the same area when the headline total surprises, so the buyer sees whether the material or the arithmetic is expensive.

- Test each changed package on a small and a typical size and report the before and after totals with the rate per square metre before you call the fix done.

- Treat a total the user will show a buyer as unproven until it passes that per square metre check, and say which assumption is still a field estimate.

## Show the buyer only the final price

- Let the user override a unit price in place for closing, keep that override visible to the user alone, and show the buyer only the final price with no changed price label and no store price beside it, because a visible changed price invites the buyer to negotiate down again.

- Preserve the pricing strategy the user stated, including a bait item priced to draw buyers and items deliberately priced above market, instead of normalising every price to market.

## Grow the calculator on initiative within its mandate

- Propose the natural next stage of a calculator the user has mandated you to keep developing, such as growing a material list into a full estimate with labour, a combined material recap, a staged shopping schedule, and a printed total, and build it inside that mandate for his verdict instead of waiting for him to name each stage.

- Research editable wage presets by region from named sources when the estimate tool is meant for users beyond one locality, and ask the user for a local rate only when research cannot settle it, instead of blocking a global tool on one local number.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep a worked example per package with its area, total, and rate per square metre, so the next edit can be checked against a known sane result in seconds.

- Ask the user once for the field rates only they know, such as local wet area height or frame spacing, instead of guessing those defaults package by package, and keep wage presets on the researched regional route above rather than asking him for those.
