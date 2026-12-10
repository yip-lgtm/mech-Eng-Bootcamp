# Bootcamp Quick Log Skill

`bootcamp_log.py` records a short bootcamp update in `progress_log.txt`. Its detailed mode also attempts to update the matching week row in `progress.md`. This page documents the existing script; it does not replace the 24-week curriculum map in [`../README.md`](../README.md).

`bootcamp_log.py` currently hard-codes both output files to `/app/data-intelligence-architect/ire-bootcamp/24_Week_Weekend_Bootcamp/`. That legacy path is not this repository’s checkout path. Before logging from another environment, inspect and configure `LOG_FILE` and `PROGRESS_MD` in the Python file for that environment. The script creates the log parent directory, but it does not create `progress.md` or remap the legacy path automatically.

## Quick entry

From the `skill/` directory, pass a short note as positional text:

```bash
python3 bootcamp_log.py "Week 3: completed MAEG3050; compared two PID gains"
```

The script infers the week from its configured start date, `2026-06-13`, using seven-day blocks. For dates before the start it returns week `0`; after 24 blocks it returns week `25` with completed status. Quick mode writes a timestamped line to the log. Within weeks 1–24, the line includes `[Week N]`.

The date rule is elapsed-day arithmetic, not an ISO calendar week number: if `d` is the date and `s` is the start date, `week = floor((d - s).days / 7) + 1`. Python’s `date` subtraction returns a `timedelta`; the script uses its `.days` value [1].

## Detailed entry

Use `--week` to select the row to update. Supply at least one of `--courses`, `--sim`, `--blocker`, or `--feeling` to create descriptive note text:

```bash
python3 bootcamp_log.py --week 3 \
  --courses MAEG3050,MAEG2020 \
  --sim "PID tuning: Kp 2.0 to 2.4" \
  --blocker "encoder noise" \
  --feeling 8 \
  --status 🟡
```

The log entry combines supplied fields, for example `Courses: MAEG3050,MAEG2020 | Sim: PID tuning: Kp 2.0 to 2.4 | Block: encoder noise | Feel: 8/10`. `--status` accepts a status string; the script does not validate it. The progress updater only replaces a matching row whose existing status is `⬜`, `🟡`, or `✅`, and whose date follows `YYYY-MM-DD`. If the row or `progress.md` is absent, the log is still written and the updater prints a warning.

`--feeling` is recorded as text followed by `/10`; enter a value from 1 to 10 for consistent self-tracking. Week numbers are not range-checked. Detailed mode without an explicit week uses the inferred week only when it is 1–24; otherwise it prints a warning and does not log.

## View recent entries

```bash
python3 bootcamp_log.py --show
```

This prints up to the last 10 lines from the configured log file. If the file does not exist, it reports that there are no logs yet. To see supported examples printed by the script, run it with no arguments.

## Log format and review routine

Each log line begins with local system time formatted as `YYYY-MM-DD HH:MM:SS`. When a week number is provided, the script writes:

```text
[2026-06-20 14:30:00] [Week 2] Courses: MAEG2020 | Sim: planar arm kinematics
```

After a study block, record the course anchor, what you actually tested, one measured result with units, any blocker, and the next action. Keep the log factual: distinguish a simulated result from a physical measurement. A useful entry might be `Week 2: MAEG2020; FK test at q=[0,0,0] gave x=0.42 m; next check joint limits`. Replace example values with observations from your own run.

The code creates a dated string with `datetime.strftime`; the format codes are documented by Python’s official `datetime` reference [1]. The sample timestamp above is illustrative, not a claim about a stored entry.

## Data flow

```mermaid
flowchart TD
    A[Study session] --> B{Choose mode}
    B -->|Quick text| C[Infer week from start date]
    B -->|Detailed flags| D[Build course and activity note]
    C --> E[Append timestamped log line]
    D --> E
    D --> F{Matching progress row?}
    F -->|Yes| G[Replace status and notes]
    F -->|No| H[Print warning]
    E --> I[Review next action]
    G --> I
    H --> I
```

## Related files

- [`bootcamp_log.py`](bootcamp_log.py) implements quick logging, detailed fields, week inference, and recent-log display.
- [`../progress_log.txt`](../progress_log.txt) is the repository’s tracked example/log file; the script’s current hard-coded path may point elsewhere.
- [`../progress.md`](../progress.md) contains the weekly progress table. Detailed mode updates it only when a matching row is present.
- [`bootcamp_weekly.py`](bootcamp_weekly.py) and [`bootcamp_sunday_summary.py`](bootcamp_sunday_summary.py) support the separate reminder and Sunday-summary workflows.
- [`CRON_SETUP.md`](CRON_SETUP.md) documents scheduled invocation; confirm its environment paths before use.

## Safe use and limits

The helper writes files and does not provide a dry-run option. Quick mode appends to the configured log. Detailed mode appends first, then may rewrite `progress.md` if its row pattern matches. Use a copy or version-control diff when testing detailed updates. Do not treat `--status` as a safety or validation control; it is inserted into the matched progress row as supplied.

## References

[1]: https://docs.python.org/3/library/datetime.html "Python datetime — Basic date and time types"
