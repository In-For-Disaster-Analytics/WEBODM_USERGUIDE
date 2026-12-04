# Glossary

Terms you will see in WebODM at TACC, in alphabetical order.

**Allocation.** A TACC project that pays for compute time. Each Lonestar6 run is charged to one allocation. The default is BCS26030 (Open Drone Map Suite). See [Getting started](../getting-started.md#3-know-your-allocation).

**Compact.** A task action that deletes the original images used for processing to save disk space. Maps and models stay. A compacted task cannot be restarted. See [Edit and re-run](../edit-and-rerun.md#compact-a-task).

**Compute plan.** The queue, node count, maximum run time, allocation and SU estimate for a run. See [Set up a run](../set-up-a-run.md#read-the-compute-plan).

**Digital surface model (DSM).** Heights of everything the camera saw, including trees and buildings. WebODM labels it **Surface model (DSM)** in the wizard.

**Digital terrain model (DTM).** Heights of the bare ground. WebODM labels it **Terrain model (DTM)** in the wizard.

**Fast mode.** A quick, lower-quality map built without the point cloud. It uses a coarser surface, about 8x coarser. It is for a quick look only.

**Ground control point (GCP).** A point with a known real-world position that you mark in your photos, so WebODM can place the results accurately. See [Guided GCPs](../outputs-and-viewers.md#guided-gcps).

**Lonestar6 (LS6).** TACC's high-performance computing system. WebODM runs the processing jobs for this deployment on it.

**Node.** A computer that does the processing for a job. On Lonestar6, a job can use one or more nodes. The **Nodes** field in the compute plan sets how many.

**Orthophoto.** A georeferenced 2D map of the whole survey, built from the photos.

**Point cloud.** The dense 3D points that the other outputs are built from. Its quality is the main driver of run time.

**Processing node.** The service that runs a task's processing. The task details show the processing node, and whether it was chosen automatically or manually.

**Processing stages.** The steps WebODM runs, in order. You will see them in restart options and advice. Their names are:

- Load Dataset
- Structure From Motion
- Multi View Stereo
- Point Filtering
- Meshing
- Texturing
- Georeferencing
- DEM
- Orthophoto
- Report
- Postprocess

A restart from a stage re-runs that stage and the ones after it. See [Edit and re-run](../edit-and-rerun.md).

**Project.** A folder that holds related tasks. You can share a project with a public link. See [Share and publish](../share-and-publish.md).

**Queue.** The Lonestar6 line a job waits in before it runs. Each queue has its own limits for run time, nodes and SU cost. The **development** queue has a two-hour limit and short waits. See the queue table in [Set up a run](../set-up-a-run.md#queues).

**Resume.** Continue a run from a saved point, when WebODM says that is possible. See [Edit and re-run](../edit-and-rerun.md).

**Restart.** Run a finished, failed or canceled task again. A restart from the beginning re-runs every stage. A partial restart starts from a later stage.

**SU (service unit).** The unit TACC charges for compute time. The cost of a run is the nodes, times the hours, times the SU rate of the queue. WebODM shows an estimate, which is the most the run can cost. Charges are for the time the job actually uses.

**Splat (Gaussian splat).** A 3D model made of many small shaded points, trained from the task's images. See [Gaussian splats](../outputs-and-viewers.md#gaussian-splats).

**Tapis.** The TACC service that WebODM uses to submit and track Lonestar6 jobs. You do not use Tapis directly. Setting up HPC access creates the credential that Tapis needs for your account. See [Getting started](../getting-started.md#2-set-up-hpc-access).

**Task.** One processing run's settings and images, with its results. A project holds tasks.

**Textured model.** A 3D mesh with photos applied to its surface. A task run in split-merge mode does not produce one.

**Version.** One trained splat in a task's Versions tab. Older versions are removed automatically, except for pinned and uploaded ones. See [Versions](../outputs-and-viewers.md#versions).
