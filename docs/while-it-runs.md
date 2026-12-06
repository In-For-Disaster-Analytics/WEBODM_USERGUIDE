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

While a run is processing, the row shows its progress. When the run reports a percentage, the row shows it as text and as a progress bar.

The row also says when it last refreshed, for example **Updated 20 s ago**. If the last refresh is more than a minute old, or refreshes keep failing, it shows **Not updating. Last updated 3 min ago**, with the time since the last good refresh, instead.

## Queue waits

On Lonestar6, a job waits in a queue until the system has room for it. The wait can be long, sometimes hours. The wait depends on the queue and on how busy the system is. The **development** queue has short waits and a two-hour limit, so it suits a first try. See the queue table in [Set up a run](set-up-a-run.md#queues).

You can leave the page while the run waits, and check the task row later.

The task row shows where the job is on Lonestar6, for example **Lonestar6: waiting in the queue**, **Lonestar6: running** or **Lonestar6: saving the results**. The expanded task also shows **Queue:** and **Submitted:** with the queue and the time the job was sent. If you can edit the project, it also shows **Lonestar6 job** and the job ID. If WebODM cannot read the state, it shows the last one it read: **Last known:** followed by the state and the time it was read.

## See the console

To read what the processing is doing, switch on the console. In the expanded task, **Task Output:** has two buttons, **On** and **Off**. With **On**, the task shows the processing output. The console is the same output you see in [When a run fails](when-a-run-fails.md).

## Leave the page and come back

Runs keep going after you sign out. You do not need to keep the page open. When you sign in again, the task shows its current state. Before your session ends, WebODM warns you: **Your Tapis session will expire in N minute(s). You will be logged out when it expires. Runs already on Lonestar6 keep running after you sign out. Sign in again to restart or resume a run.**

If the page is open in a tab you are not looking at when a task finishes, fails or is canceled, the tab title starts with ● and names the task, for example **● Survey 2 finished**. If you have already allowed notifications for this site in your browser, a notification also appears. WebODM does not ask for that permission itself. The title goes back to normal when you return to the tab.

## Your TACC sign-in expires

Your TACC sign-in has a limited life. When it expires, WebODM cannot act for you on Lonestar6. You may see these messages:

- **Your TACC sign-in has expired. Please log out and log in again.** This appears in the HPC access banner.
- **Your Tapis session has expired, so this run cannot be followed or imported until you sign in again.** This appears for a splat training run. Choose **Sign in again** to continue.
- **This task needs a Tapis login. Sign in again, then restart or resume the task.** This appears on a task when you start, restart or resume it without a usable TACC sign-in. The task keeps its status. It does not fail.

Sign out and sign in again with TACC. Then restart or resume the task, if it needs it. If the run does not move on after you sign in again, contact the DSO team. See [Getting help](getting-help.md).

A task that is already running keeps running on Lonestar6 when your sign-in expires. If the processing service will not report on the task meanwhile, the task keeps its status and shows **Request not accepted**: *The processing node did not accept a request for this task. The task status is unchanged.* WebODM asks again later.

### A task that stopped reporting

If the processing service has not reported on a queued or processing Lonestar6 task for 10 minutes, the row says **Not reporting since <time>**. The expanded task says *Lonestar6 has not reported on this task since <time>. The job may have ended, for example at its time limit. WebODM keeps checking. If this does not change, write to <support address>.* Only the task's owner and people who can edit the project see this.

The task keeps its status meanwhile: WebODM does not fail a task only because the service did not answer. When the service finds that the job's worker has stopped answering for about an hour, it fails the task with *Tapis job <id> stopped answering for N minutes, so its worker was removed. The job most likely reached its time limit. Check the job in Tapis.* If a long run keeps reaching its time limit, see [Run time limit](when-a-run-fails.md#run-time-limit).


## Cancel a run

You can cancel a queued or processing task from the task row, with **Cancel**. WebODM asks you to confirm, and the message depends on the state:

- A task that runs on Lonestar6: **Cancel this task? This asks Lonestar6 to stop the job. Its place in the queue is lost once it stops.**
- A task that has not been sent yet: **Cancel this task? It will not be sent for processing.**

Canceling loses the place in the queue. A processing run also loses the work done so far, so cancel only when you do not need the run.

While Lonestar6 has not yet confirmed that the job stopped, the row says **Cancel requested**. If Lonestar6 has not confirmed the stop after 15 minutes, the row says **Could not confirm that the job stopped.** The DSO team can then check the job and mark the task canceled; it then shows **Canceled by staff. Check job <id> in Tapis.** If the cancel needs your sign-in, the row says **Sign in to finish cancel**: sign in to Tapis again to finish the cancel. The cancel stays requested meanwhile.

If the job had already stopped with an error before the cancel reached it, the task is marked **Canceled** with *Canceled (the job had already stopped with an error): <error>*. The job's last output is still in the console.

> **Note.** A task shows **Canceled** only after the processing node confirms the cancel. Until then the row shows **Cancel requested**, and the expanded task says *Cancel requested. Lonestar6 has not confirmed that the job stopped. The cancel is sent again until it does.* Today the processing node can confirm a cancel before a Lonestar6 job that has not started on a worker has stopped. So a task marked **Canceled** may still have a running Lonestar6 job. If you need to be sure the job has stopped, contact the DSO team with the task name and ID. See [Getting help](getting-help.md).

## Stop a splat training run

A splat training run has its own **Stop training…** button in the Splats dialog. The button asks you to confirm: **Stop this training run? It was submitted %(time)s ago. Stopping ends the Lonestar6 job, and this run will not produce a model.** Choose **Stop training** to stop it, or **Keep training** to continue.

A training run shows these states while it runs: **Preparing splats**, **Submitting splats to LS6**, **Splats queued on LS6**, **Training splats**, **Finalizing splats**, **Converting splats**. The dialog shows **Training %(done)s / %(total)s** while the model trains.

See [Outputs and viewers](outputs-and-viewers.md#gaussian-splats) for the splat settings.
