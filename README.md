# ogsm-online-cli

`ogsm` is a command line client for the actions and comments of an
[OGSM.online](https://ogsm.online) tenant, built on its v3 API. It is a single
Ruby script that only uses the standard library, so it needs Ruby 3.1 or newer
and nothing else.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/toolsfactory-nl/ogsm-online-cli/main/bin/ogsm -o /usr/local/bin/ogsm
chmod +x /usr/local/bin/ogsm
```

Or clone the repository and put `bin/ogsm` on your `PATH`.

## Sign in

`ogsm` signs in with a personal API token. Create one in OGSM.online under
**My settings**, in the *Personal API tokens* section (the tenant needs the API
enabled). Pick *Read and write* to create and change actions and comments; a
*Read only* token can only list them. The token is shown once, so copy it
straight away.

```bash
ogsm --url=tenant.ogsm.online login
```

This asks for the token without echoing it. You can also pipe it in, or pass
`--token TOKEN` (which ends up in your shell history). The token is checked
against the tenant first; the url is then saved to
`$XDG_CONFIG_HOME/ogsm-online/settings.json` and the token to
`credentials.json` next to it (mode 0600), so later commands need neither.

In CI or a cloud agent, set both environment variables instead; nothing is
then read from or written to disk:

```bash
export OGSM_URL=tenant.ogsm.online
export OGSM_TOKEN=...
```

When the tenant refuses the token (revoked, expired, or a token from the old
email and password login), `ogsm` stops and says so: create a new personal
token and run `ogsm login` again or update `OGSM_TOKEN`. A change with a read
only token stops with a message that the token is read only.

## Commands

Every command prints JSON.

```bash
ogsm list --canvas-id ID
ogsm statuses
ogsm create --canvas-id ID --title TITLE [--description TEXT | --description-file PATH] [--strategy-id ID] [--due DATE] [--start DATE] [--list STATUS] [--assignee USER_ID] [--labels "name1,name2"]
ogsm update ACTION_ID [--title TITLE] [--description TEXT | --description-file PATH] [--due DATE] [--list STATUS] [--assignee USER_ID] [--labels "name1,name2"]
ogsm comments ACTION_ID
ogsm comment-create ACTION_ID (--content CONTENT | --content-file PATH)
ogsm comment-update ACTION_ID COMMENT_ID (--content CONTENT | --content-file PATH)
ogsm comment-delete ACTION_ID COMMENT_ID
ogsm delete ID [ID...] [--canvas-id ID] [--kind KIND]
ogsm objective-create --canvas-id ID --title TITLE [card options]
ogsm objective-update OBJECTIVE_ID [--title TITLE] [card options]
ogsm goal-create --canvas-id ID --title TITLE [--parent-id GOAL_ID] [card options] [measure options]
ogsm goal-update GOAL_ID [--title TITLE] [card options] [measure options]
ogsm strategy-create --canvas-id ID --title TITLE [card options]
ogsm strategy-update STRATEGY_ID [--title TITLE] [card options]
ogsm indicator-create --canvas-id ID --title TITLE --parent-id STRATEGY_OR_INDICATOR_ID [card options] [measure options]
ogsm indicator-update INDICATOR_ID [--title TITLE] [card options] [measure options]
ogsm login [--token TOKEN]
ogsm logout
```

Card options are `--description TEXT | --description-file PATH`,
`--assignee USER_ID` and `--labels "name1,name2"`. Measure options are
`--target-unit UNIT`, `--chart-vertical-min NUMBER`, `--aggregation-method
METHOD` (`sum`, `average`, `min`, `max`, `median`, `none`, `sum_per_quarter`,
`average_per_quarter`, `sum_per_year`, `average_per_year`) and `--chart-type
TYPE` (`individual`, `quarter_average`, `quarter_sum`, `year_average`,
`year_sum`).

Objectives and strategies have no parent. A goal can sit under another goal
on the same canvas, and a sub goal inherits its target unit. An indicator
sits under a strategy or another indicator. The update commands only change
fields; they do not move a card to another parent.

`comment-delete` only removes your own comments; it prints
`{"deleted": COMMENT_ID}`.

## Deleting cards

Cards (objectives, goals, strategies, indicators and actions) cannot be
deleted through the API or the connectors. `ogsm delete ID [ID...]` deletes
nothing and sends no delete request: it only reads. It looks the cards up and
prints, for each card, a link to it in OGSM.online, where you delete it
yourself (it then goes to *Deleted items*). It exits with code 3, so scripts
and agents notice.

```bash
ogsm delete 1201 1202 --canvas-id 1 --kind goal
```

```json
{"deleted":[],
 "not_deleted":[{"id":1201,"kind":"goal","title":"Increase customer satisfaction",
                 "canvas":{"id":1,"name":"Company"},
                 "url":"https://tenant.ogsm.online/ogsm/relations/RELATION_ID"}],
 "not_found":[1202],
 "message":"I did not delete these items: ..."}
```

With `--canvas-id` it links only to that OGSM. Without it, a card on several
OGSMs gets one link per OGSM, with the OGSM's name. Each kind has its own ids,
so the same number can be an objective and an action. `--kind` (`objective`,
`goal`, `strategy`, `indicator` or `action`) limits the search to one kind and
makes it faster; without it every OGSM is searched and every match is listed.
Ids that are not found (on that OGSM) are listed under `not_found`. An OGSM
whose cards cannot be read is skipped with a warning on stderr.

The `message` is ready to show to the user: in Dutch when `OGSM_LOCALE` (or
else `LC_ALL`, `LC_MESSAGES` or `LANG`, skipping `C` and `POSIX`) starts with
`nl`, in English otherwise.

`--list` takes a status id, a status name or a base list key (`backlog`,
`todo`, `doing`, `done`); `ogsm statuses` shows the statuses your tenant uses.

## Images

Descriptions and comments are HTML. To embed an image, give an `<img>` a
base64 data URI as its `src`; OGSM.online stores it as an attachment. PNG,
JPEG, GIF, WebP and HEIC are accepted, up to 10 MB each and 10 per request.
An optional `data-filename` attribute names the file.

Such markup quickly outgrows a command line argument, so read it from a file
with `--description-file` or `--content-file`, or from stdin by passing `-`:

```bash
{ printf '<p>The new dashboard:</p><img src="data:image/png;base64,'; base64 < shot.png | tr -d '\n'; printf '">'; } |
  ogsm comment-create 123 --content-file -
```

## License

[ISC](LICENSE)
