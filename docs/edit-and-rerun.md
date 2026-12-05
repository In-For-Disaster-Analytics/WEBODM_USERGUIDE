# Edit and re-run

You can change a task's settings and run it again. This page explains how to choose between saving only, restarting from a stage, and restarting from the beginning, and what WebODM tells you about each.

## Edit a task

1. In the task row, choose **Edit**. The wizard opens with the task's saved settings.
2. Change the outputs, options or compute settings you need. The wizard tells you about each change as you make it.
3. Choose **Review & save** to check the changes, then choose one of the save buttons described below.

The edit form also has **Name**, **Tags** and **Processing Node** fields.

## Choose how to run

When you change a saved task, the wizard works out what the change affects. It then offers one of the buttons below. Each one saves your settings first, then runs.

When the advice recommends a full run, the wizard shows a second button, **Save and restart from the beginning**, next to the partial restart button.

| Button | What it does |
|---|---|
| **Save and restart from %(stage)s** | Re-runs from the named stage, and reuses the earlier results. |
| **Save and re-run the merge** | Re-runs only the merge step. |
| **Save and rebuild surfaces and maps** | Rebuilds the surfaces and maps from the point cloud, then merges. |
| **Save and restart from the beginning** | Re-runs every stage. |
| **Save and run as new version** | Keeps this task's results and runs your changes as a new version. |
| **Save and run as new version, from the beginning** | Runs the new version as a full run. |

If you only want to save the settings without running, use **Save**. The help text explains the difference: *Save only updates this task's settings.*

### Choose a run mode

The **Run mode** choice applies to the restart buttons:

- **New version (keeps this task's results)** keeps the results you have, and creates a new version of the task.
- **Replace this task's results** replaces the results of this task.

The help text says: *The run mode applies to the restart buttons below.*

## What the wizard tells you

After you change a setting, the wizard shows advice. These are the messages you may see, in plain words:

- **Only %(stage)s and later stages need to re-run.** A partial restart is possible. It saves time, because the earlier stages are reused.
- **Only the merge step re-runs (minutes).** This applies to split projects.
- **Each section rebuilds its surface and map from its point cloud, then the merge; dense matching is skipped.** This applies to split projects.
- **This is close to a full run.** The stage you chose is near the start, so a partial restart saves little.
- **Full run: %(option)s changes how the point cloud is built.** The option you changed affects every stage, so the run starts from the beginning.
- **Full run: %(reason)s.** The wizard says why a partial restart is not possible. Examples are *its checkpoint is incomplete* and *no options were changed*.
- **Restart from the beginning to apply these changes.** The changes do not map to a stage.
- **%(from)s cannot be restarted on its own for this task; %(to)s is the earliest stage that can.** The wizard uses the earliest stage that works.
- **Earlier stages must have completed; restarting from the beginning is the safe choice.** This appears when the task failed or was canceled before the stage finished.
- **Existing files for %(outputs)s are not deleted; restart from the beginning if you want the results regenerated without them.** You removed an output. Its old files stay until you restart from the beginning.
- **The saved checkpoint is valid until %(date)s.** A saved checkpoint can be reused until that date.

Changes to the compute plan also count. If you change the queue, node count, run time or allocation, the wizard says so: **%(fields)s changed: restart to apply.** Compute changes apply to any restart, and they do not choose a stage.

## Restart from the task row

The task row has a **Restart** button. Choosing it asks **Are you sure you want to restart this task?** Then it runs every stage from the beginning.

Use the **Restart** menu to see more choices:

- **From %(stage)s** items, for each stage the task can restart from. Use one to re-run from that stage only.
- **Resume Processing**, for a failed or canceled task. It restarts from the last stage the task can restart from.

<!-- VERIFY-R2 (lifecycle flag): Built in Release 2 behind WO_TASK_LIFECYCLE_V2 (default off). With the flag off, "Resume Processing" restarts without a resume check, as described above. When the flag is turned on in production, add: "When you open the Restart menu, WebODM asks Lonestar6 whether the task can resume. If it cannot, Resume Processing is greyed out and says why: Not available: <reason>. If the sign-in the task runs under has expired, Resume Processing stays available and says Sign in again to resume: your Tapis session has expired. (or, for a task someone else started: To resume, the user who started this task needs to sign in again: their Tapis session has expired.)" -->

If a restart is refused, the task shows **Cannot restart task from %(stage)s.** or **Cannot restart task.**

<!-- VERIFY-R2 (lifecycle flag): Built in Release 2 behind WO_TASK_LIFECYCLE_V2 (default off). When the flag is on, a restart from a stage that Lonestar6 refuses keeps the task and its options and shows "Lonestar6 will not resume from <stage>: <reason>. Restart from the beginning to rerun everything." Add that sentence here when the flag is turned on. -->

## Compact a task

**Compact** is in the task's ⋯ menu. It frees disk space by deleting the original images that were used for processing. Maps and models stay in place.

The confirmation says: *Compacting will free disk space by permanently deleting the original images used for processing. It will no longer be possible to restart the task.*

Once a task is compacted, you cannot restart it. The **Restart** button does not appear for a compacted task. Compact only when you no longer need to re-run the task.

## Duplicate a task

**Duplicate** is in the ⋯ menu. It creates a copy of the task. Use it when you want a second set of settings with the same images, instead of changing the original.

## When a partial restart helps

A partial restart saves time when your change only affects the later stages of the run. The wizard names the earliest stage your change needs. Read that message before you choose a button:

- If it says **Only %(stage)s and later stages need to re-run.**, a partial restart is available, and it skips the earlier stages.
- If it says **Full run: ...**, the change reaches the start of the run, so a full run is the only option.

Each stage of the run has its own label in the wizard. For the list of stage names, see the [glossary](reference/glossary.md).
