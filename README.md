# bifrost-app

A Claude skill that builds a new app for Bifrost, BI's app platform, or checks an existing one and fixes what it can. It reads Bifrost's app contract from the portal each time, so it needs no update when the rules change.

## Install

**Claude Code:**

```
/plugin marketplace add bi-norwegian-business-school-apps/bifrost-app
/plugin install bifrost-app@bifrost
```

**claude.ai:** download `bifrost-app.zip` from the [latest release](https://github.com/bi-norwegian-business-school-apps/bifrost-app/releases/latest) and upload it as a skill in the settings.

## Use

Ask for what you want, such as "Build a Bifrost app where my team can book the meeting room" or "Make this app ready for Bifrost".

If Claude can't open the contract itself, it asks you to paste it.

## Release

Raise `version` in `.claude-plugin/plugin.json`, merge, then:

```
git archive --format=zip -o bifrost-app.zip HEAD:skills bifrost-app
gh release create v<version> bifrost-app.zip
```
