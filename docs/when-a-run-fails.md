# When a run fails

When a task fails, WebODM explains what happened and what to do next. You do not need to open the console to see the advice.

## Read the advice

1. In the dashboard, find the failed task. Its state is **Failed**.
2. Choose the task to expand it.
3. The task shows a warning block with the advice, followed by an **Error details** block.

The advice has two lines:

- A **summary** of what went wrong.
- A **next step** to try.

Some advice also links to a page with more information.

## Find the likely cause

| If the advice says | The likely cause | Go to |
|---|---|---|
| The processing node ran out of memory. | The run needed more memory than the node has. | [Out of memory](#out-of-memory) |
| The job reached its run time limit before processing finished. | The run needed more time than it was given. | [Run time limit](#run-time-limit) |
| The job was refused because of a problem with the compute allocation. | The allocation cannot be charged. | [Allocation problem](#allocation-problem) |
| This task failed because your TACC account has no credential on the processing system yet. | HPC access is not set up. | [No HPC access](#no-hpc-access) |
| ODM could not match the images to each other. | The images do not overlap enough, or are not sharp enough. | [Images did not match](#images-did-not-match) |
| The processing computer's CPU is too old for ODM. | The node does not support ODM. | [Processing computer too old](#processing-computer-too-old) |
| The processing node is missing a program ODM needs. | The node's installation is damaged. | [Damaged installation](#damaged-installation) |
| Part of the processing failed ("Process exited with code 1"). | A processing step stopped. The cause varies. | [Process exited with code 1](#process-exited-with-code-1) |
| Processing stopped with an error that WebODM does not recognise. | The error is not one WebODM has advice for. | [Unrecognised error](#unrecognised-error) |

### Out of memory

The advice says: *The processing node ran out of memory.*

- Use fewer or smaller images, or lower the **Quality** of the point cloud.
- Choose a queue with more memory per node. The **vm-small** queue has 16 cores and 29 GB per node; the **normal** queue has 128 cores and 256 GB per node. If the task ran on **vm-small**, the advice says to edit the task, change the queue in the **Compute** step to **normal**, and restart. If it already ran on a 256 GB node (**normal** or **development**), the advice says so, and the way forward is a lower **Quality** or fewer or smaller images. See [Set up a run](set-up-a-run.md#queues).

### Run time limit

The advice says: *The job reached its run time limit before processing finished.*

- Edit the task, ask for more run time in the **Compute** step, and restart it. The advice names the most the task's queue allows, for example 48 hours on **normal**.
- If the task ran on **development** (2 hours at most), the advice says to choose the **normal** queue instead.
- Or lower the point cloud quality, which shortens the run.

If the console shows both a time-limit message and **Killed**, WebODM treats it as a time limit: the scheduler stops a job that runs out of time.

A run that hits its limit is stopped by the scheduler, and you are charged for the time it used.

### Allocation problem

The advice says: *The job was refused because of a problem with the compute allocation (the account that pays for node time).*

- Ask the owner of your allocation whether it is active and has hours left.
- Or contact the DSO team. See [Getting help](getting-help.md).

The advice links to **About TACC allocations**.

### No HPC access

The advice says: *This task failed because your TACC account has no credential on the processing system yet.*

- Set up HPC access as shown in the banner under the advice. When it is done, the banner says **HPC access is set up. You can now process imagery on Lonestar6.** If you can restart the task, the banner also has a **Restart** button.
- If the banner says the status is unknown, read its message. See [Getting started](getting-started.md#2-set-up-hpc-access).

### Images did not match

The advice says: *ODM could not match the images to each other.*

- Check that you have enough images, that they overlap, and that they are sharp.
- Raise the minimum features option (`min-num-features`) by 25% in **Advanced options** in the **Options** step, and restart. The advice says that raising it by 25% can help. The survey question **Features per photo** in the same step offers a higher choice, **More (20,000)**, that you can also try.

The advice links to **Capturing good images**.

### Processing computer too old

The advice says: *The processing computer's CPU is too old for ODM.*

ODM needs a 64-bit CPU with SSSE3 or newer. Contact the DSO team and ask them to process the task on a different node.

### Damaged installation

The advice says: *The processing node is missing a program ODM needs.*

This points to a damaged installation on the node. Contact the DSO team and send the error details.

### Process exited with code 1

The advice says: *Part of the processing failed ("Process exited with code 1").*

- Open **Task Output** to see which step stopped. Choose **On** under **Task Output:**.
- Sometimes the images are the cause. Sometimes a change to the task options fixes it.
- If the advice shows a link to the ODM task options reference, use it to check the options. The link goes to https://docs.opendronemap.org/arguments/.

### Unrecognised error

The advice says: *Processing stopped with an error that WebODM does not recognise.*

Open **Task Output** and read the last lines. If it is still not clear what went wrong, copy the error details and send them to the DSO team.

## Error details and sending them to support

The **Error details** block shows the error text WebODM recorded for the task. Above it are two buttons:

- **Copy** copies the task name, task ID, processing UUID, the summary, the next step, and the error text. The button changes to **Copied** when it works.
- **Email support (dso@tacc.utexas.edu)** opens an email to the DSO team, with the same text filled in (shortened if it is long; **Copy** keeps all of it). The subject is **WebODM task <ID> failed**.

If there is no error text, the block says **No error text was recorded for this task.**

<!-- VERIFY-R2 (publish): The "More about failed tasks" link is not shown, because USER_GUIDE_FAILURES_URL in app/static/app/js/classes/FailureAdvice.js is empty. Once the guide is published, set it to this guide's failure page, then remove this marker and check the link. -->

## After you fix the problem

Edit the task or restart it. See [Edit and re-run](edit-and-rerun.md).
