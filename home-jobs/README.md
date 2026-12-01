# Home jobs

A small tracker for all the jobs around the house: touching up paint, plastering a wall, calling a contractor. It shows what you can start right now, what you need to buy first, and what has to wait for another job.

Everything runs in the browser. Jobs are stored in `localStorage`; nothing is sent anywhere.

![Home jobs: open jobs by room, with a job opened on the right](screenshot.png)

## Adding jobs

Type a job in the box at the top and press Enter. Two kinds of tags are picked out of the text:

- `#room` sets the room. Use a hyphen for more than one word: `#kleine-slaapkamer` becomes "kleine slaapkamer". Rooms are matched regardless of case and accents, so `#Woonkamer` and `#woonkamer` are the same room.
- `!size` sets the size. English and Dutch both work, in any case:

| Size | English | Dutch |
|---|---|---|
| Quick (under half an hour) | `!quick` `!q` | `!snel` `!klein` `!s` `!k` |
| Half day | `!halfday` `!h` | `!halvedag` `!hd` |
| Day+ | `!day` `!d` | `!dag` `!groot` `!g` |
| Outsource (someone else does it) | `!outsource` `!o` | `!uitbesteden` `!extern` `!u` `!e` |

An unknown `!word` stays in the title. Without a size, a job is Quick. With more than one `#room`, the last one counts and the others stay in the title.

Example: `muur stucen #woonkamer !dag`.

The chips under the box do the same as the tags: pick a size or room once and every job you add gets it, until you click the chip again. Press `/` anywhere to jump back to the box.

## A job

Click a job to open it. You can edit the title, description, room and size, and add:

- **To buy first**: things you need before you can start.
- **Do after**: other jobs that have to be finished first. A job can wait on several jobs; a loop (A waits on B, B waits on A) is refused.
- **Notes**: a log with a timestamp per note, for calls, quotes and measurements. Notes can be edited and deleted.

The ☆ marks a job as next up: starred jobs are listed first.

## Views

- **Now**: open jobs you can start right away, filtered by size and room.
- **Shopping**: everything left to buy, grouped by job. Tick an item when you have it.
- **Rooms**: all open jobs by room. Blocked jobs are dimmed and say what they are waiting for.

A job is blocked while it has something left to buy or waits on a job that is not done. You never set this yourself. Done jobs are kept in a collapsed **Done** list and can be reopened.

## Backup and moving between browsers

Your jobs only exist in this browser: clearing site data deletes them. **Data** shows all jobs as JSON. Download or copy it as a backup, and paste it (or open the file) in another browser and press **Import** to replace the jobs there. Import asks before it replaces existing jobs, and refuses data with jobs that have no title.
