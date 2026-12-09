Pick an activity and keep doing it while you're away. Come back later and collect what you gathered.

## Commands

| Command | What it does |
| --- | --- |
| `/idle` | |
| &nbsp;&nbsp;└ `start <activity>` | Start doing Forage, Fish, Tend the Farm or Chop Wood while away |
| &nbsp;&nbsp;└ `status` | See what's ready and your time limit (only you can see this) |
| &nbsp;&nbsp;└ `claim` | Collect everything that's ready |
| &nbsp;&nbsp;└ `stop [forfeit]` | Stop, collecting anything that's ready |

## How it works

- You finish one **batch** every **30 minutes** (Tend the Farm: every **hour**).
- Idle uses **no energy**.
- Each batch gives the same items as the normal command, but only **half the skill XP** and **no Aether Shards**. Playing yourself is always better.
- Leftover time carries over. Claim after 50 minutes and you get 1 batch, and the extra 20 minutes count toward the next one.
- You can only idle one activity at a time. Use `/idle stop` to switch.
- You can still play normally while idling.

## Time limit

Time only adds up to a limit. After that it's lost, so check in and `/idle claim`. The limit grows with your level (the total of your skill levels, see [[Skills and Levels]]).

| Level | Limit |
| --- | --- |
| 0 (start) | 30 minutes |
| 6 | 1 hour |
| 25 | 1½ hours |
| 50 | 2 hours |
| 100 | 3 hours |
| 150 | 4 hours |
| 200 | 5 hours |
| 250 | 6 hours |
| 300 | 8 hours |

## Rules still apply

The level, location and tool you need for an activity are checked when you start **and** when you claim. For example, if you idle Chop Wood and then travel back to the Village, you can't claim until you go back to Whisperwood Grove. Your time is kept until then.

If you'd rather move on, `/idle stop forfeit:True` stops anyway and leaves the unclaimed batches behind.