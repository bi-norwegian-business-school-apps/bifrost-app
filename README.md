# bifrost-app

A Claude skill that builds a new app for Bifrost, BI's app platform, or checks an existing one and fixes what it can. It reads Bifrost's app contract from the portal each time, so it needs no update when the rules change.

## Install

**Claude Code:**

```
/plugin marketplace add bi-norwegian-business-school-apps/bifrost-app
/plugin install bifrost-app@bifrost
```

To get new versions automatically, run `/plugin`, choose Marketplaces and then `bifrost`, and turn on auto-update.

**claude.ai:** download [bifrost-app.zip](https://github.com/bi-norwegian-business-school-apps/bifrost-app/releases/latest/download/bifrost-app.zip). Choose Plugins in the sidebar, then Add and Upload plugin. If you have Customize in the sidebar instead, choose it, then Skills, +, Create skill and Upload a skill. Code execution must be on, which an administrator at BI may have to do. To update, download the zip file and upload it again.

## Use

Ask for what you want, such as "Build a Bifrost app where my team can book the meeting room" or "Make this app ready for Bifrost".

If Claude can't open the contract itself, it asks you to send its address or paste the page.

## Release

Raise `version` in `.claude-plugin/plugin.json` and merge. The `Release` workflow then builds the zip for claude.ai and publishes the release. A merge that doesn't raise the version publishes nothing.
