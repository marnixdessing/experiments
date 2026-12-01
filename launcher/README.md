# Launcher

A quick, keyboard-driven start page for the applications and AWS accounts you open every day. Type a few letters, press Enter, and you are there.

Everything runs in the browser. Your links are stored in `localStorage`; nothing is sent anywhere.

## Usage

Open `index.html`, or browse to `/launcher/` on the published site, and start typing. The search box always has focus, so you can type anywhere on the page.

| Key | Action |
|---|---|
| `Tab` | Complete the name you are typing; with nothing to complete, move through the results |
| `→` | Accept the suggested completion |
| `↑` `↓` `←` `→` | Move through the results |
| `Enter` | Open the match or the selected link; with no match, add a new system with that name |
| `Ctrl`/`Cmd`/`Shift` + `Enter` | Open in the other mode (new tab or same tab) |
| `Esc` | Clear the search |

Toggles in the top bar:

- **auto-open**: open automatically when only one result is left.
- **new tab**: open links in a new tab instead of the current one.

## Systems

A system has a name, a category, optional extra search keywords, and one or more links. Each link can have an environment (`dev`, `accp`, `prod`) and a label (`Admin`, `API`). Add one with **+ Add**, or edit an existing one with the pencil on its card.

The first time you open the launcher it is filled with example systems on `example.nl`. Replace them with your own.

## AWS accounts

**AWS accounts** holds a list of accounts (ID and name) and the roles to open them with. The launcher builds one link per account and role from a URL template, in which `{accountId}` and `{roleName}` are filled in. Set the default roles for all accounts, and add extra roles per account where needed.

The defaults are placeholders: a `myorg.awsapps.com` start URL and the roles `ReadOnlyAccess` and `AdministratorAccess`. Set your own access portal URL and role names in **AWS accounts**.

## Backup and moving between browsers

**Data** shows all your systems, AWS accounts and settings as JSON. Copy it to back up or move to another browser, then paste it there and save.
