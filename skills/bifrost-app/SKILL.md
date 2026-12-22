---
name: bifrost-app
description: Builds a new web app for Bifrost, BI Norwegian Business School's app platform, or checks and fixes an existing app so it runs there. Use when someone mentions Bifrost or deploying an app at BI.
---

# Apps for Bifrost

Bifrost builds and runs small web apps made by staff at BI. The people using this skill are often not developers: explain choices in plain words, and make the technical ones yourself.

## 1. Read the contract first

Fetch the app contract, every time, before you plan or write anything:

https://fde-bifrost-portal-prod-001-hvasddf8fxfxaghz.a01.azurefd.net/app-contract.md

It says what an app must do and what Bifrost refuses, and it changes. Read the whole page, not a summary of it: some fetch tools shorten pages, so use `curl` first if you have a shell. If this skill or your own knowledge disagrees with it, the contract is right.

On claude.ai the shell often has no internet access. Then use your tool for reading web pages, if you have one, and ask it for the full text. If it only opens addresses the user has written, ask the user to reply with the address above, and try again. If that fails too, ask them to open it in a browser and paste the page or attach it as a file. Don't continue without it, and don't work from memory.

## 2. New app or existing one

- Files or a repository that already make an app: go to **Existing app**.
- Otherwise: go to **New app**.

## Administrators and allowed people

Anyone with a BI account can open any app, students and guests included, and Bifrost can't restrict it. So the app itself decides who may do what, on the server. The names below are only suggestions: a list does nothing unless the app's code checks it. Data the contract doesn't allow stays out of the app, with or without a list.

- **Administrators:** a configuration value with email addresses separated by commas, such as `ADMIN_EMAILS`, never in the code. An empty or missing value means no administrators. If the app already keeps roles in its own data, keep them, tied to the user the gateway sends: the value then names only the first administrators.
- **Allowed people,** when the app is only for some: the same kind of value, such as `ALLOWED_EMAILS`. An empty or missing value lets in only the administrators. If the list is too long for a configuration value, keep it in the database, on a page only administrators can open.
- Don't ask for the email addresses: the owner types them in the portal, not in this chat. Ask only whether the app is for some people and whether it needs administrators, and say in the summary which values to fill in.
- Don't show the email address in place of a missing name.

## New app

1. Find out what the app should do, who uses it and what it must remember. If it would store data the contract doesn't allow, or send it somewhere it may not go, say so before you build. Say that anyone with a BI account can open any app, students and guests included, and if it's for a team, ask whether others should be kept out. Ask at most three questions, and only those whose answers change what you build. If you don't get an answer, choose the simplest option, but keep others out of a team's app, and say so in the summary.
2. Pick the simplest kind of app in the contract that does the job:
   - Nothing to save or share between people, and no secrets: a static site or a Vite site.
   - Shared data, a secret such as an API key, knowing who the user is, or keeping some people out: an app with a server. Use what the user knows, else Node with Express or Python with FastAPI.
3. Say in one or two sentences what you'll build and whether it needs the database, then build it. Keep it small: few dependencies, no Docker files, no login of its own. If it has administrators or is only for some people, follow **Administrators and allowed people**.
4. Go to **Check it**.

## Existing app

1. Read the app: how it starts, what it depends on, where it stores data, what personal or confidential data that is, how it signs people in, which addresses, ports, keys and environment variables it uses, and which outside systems it calls. If you have a shell, also try to install and start a copy with the contract's version of Python, Node or .NET: old packages often install and then fail. Leave out the app's real keys and addresses, so the copy can't change live data or send anything.
2. Go through the contract section by section and sort what you find into four lists:
   - **Fits already**
   - **I can fix**, with the change
   - **Works, with limits**, such as one feature that has to go
   - **Can't be fixed here**, with the reason and what the user could do instead, such as a system only reachable inside BI, a framework Bifrost doesn't run, or data the contract doesn't allow in an app, whoever can see it. If only one feature needs that data, the app works with limits, without the feature
3. Show the lists before you change anything. If something on the last list means the app can't run on Bifrost, say so first.
4. With the lists, ask what you need to know before you start:
   - A yes to removing a login or a feature, changing how data is stored or replacing a framework. Updating or swapping a library needs no question.
   - Anyone with a BI account can open the app on Bifrost, students and guests included. Should it be only for some people, and does it need administrators?
   - May everyone who can open it see its users' names and email addresses? Apply the answer to pages and API routes alike.

   Without an answer about access, keep out those the old login kept out, and say so in the summary.
5. Make the fixes, in place and as small as they can be. Keep the app's structure, style and features. Leave the user's original recoverable: work on a branch if there is Git, else on a copy. Report faults the app already had instead of fixing them, unless they stop it from running on Bifrost or let someone see or do what they shouldn't.
   - **Administrators, or only for some people:** follow **Administrators and allowed people**, also in an app that never had a login. A site without a server needs one for this: get a yes first.
   - **A login of its own:** replace it with the user the gateway sends. Keep every rule about who may do what, and check it on the server.
   - **SQLite or files as storage:** move to PostgreSQL through the address Bifrost gives the app. Create the tables at startup, and change what differs, such as true and false stored as 0 and 1, text longer than its column, columns missing from `GROUP BY`, text compared with numbers, lists that rely on an order they don't ask for, and `LIKE`, which ignores case in SQLite but not in PostgreSQL (`ILIKE` does). This moves the code, not the data: say so, and offer a script that loads the old data the contract allows, which the owner runs from their own machine. It must move PostgreSQL's ID counters past the loaded rows.
   - **Keys and passwords in the code:** read them from the environment. Never repeat their values in your answer. Tell the user that a key that has been in the code should be replaced with a new one. For a key only the app uses, such as Flask's `SECRET_KEY`, a password manager can make one.
6. Go to **Check it**.

## Check it

If you have a shell, run the app the way the contract says Bifrost does:

1. Make the zip the user will submit, without the folders the contract names, `.env` files, old database files and uploaded data, then unpack it somewhere new and install and build from that. With Git, commit the changes first, without those files, and use `git archive`, which packs only what is committed. For an app submitted from a repository, use a fresh clone of the branch with the changes.
2. Start it with `PORT` set to another port than its default, and open `/` without any user headers, as Bifrost's own check does.
3. For an app that uses the signed-in user, send the contract's headers with `curl`, also for a user who shouldn't have access, and with the lists of administrators and allowed people empty, with and without headers. The headers are missing on a developer's machine. Never let a missing header count as an administrator or a known user.
4. For an app with a database, test against PostgreSQL in the contract's version, in Docker or installed. Restart the app to see that the data is still there, and send the same change twice at once where that could go wrong.

Fix what fails, make the zip or clone again, and run it again. If you have no shell, go through the same points by reading the code.

Last, go through the contract once more against the finished app.

## Hand it over

End with a short summary:

- What you built or changed.
- What you ran and what you couldn't check. Don't say it works on Bifrost: only a deploy shows that.
- What is left for the user to fix, if anything, and what you assumed.
- Who can open the app: anyone with a BI account, students and guests included, or those on the list.
- How to submit it: sign in to the portal, at the contract's address without `app-contract.md`, and choose a new app. Hand over the zip you tested last. If they submit a repository, the changes must be on its default branch on GitHub first.
- What to fill in there: each configuration value and secret by name, with what it is for, and whether to turn on the database. The user types secrets into the portal, never into this chat.
