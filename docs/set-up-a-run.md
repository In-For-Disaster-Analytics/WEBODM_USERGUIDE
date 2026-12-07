# Set up a run

A run is one processing job for one task. This page covers the steps for a Lonestar6 run: the wizard, the outputs and quality you choose, and the compute plan that decides the queue, nodes, run time and cost.

Before you start, make sure [HPC access is set up](getting-started.md#2-set-up-hpc-access).

For creating a project, uploading images and other general steps, see the upstream WebODM guide at https://docs.webodm.org.

## 1. Create the task and check the images

Create a task in a project and upload your images. Then open the wizard to choose the settings for the run.

A task that is ready to start shows **Start Processing** in its row. Choosing it asks **Have all images been uploaded?** first. Only choose it when every image is in.

## 2. Work through the wizard

The wizard has up to four steps. Use **Next** and **Back** to move between them.

| Step | What you decide |
|---|---|
| **Outputs** | Which products WebODM builds |
| **Options** | Survey questions, and any advanced options |
| **Compute** | Queue, nodes, run time and allocation. Shown only when the processing node is a Lonestar6 node |
| **Review** | A plain-language summary. Then **Start Processing** |

When you change a saved task, the last step is **Review & save** instead of Start. See [Edit and re-run](edit-and-rerun.md).

### Choose outputs

The **Outputs** step asks **Which outputs do you want?** Tick each product you need. Each one has a short description:

- **Orthophoto (map)**: a georeferenced 2D map of the whole survey.
- **Surface model (DSM)**: heights of everything the camera saw, including trees and buildings.
- **Terrain model (DTM)**: heights of the bare ground. Ground points are classified first, which adds time.
- **Point cloud**: the dense 3D points everything else is built from. Its quality is the main driver of run time.
- **3D textured model**: a textured mesh.
- **PDF report**: a quality report for the survey.
- **Web map tiles** and **3D tiles**: only when the processing node offers them.

Some outputs need others. If you tick one that needs another, the wizard ticks the other too and says **Also ticked %(outputs)s, which %(output)s needs.** If you untick an output that another output needs, the wizard stops and says **%(output)s is needed by %(dependents)s. Untick those first.**

To start from a saved set of choices, choose **Start from a preset…**, then pick a preset from the **Choose a preset…** list.

**Fast mode.** If you untick **Point cloud**, the map is built from a coarser surface, about 8x coarser. The wizard then shows **Fast mode: on**, with the text *Lower quality, for a quick look only.* Use Fast mode to check a survey quickly, not for final results.

### Answer the survey questions

The **Options** step asks about the survey. The questions and their defaults are:

- **What camera took the photos?** Lens type: **Detect from the images** (recommended), **Fisheye**, or **360° camera**.
- **How hard should ODM work to align the photos?** Feature quality (**Medium**, **High** (recommended), **Ultra**) and features per photo (**Standard (10,000)**, recommended, or **More (20,000)**). Try the higher setting when areas fail to align. It takes longer.
- **What should happen at the edges of the survey?** **Trim 3 m** (recommended) or **Keep everything**. Whether to limit the area to where the photos were taken (**Yes** is recommended).
- **How will you use the files?** **Cloud-optimised GeoTIFF** (recommended) or **Plain GeoTIFF**.

For the imagery question, **Are these multispectral or thermal images?** choose **No**, or one of the two calibration options.

Choose **Advanced options** only if you know the ODM option you want. The step says: *Every other ODM option, for experienced users.*

### Choose quality and run time

The **Quality** setting for the point cloud changes how long the run takes:

| Quality | What the wizard says |
|---|---|
| Lowest | Quickest and roughest. |
| Low | **Recommended** for a first run. |
| Medium | ODM's own default. |
| High | Slow. On vm-small it may run out of time. |
| Ultra | Slowest. Needs a full compute node, so small jobs move off vm-small. |

<!-- VERIFY-R2 (other): RUNTIME_FACTORS in ComputeRecommender.js are all 1.0, so the run-time numbers are not yet measured (calibration #38). The wording matches ComputePlanText.js. The longer-run-time suggestion for quality above Low is in the code. Confirm on the final build, and update this section when #38 is complete. -->

The wizard warns that higher quality takes longer. It says: *ODM's guide says each step up can take about 4 times as long in the dense point cloud stage, which is one part of the run. The run time recommendation does not include this yet, so plan on a longer run time.*

For quality above Low, the wizard suggests a longer run time as a safer first try. The suggestion is capped at the longest run the queue allows. If the suggestion already uses the queue's limit, the wizard says that the quality may need more time than the queue allows.

Plan for two or three runs to find settings that work for a dataset. The wizard says: *Start with the recommendation; if a run is killed for time, edit the task, raise the run time or lower the quality, and restart.*

### Read the compute plan

The **Compute** step shows the plan WebODM recommends for your settings, and lets you change it.

- **Allocation**: the TACC project that will be charged for this run. The help text says *The TACC project that will be charged for this run.* If none is selected yet, the list shows **Choose an allocation…**.
- **Queue**: the Lonestar6 queue the job runs in.
- **Nodes**: how many nodes the job uses.
- **Max run time (hours)**: the longest the job may run. The field shows the time in minutes as well.

The plan line reads like this: **normal queue, 1 node(s), 2 h (up to ~X SU on BCS26030)**. The SU figure is an estimate of the most the run can cost:

> SU estimate = nodes × max run time (hours) × SU per node-hour, rounded up to 0.1

The help text under the run time says: *Runs that exceed the maximum run time are killed by the scheduler; charges are for wall time actually used.* So a run that finishes early costs less than the estimate.

Use the buttons to change the plan:

- **Adjust** opens the queue, node and run-time fields.
- **Use recommended** and **Reset to recommended** return to the recommended plan.
- **Use previous** appears when you edit a task. It restores the queue, nodes and run time from the last run.

If the processing node offers no allocation for your account, the step says **No active TACC allocation is available for your account on this processing node.** If you don't have an allocation, contact dso@tacc.utexas.edu about collaborating. See [Getting started](getting-started.md#3-know-your-allocation).

If WebODM cannot load your allocations, the step says **Could not load your TACC allocations.** Choose **Retry**.

#### Queues

The queue choices depend on the processing node. The values below come from the WebODM queue catalog. They are the limits WebODM checks your plan against.

<!-- VERIFY-R2 (other): Checked on 2026-12-04 against the TACC Lonestar6 User Guide, "Production Queues" (Table 5, page last updated 16 Nov 2026). The guide confirms the max run time, max nodes and SU per node-hour for each queue above, and 128 cores for normal and development. It does not state memory per node, so the 256 GB (normal) and 29 GB (vm-small) figures, from HpcQueueCatalog.js and used in the out-of-memory advice, are unconfirmed. Confirm them, and the queues the deployed processing node offers, before publishing. -->


| Queue | Max run time | Max nodes | SU per node-hour | Notes |
|---|---|---|---|---|
| vm-small | 48 h | 1 | 0.143 | Shared node, 16 cores. For small jobs. |
| development | 2 h | 8 | 1 | Short queue waits. A good first try. |
| normal | 48 h | 64 | 1 | Longer jobs. |
| gpu-a100-small | 48 h | 1 | 1.5 | GPU queue. |
| gpu-a100-dev | 2 h | 2 | 3 | GPU queue, short runs. |
| gpu-a100 | 48 h | 8 | 3 | GPU queue. |
| gpu-h100 | 48 h | 1 | 6 | GPU queue. |

WebODM lowers your plan if it exceeds a limit, and tells you. For example:

- **The %(queue)s queue allows at most %(maxTime)s per job; the run time was reduced from %(requestedTime)s.**
- **At most %(maxNodes)s node(s) can be used on %(queue)s with this processing node; reduced from %(requested)s.**

Ultra quality on vm-small moves the job to development, or to normal when the node does not offer development. The wizard says so.

When a GPU queue is available on the node, the wizard says: *A GPU queue (%(queues)s) is available on this node. Feature extraction can be faster there, at 1.5–6× the SU rate.*

The recommendation is sized by the processing node for your number of images. If you select more images than the node is set up for, the wizard warns that the run may be rejected or time out.

### Review and start

The **Review** step lists your settings in plain language: outputs, imagery, the compute plan with its allocation, and the processing node. Settings that the processing node does not offer are listed under **Not offered by this node**, and they are not sent.

You can also choose **Save as preset** to keep the settings for later. Then choose **Start Processing**.

WebODM chooses the processing node for you, in this order:

1. When you edit a task, the node the task already uses, if that node is still available.
2. The registered default processing node. New tasks start there.
3. For a new task, the node you used last in this browser.
4. A Tapis-backed node, which is one that offers a TACC allocation.
5. The node with the shortest queue. If two nodes have the same queue, the one with the lower node ID is used.

The choice is never random.

After you start, the task row shows the state. See [While it runs](while-it-runs.md).
