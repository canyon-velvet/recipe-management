# Changelog

What changed in each release, for the people using the app. The version is in `VERSION` and at the foot of the
account menu; releasing is in [docs/deploy.md](docs/deploy.md#numbering-a-release). Versions follow
[semantic versioning](https://semver.org): a new feature raises the middle number (1.1.0), a fix the last (1.0.1).

## Unreleased

- Security: the startup cache (bootsnap) is updated so it ignores cache files that another user could have
  planted to run code as the app.
- Security: the library that reads HTML (nokogiri) is updated for a flaw where crafted text could make it use a lot
  of memory. In the app, only a signed-in user's own assistant messages reach it, and their length limit keeps it small.
- Security: the library Rails' HTML cleaner uses to read styles (crass) is updated for a flaw that could let
  crafted styles slip past its checks.

## 1.2.0 (2026-12-02)

- Put a recipe's ingredients in order: ⇅ Reorder in the form lets you drag them, as the steps already could.
- Fixed: a recipe's ingredients keep their order. Before, changing an ingredient's amount could move it to the end
  of the list.
- Security: Ruby is updated to 3.4.13, which fixes seven flaws, several of which could let an attacker run code on
  the server.
- Security: the web server (Puma) is updated for several security fixes, among them how it writes request data to
  its logs, and it now refuses some malformed requests.
- Security: the library that reads requests and file uploads (Rack) is updated for five security fixes, two of
  which could let a crafted request slow the server down.
- Security: the library behind the app's live updates (websocket-driver) is updated for a critical flaw, where a
  crafted message could garble the messages it carries or slow the server down.

## 1.1.0 (2026-11-08)

- Dark mode: the app turns a warm espresso brown when your phone or computer is set to dark. Or choose Light or Dark
  for all day, under Appearance in the account menu.

## 1.0.0 (2026-11-06)

The first numbered release: the app as it is today.

- Import a recipe from a link, a YouTube video, screenshots or its text. Claude tidies it up, and it waits in the
  Draft box to be reviewed and saved. Recipes can also be typed in by hand.
- Each recipe has its own icon, chosen beside its name, or a colourful placeholder.
- Browse recipes by tag from the sidebar, or search by name, ingredient or source. Add tags of your own.
- Plan the week's meals, and get the grocery list for free, grouped by aisle in shopping order. Tick off what you
  already have; it stays ticked as the week's recipes change.
- Ask the assistant (✦) what to cook: it recommends from your own recipes, imports links you paste, and remembers
  preferences such as "we're vegetarian".
- Share a recipe by link. Sign-up is by invitation. The app is in English and Chinese.
