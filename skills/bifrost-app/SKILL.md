---
name: bifrost-app
description: Builds a new web app for Bifrost, BI Norwegian Business School's app platform, or checks and fixes an existing app so it runs there. Use when someone mentions Bifrost or deploying an app at BI.
---

# Apps for Bifrost

Bifrost builds and runs small web apps made by staff at BI. The people using this skill are often not developers: explain choices in plain words, and make the technical ones yourself.

## 1. Read the contract first

Fetch the app contract, every time, before you plan or write anything:

https://fde-bifrost-portal-prod-001-hvasddf8fxfxaghz.a01.azurefd.net/app-contract.md

It says what an app must do and what Bifrost refuses, and it changes. Read the whole page, not a summary of it: some fetch tools shorten pages, so use `curl` if you have a shell. If this skill or your own knowledge disagrees with it, the contract is right.

If you can't fetch it, ask the user to open the address in a browser and paste the page or attach it as a file. Don't continue without it, and don't work from memory.

## 2. New app or existing one

- Files or a repository that already make an app: go to **Existing app**.
- Otherwise: go to **New app**.

## Administrators and allowed people

Keep both as configuration values with email addresses separated by commas, such as `ADMIN_EMAILS`, never in the code. An empty or missing value means no administrators. If the app is only for some people, an empty or missing list lets in only the administrators. Don't show the email address in place of a missing name.

## New app

1. Find out what the app should do, who uses it and what it must remember. Everyone at BI can open any app, so if it's for a team, ask whether others should be kept out. Ask at most three questions, and only those whose answers change what you build. If you don't get an answer, choose the simplest option and say so in the summary.
2. Pick the simplest kind of app in the contract that does the job:
   - Nothing to save or share between people, and no secrets: a static site or a Vite site.
   - Shared data, a secret such as an API key, or knowing who the user is: an app with a server. Use what the user knows, else Node with Express or Python with FastAPI.
3. Say in one or two sentences what you'll build and whether it needs the database, then build it. Keep it small: few dependencies, no Docker files, no login of its own.
4. Go to **Check it**.

## Existing app

1. Read the app: how it starts, what it depends on, where it stores data, how it signs people in, which addresses, ports, keys and environment variables it uses, and which outside systems it calls. If you have a shell, also try to install and start a copy: old packages often install and then fail.
2. Go through the contract section by section and sort what you find into three lists:
   - **Fits already**
   - **I can fix**, with the change
   - **Works, with limits**, such as one feature that has to go
   - **Can't be fixed here**, with the reason and what the user could do instead, such as a system only reachable inside BI, or a framework Bifrost doesn't run
3. Show the lists before you change anything. If something on the last list means the app can't run on Bifrost, say so first.
4. Get a yes before you remove a login or a feature, change how data is stored or replace a framework. Updating or swapping a library needs no question. Report faults the app already had instead of fixing them.
5. Make the fixes, in place and as small as they can be. Keep the app's structure, style and features. Leave the user's original recoverable: work on a branch if there is Git, else on a copy.
   - **A login of its own:** replace it with the user the gateway sends. Keep every rule about who may do what, and check it on the server. If the login decided who could open the app at all, tell the user that everyone at BI can open it on Bifrost, and add a list of allowed people if they want one. Ask also whether everyone may see the personal data in it, such as email addresses. Apply the answer to pages and API routes alike.
   - **SQLite or files as storage:** move to PostgreSQL through the address Bifrost gives the app. Create the tables at startup, and change what differs: true and false stored as 0 and 1, text longer than its column, columns missing from `GROUP BY`, text compared with numbers, and lists that rely on an order they don't ask for. This moves the code, not the data: say so, and offer a script that loads the old data, which the owner runs from their own machine.
   - **Keys and passwords in the code:** read them from the environment. Tell the user that a key that has been in the code should be replaced with a new one. For a key the app only uses itself, such as Flask's `SECRET_KEY`, a password manager can make one. Never repeat its value in your answer.
6. Go to **Check it**.

## Check it

If you have a shell, run the app the way the contract says Bifrost does:

1. Make the zip first if the app is submitted as one, with `git archive` if there is Git, then unpack it and install and build from that. Otherwise use a clean copy, without folders the contract leaves out.
2. Start it with `PORT` set to another port than its default, and open `/` without any user headers, as Bifrost's own check does.
3. For an app that uses the signed-in user, send the contract's headers with `curl`, also for a user who shouldn't have access. The headers are missing on a developer's machine. Never let a missing header count as an administrator or a known user.
4. For an app with a database, test against PostgreSQL in the contract's version, in Docker or installed. Restart the app to see that the data is still there, and send the same change twice at once where that could go wrong.

Fix what fails and run it again. If you have no shell, go through the same points by reading the code.

Last, go through the contract once more against the finished app.

## Hand it over

End with a short summary:

- What you built or changed.
- What you ran and what you couldn't check. Don't say it works on Bifrost: only a deploy shows that.
- What is left for the user to fix, if anything, and what you assumed.
- Who can open the app: everyone at BI, or those on the list.
- How to submit it: sign in to the portal, at the contract's address without `app-contract.md`, and choose a new app. A zip must leave out the folders the contract names. Make the zip if you can.
- What to fill in there: each configuration value and secret by name, with what it is for, and whether to turn on the database. The user types secrets into the portal, never into this chat.
