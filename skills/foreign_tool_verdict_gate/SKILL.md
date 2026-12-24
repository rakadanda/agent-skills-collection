# Foreign Tool Verdict Gate

## Read the official source before you give a verdict

- Read the tool's official documentation, repository, and pricing or category list before you describe it as usable, paid, free, or installable.

- Name what the tool actually does in plain words from that source, and separate the categories that need no paid key or account from the categories that do.

- Say the tool is not yet checked when you have not read those sources, instead of giving a usable or paid verdict from its name, headline, or a social post about it.

- Correct a wrong verdict in the same conversation as soon as a source read contradicts it, and name the category you got wrong instead of repeating the verdict more softly.

## Check fit before you install or test

- Check licence terms, install scripts, network endpoints, and resource needs against this machine before you recommend an install, and name the risk in plain words.

- Treat a static security audit and a usability verdict as separate checks, and complete both before you recommend a foreign tool for the user work.

- Test a foreign tool only in an isolated local install with paid keys, accounts, and auto update disabled when the user approves a small test, and keep it isolated and out of production when the test shows it does not do the job.

- Keep the existing working route as the default when a tool test is inconclusive, instead of replacing it on a promising headline.

## Compare overlaps before you install a skill

- Search the existing skill catalog first, and when an incoming skill overlaps one already installed, compare their content side by side even though a version exists, then keep the better one or merge the stronger parts into it.

- Strip paid MCP dependencies and executables from an incoming skill before installing it, and keep the free local method that remains.

- Re-evaluate skills the user sent earlier and you skipped when the user asks for that pass, inventorying them from your records and comparing each against what is installed, and never reopen a skill or topic the user closed themselves.

- Report how many were installed, merged, and skipped with the reason for each overlap decision, instead of reporting only a total count.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading a tool repository, its licence, and its install files before you judge it.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run one smallest free task end to end before you judge a tool category usable, and report the actual output file instead of the tool promise.

- Compare a foreign tool with the existing route on the same small task, and keep the existing route when the tool adds no verified gain.
