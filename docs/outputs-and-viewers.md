# Outputs and viewers

When a run completes, you can view the results in the 2D map and the 3D view, and download them. This page explains the viewers and the tools that work with them. It also covers Guided GCPs, which helps you place ground control points, and Gaussian splats, which you can train from a completed task.

For which outputs to build, see [Set up a run](set-up-a-run.md#choose-outputs).

## The 2D map

Open a completed task's map from the task row, with the **Map** button.

### Layers

The layer panel lists the products you built. Each layer has a checkbox labelled **Show %(name)s on the map**. Tick it to show the layer. Choose the expand control next to a layer to see its options, labelled **Show options for %(name)s**.

Layer options for an image layer can include:

- **Algorithm**, for index layers such as plant health.
- **Bands**, with **Automatic** or a band you pick. If WebODM cannot identify every band, it says so: *Not every band for %(name)s could be automatically identified. Your sensor might not have the proper bands for using this algorithm.*
- **Color**, for elevation layers.
- **Shading**, with **None**, **Normal** or **Extruded**.

The layers are named **Orthophoto**, **Plant Health** (**Thermal** on a thermal survey), **Surface Model** and **Terrain Model**. The buttons above the map use the short names **Surface** and **Terrain**.

The map also has overlays for **Media** (the photos), **Cameras** (the camera positions) and **Ground Control Points**. Tick each one to show it.

### Measure

The **Measure** tool comes from the measure plugin. It can measure:

- A **Linear measurement**, for a path of points. The tool shows the **Path distance**.
- **Area** and **Perimeter**, for a polygon.
- **Volume**, for a polygon. It needs a surface model.

To measure, choose **Create a new measurement**, then add points on the map. The help text is *Start creating a measurement by adding points to the map*. Choose **Finish measurement** when you are done.

For volume, pick the base surface: **Triangulate**, **Plane**, **Average**, **Highest** or **Lowest**.

If the task has no surface model, the volume measurement shows this message:

> No surface model available. From the Dashboard, select this task, press Edit, from the options make sure to check "dsm", then press Restart --> From DEM.

Choose **Export to GeoJSON** to download a measurement.

### Full screen

The map has a full-screen control. Use it to fill the screen with the map, and use the same control to leave full screen.

### Export an elevation layer

Each layer has an export option. For the surface model, terrain model and index layers, the export lists the data first, and the export button saves the first format in the list by default:

- **GeoTIFF (data values)** saves the elevations (or index values) as numbers. It is the default. Use it for analysis in GIS software.
- **GeoTIFF (styled image)** saves the coloured picture you see on the map. Use it for display.

For the orthophoto layer, the export lists the usual formats.

## The 3D view

Open a completed task's 3D model from the task row, with the **3D Model** button. The 3D view shows the point cloud, and the textured model when the task made one.

A task made with split-merge processing does not produce a textured model. In that case, the 3D view shows the point cloud, and it says: *This task has no textured model, so the point cloud is shown instead.*

When the task has no textured model, the 3D view shows a disabled **Textured model: not produced** option. Its tooltip says *This task did not produce a textured model, for example because it was processed in split-merge mode.*

If something fails to load, the 3D view shows a message instead of a blank page:

- *The point cloud could not be loaded. Reload the page to try again. If it keeps failing, process the task again.*
- *The textured model could not be loaded. The point cloud is still available. Reload the page to try again.*

## Guided GCPs

Ground control points (GCPs) are real-world positions that you mark in your photos. They help WebODM place the results accurately. Guided GCPs is a workspace for marking them and producing a GCP file.

Open **Guided GCPs** from the task. The button appears on a new task that has images and has not been submitted, and on a completed task. You see it only if you can change the project. The workspace has its own page.

### How points are added

You can add a point in three ways:

1. **Import a survey CSV.** WebODM shows a preview of the rows before you add them. Choose **Add selected rows**.
2. **Type the coordinates** of a point from a named source.
3. **Pick a point on an external map.** The point is approximate. The workspace says: *Approximate point added from %(basemap)s. Confirm its position and mark it in images.*

Each point has a role. Only independently surveyed points can be checkpoints. The help text says: *Only independently surveyed points can be checkpoints.*

Points from the external map are approximate. The workspace asks you to confirm the approximate-coordinate warning before you apply the file.

### How marks are placed

A mark is the spot in a photo where the point appears.

- Mark a point by clicking it in a photo. The workspace says what each kind of mark means: *Your marks are spots you clicked. Accepted proposals are guesses you approved. Both go into the GCP file.*
- For a task that has finished processing, the workspace uses the camera positions to predict where each point appears. The workspace says so: *This task has finished processing, so its camera positions are used to predict where each point appears in the photos.* Accept the proposals that sit on the right spot, and drag or remove the rest.
- For a task that has not been processed, the workspace suggests photos from their GPS position. Expect to mark more photos by hand.
- With only one mark, proposals are rough. The workspace advises marking the point in a second photo taken from a clearly different angle.

### Height

When a point has no height, use the workspace's height lookup for that point. It looks up the ground height at that point, from the Texas Terrain lidar where it covers the point, or otherwise from this task's own surface model. The workspace says: *Looks up the ground height at this point: Texas Terrain lidar when it covers the point, otherwise this task's own surface model.*

If the ground varies a lot around the point, the workspace warns that the point may be on a roof edge or wall. Choose the height of the surface you clicked, or move the point onto a flat area.

If some control points still have no height, the **Save and process** section lists them and offers **Fill missing heights**. Press it to look up a height for every control point that lacks one. The workspace then reports how many heights it filled. Checkpoints need a height you measured yourself, so type those in by hand. If you apply the file while points still have no height, WebODM asks you to confirm first.

### Save, export and apply

1. Press **Save draft**. It keeps your points and marks. The workspace says *Draft saved. You can export or apply it.*
2. Press **Export GCP file** to download `gcp_list.txt`. Nothing is changed in the task, and nothing starts processing.
3. Press **Apply to task**. The confirmation asks *Apply this GCP file to a task? This does not start processing.* After it succeeds, the workspace says *GCP file applied. Nothing is processing yet: press Submit when you are ready.*
4. Tick the cost box, then press **Submit processing task**. The box says *I understand that submission starts a processing run and may incur compute cost.* The confirmation then asks *Submit this task for processing now?*

If the draft uses approximate coordinates from a map, a box asks you to confirm that they are not surveyed control before you apply.

On a completed task, **Apply to task** does not change the original result. It creates a copy of the task with the same photos and the GCP file added. The workspace reports: *A new task was created with the same photos and the GCP file added. It has not been processed yet, and the original task and its results are unchanged.*

If a draft has already been applied and the task has been submitted, the workspace says: *This draft was already applied to a task that has been submitted. Open it from the dashboard to follow its progress.*

## Gaussian splats

A Gaussian splat is a 3D model made of many small shaded points, which you can view in the 3D view. WebODM can train one from the task's images on Lonestar6. Open **Splats** from the task's ⋯ menu. The menu lists it for every completed task. The dialog is titled **Gaussian Splats**, and it has two tabs: **Train** and **Versions**.

### Train

**Train on LS6** starts a training run. Before you start, you can choose:

- A **Quality preset**: **Fast**, **Balanced** (the default starting point), or **Best**. If you change any advanced value, the preset becomes **Custom**.
- **Show the new version in the 3D view when it is ready**, checked by default. It appears only when the task already has a version in the 3D view. Clear it to keep that version shown; the new one is still kept, and you can show it later with **Make active**. Its tooltip says: *Unchecked, the version shown now stays in the 3D view. You can show the new one later from Versions with Make active.*
- **Node size**, which chooses the Lonestar6 node for training. The choices show their queue, cores and memory. Its help text says: *OpenSplat keeps every training image in memory, so many or large images need a node with more RAM. Larger nodes cost more allocation and can wait longer in the queue.*
- **Advanced** settings:
  - **Iterations**: how many training steps to run.
  - **Maximum image size**: the longest side of the training images, in pixels. `0` keeps the original size.
  - **Color detail**: **Low (1)**, **Medium (2)** or **Full (3)**. Use a lower setting for a smaller model.
  - **Maximum splats**: an upper bound on the number of splats. `0` removes the limit.
  - **Densify until**: the iteration after which no new splats are created. `0` uses the default.
  - **Seed points**: points sampled from the task's point cloud to start the model.
  - **Validate on a held-out photo**: withholds one photo from training and reports the error on it in the console. It is a check, not a setting that changes the model.

The dialog shows an estimate, labelled **Estimated training time: %(time)s (plus queue wait)**. The hint says it is a rough estimate from previous runs on Lonestar6. Time spent waiting in the queue is not included.

While a run is active, the Train tab shows its state. It can show a training log: choose **Show training logs**. **Download logs** saves the full output. The logs are separate from the photogrammetry logs.

### Versions

Each successful training run is kept as a version. The Versions tab lists them with the date, quality, image size and size on disk. For each version you can:

- **View in 3D** opens it in the 3D view.
- **Make active** makes it the version the 3D view shows by default. The active version shows a tick icon with the title **Shown in the 3D view**.
- **Pin** keeps a version when older ones are removed automatically. You can pin only a few versions. The tooltip says: *At most %(count)s versions can be pinned.*
- **Download the trained PLY** downloads the trained point model, for runs that have one.
- **Delete this version** removes it.

The dialog says which versions the next run will remove, before you train. The text is *Keeps the version shown in the 3D view and the %(count)s newest other trained versions, plus pinned and uploaded ones. This run removes %(removes)s.* The count is set by the server, and the default is five. After a run, the version shown is the new one, unless you cleared **Show the new version in the 3D view when it is ready**; then the version shown now stays, and the new run is one of the five, so the text can name a different version.

### Upload a model

**Upload a model** adds a splat model you trained elsewhere as a new version. It needs the task to have a point cloud: *Uploading a splats model requires a point cloud.* If you are not an editor of the task, you cannot upload.

If training on Lonestar6 is not enabled on the server, the Train tab says: *Training on LS6 is not enabled on this server. You can still upload a model under Versions.*

### If your sign-in expires during training

A training run keeps going on Lonestar6 while you are signed out. If your Tapis session expires, the dialog says: *Your Tapis session has expired, so this run cannot be followed or imported until you sign in again.* Choose **Sign in again**. See [While it runs](while-it-runs.md#your-tacc-sign-in-expires).

<!-- VERIFY-R2 (other): The planned cost line before Train ("node · ≤ N h · ~X SU on ALLOCATION", WS2.5) is not built. SplatsDialog.jsx shows only the time estimate. The text above does not describe the cost line. Add it when it ships. -->
