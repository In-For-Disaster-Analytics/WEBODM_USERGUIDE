# While it runs

After you start a run, WebODM sends the job to Lonestar6, where it waits in a queue and then processes your images. This page explains what each state means, why a run can wait for a long time, and what happens when you leave the page.

## Task states

The task row shows one state at a time.

| State | What it means |
|---|---|
| **Queued** | WebODM has accepted the task and it is waiting to run. On Lonestar6, the job may be waiting in the queue. |
| **Processing** | The job is running. |
| **Completed** | The run finished. The outputs you chose are ready to view. |
| **Failed** | The run stopped with an error. See [When a run fails](when-a-run-fails.md). |
| **Canceled** | The run was canceled. See the note on cancelling below. |

Before a run starts, the row can also show:

- **Set a processing node**, when no node is chosen yet.
- **Waiting for a node...**, when no node has taken the task yet.
- **Waiting to start processing...**
- **Sending images to processing node**, while the images are sent.

While a run is processing, the row shows its progress.

<!-- VERIFY-R2: Release 2 (WS1.8) plans to show progress as a percentage in text, with an accessible progress bar and a live region, and to show "updated N min ago" when the status has not refreshed. None of these were found in the current TaskListItem.jsx. Check on the final build and update this section. -->

## Queue waits

On Lonestar6, a job waits in a queue until the system has room for it. The wait can be long, sometimes hours. The wait depends on the queue and on how busy the system is. The **development** queue has short waits and a two-hour limit, so it suits a first try. See the queue table in [Set up a run](set-up-a-run.md#queues).

You can leave the page while the run waits, and check the task row later.

<!-- VERIFY-R2: Release 2 (WS0.6) plans a task row that shows the Lonestar6 queue and the time the job was submitted, for example "Waiting in LS6 normal queue since 14:02". Not found in the current code. Check on the final build. -->

## See the console

To read what the processing is doing, switch on the console. In the expanded task, **Task Output:** has two buttons, **On** and **Off**. With **On**, the task shows the processing output. The console is the same output you see in [When a run fails](when-a-run-fails.md).

## Leave the page and come back

Runs keep going after you sign out. You do not need to keep the page open. When you sign in again, the task shows its current state.

<!-- VERIFY-R2: The session notice that says runs keep going after sign-out is planned for Release 2 (WS0.6). Confirm the final wording on the build. The behaviour itself was confirmed by the maintainer on 2026-12-04. -->

Release 2 also plans a notice when a run completes: the browser tab title changes, and a browser notification appears if you allowed notifications. The notice appears only while the page is open. <!-- VERIFY-R2: Completion notice (WS0.6) is not found in the current code. Confirm it exists on the final build before keeping this sentence. -->

## Your TACC sign-in expires

Your TACC sign-in has a limited life. When it expires, WebODM cannot act for you on Lonestar6. You may see these messages:

- **Your TACC sign-in has expired. Please log out and log in again.** This appears in the HPC access banner.
- **Your Tapis session has expired, so this run cannot be followed or imported until you sign in again.** This appears for a splat training run. Choose **Sign in again** to continue.

Sign out and sign in again with TACC. If the run does not move on after you sign in again, contact the DSO team. See [Getting help](getting-help.md).

<!-- VERIFY-R2: The approved task-lifecycle plan (2026-12-04) does not define a hold for ordinary tasks when the TACC sign-in expires. The Release 2 plan calls for holding a task in that case. Confirm the final behaviour for an ordinary task before describing it here. -->

## Cancel a run

You can cancel a queued or processing task from the task row, with **Cancel**. WebODM asks you to confirm, and the message depends on the state:

- Queued: **Cancel this task? This stops the Lonestar6 job; its place in the queue is lost.**
- Processing: **Cancel this task? This stops the Lonestar6 job; the work done so far and its place in the queue are lost.**

Canceling loses the place in the queue. A processing run also loses the work done so far, so cancel only when you do not need the run.

<!-- VERIFY-R2: On the current build, WebODM can show Canceled before the Lonestar6 job has stopped, because the cancel is not confirmed by Lonestar6. The Release 2 task-lifecycle release (flag WO_TASK_LIFECYCLE_V2, default off) shows "Cancel requested" until the job is confirmed stopped, and gives up after about 15 minutes with a message that asks for staff help. Check the final build. Until it is confirmed, keep this warning. -->

> **Note.** Until the task-lifecycle release is live, a task marked **Canceled** may still have a running Lonestar6 job. If you cancel a run and need to be sure the job has stopped, contact the DSO team with the task name and ID. See [Getting help](getting-help.md).

## Stop a splat training run

A splat training run has its own **Stop training…** button in the Splats dialog. The button asks you to confirm: **Stop this training run? It was submitted %(time)s ago. Stopping ends the Lonestar6 job, and this run will not produce a model.** Choose **Stop training** to stop it, or **Keep training** to continue.

A training run shows these states while it runs: **Preparing splats**, **Submitting splats to LS6**, **Splats queued on LS6**, **Training splats**, **Finalizing splats**, **Converting splats**. The dialog shows **Training %(done)s / %(total)s** while the model trains.

See [Outputs and viewers](outputs-and-viewers.md#gaussian-splats) for the splat settings.
