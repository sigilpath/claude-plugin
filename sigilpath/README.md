# SigilPath Studio Script Checks

Check NICE CXone **Desktop Studio** scripts from Claude before you import or
deploy them. The plugin adds one skill and connects Claude to the SigilPath
checking service.

## What it does

Give Claude a Studio script export (the `ScriptContainer` XML file) and ask it
to check it. Claude runs three deterministic checks and explains the results:

| Check | Finds |
|---|---|
| Structure validation | Problems that stop a script importing or running: malformed XML, missing or duplicated BEGIN, duplicate ActionIDs, branches that point at actions that do not exist |
| Flow review | Bugs that validation cannot see: SQL built from caller input, missing Default branches, unpaired PAGE and PAGECLOSE, duplicated OnRelease handlers, terminators that do not suit the media type, and similar |
| Coding standards | Readability: default captions, uncommented snippets, canvas layout, script naming |

Findings refer to ActionIDs, so you can find each one on the Studio canvas.
If you ask, Claude will also fix what was found and re-run the checks.

## What it sends and where

- The skill sends the full text of the script you ask about to
  `https://mcp.sigilpath.com/mcp`, the SigilPath checking service. Nothing
  else from your machine or conversation is sent by this plugin.
- The service analyses the script and discards it. It keeps a usage record
  (time, which check ran, script size, number of findings, your account id)
  and never the script body.
- The three tools are read-only. They do not create, change, or store
  scripts. No model runs on the SigilPath side; the checks are fixed rules.
- The plugin runs no local code: it has no hooks, scripts, or local server.

## Install

In Claude Code:

```
/plugin install sigilpath --marketplace sigilpath/claude-plugin
```

## Sign in

The first time Claude uses a SigilPath tool you are asked to sign in. Sign-in
uses OAuth; the plugin never sees or stores a password or key.

## Use

Ask in plain language, for example:

- "Check this Studio script before I import it" (with the XML attached)
- "Review `IB_Sales_Main_Dev.xml` for flow bugs"
- "Fix the errors in this script and re-check it"

## Limits

- Desktop Studio XML exports only, one script per check, up to 2 MB.
- A clean result means the rules found nothing. It is not a test against a
  live CXone environment.

## Support

See https://sigilpath.com for documentation, support, and the privacy policy.

SigilPath is an independent product and is not affiliated with or endorsed by
NICE.
