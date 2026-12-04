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

The map also has overlays for **Media** (the photos), **Cameras** (the camera positions) and **Ground Control Points**. Tick each one to show it.

<!-- VERIFY-R2: The layer names differ between app/static/app/js/components/Map.jsx ("Surface Model", "Terrain Model", "Thermal" or "Plant Health") and app/static/app/js/classes/MapTypes.js ("Surface", "Terrain"). Confirm which names the user sees on the final build and use those names here. -->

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

Each layer has an export option. For the surface model, terrain model and index layers, the export lists the data first:

- **GeoTIFF (data values)** saves the elevations (or index values) as numbers. Use it for analysis in GIS software.
- **GeoTIFF (styled image)** saves the coloured picture you see on the map. Use it for display.

For the orthophoto layer, the export lists the usual formats.

<!-- VERIFY-R2: The planned change (WS1.4, view-1) makes the GeoTIFF with data values the default. The current code only lists the data formats first (app/static/app/js/classes/ElevationExport.js). Check which option is selected by default on the final build, and update this section. -->

## The 3D view

Open a completed task's 3D model from the task row, with the **3D Model** button. The 3D view shows the point cloud, and the textured model when the task made one.

A task made with split-merge processing does not produce a textured model. In that case, the 3D view shows the point cloud, and it says: *This task has no textured model, so the point cloud is shown instead.*

The planned Release 2 change also shows a disabled option, **Textured model: not produced**, with the explanation *This task did not produce a textured model. Tasks processed in split-merge mode don't produce one.* Look for it on the final build.

<!-- VERIFY-R2: texturedModelMissingLabel() and texturedModelMissingTitle() exist in app/static/app/js/classes/ModelLoadMessages.js, but no component in app/static/app/js/components/ModelView.jsx calls them. Confirm whether the disabled option is shown, and update this section. -->

If something fails to load, the 3D view shows a message instead of a blank page:

- *The point cloud could not be loaded. Reload the page to try again. If it keeps failing, process the task again.*
- *The textured model could not be loaded. The point cloud is still available. Reload the page to try again.*

## Guided GCPs

Ground control points (GCPs) are real-world positions that you mark in your photos. They help WebODM place the results accurately. Guided GCPs is a workspace for marking them and producing a GCP file.

Open **Guided GCPs** from the task. The workspace has its own page.

<!-- VERIFY-R2: The entry button for Guided GCPs is planned to show only for new or completed tasks, and only to editors (WS1.6, gcp-5). Confirm on the final build where the button appears and who sees it. -->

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

<!-- VERIFY-R2: The Release 2 plan (WS1.6, gcp-3) makes "Fill missing heights" the step before Apply, and adds a message that says how many marks were used. Neither was found in coreplugins/guidedgcp/public/workspace.js. Check on the final build and update this section. -->

### Save, export and apply

1. Save the draft. It keeps your points and marks. The workspace says *Draft saved. You can export or apply it.*
2. Export the GCP file. Nothing is changed in the task, and nothing starts processing.
3. Apply the file to the task. The confirmation asks: *Apply this GCP file to a task? This does not start processing.* After it succeeds, the workspace says: *GCP file applied. Nothing is processing yet: press Submit when you are ready.*
4. Submit the task. Before you submit, the workspace asks you to confirm the processing cost. Then it asks *Submit this task for processing now?*

<!-- VERIFY-R2: The labels of the Save, Export, Apply and Submit controls, and the cost-confirmation checkbox, were not confirmed in coreplugins/guidedgcp/public/workspace.js. Check their names on the final build. -->


<!-- VERIFY-R2: The approved GCP design says Apply on a completed task creates a new partial task that holds the source images and the new GCP file, and leaves the original result untouched. The current workspace message does not say this. Confirm the final behaviour and update this section. -->

If a draft has already been applied and the task has been submitted, the workspace says: *This draft was already applied to a task that has been submitted. Open it from the dashboard to follow its progress.*

## Gaussian splats

A Gaussian splat is a 3D model made of many small shaded points, which you can view in the 3D view. WebODM can train one from the task's images on Lonestar6. Open **Splats** from the task's ⋯ menu. The dialog is titled **Gaussian Splats**, and it has two tabs: **Train** and **Versions**.

<!-- VERIFY-R2: Confirm the splat dialog opens for every completed task on the final build. -->

### Train

**Train on LS6** starts a training run. Before you start, you can choose:

- A **Quality preset**: **Fast**, **Balanced** (the default starting point), or **Best**. If you change any advanced value, the preset becomes **Custom**.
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

The dialog says which versions the next run will remove, before you train. The text is *Keeps the %(count)s newest trained versions, plus pinned and uploaded ones. This run removes %(removes)s.* The count is set by the server, and the default is five.

### Upload a model

**Upload a model** adds a splat model you trained elsewhere as a new version. It needs the task to have a point cloud: *Uploading a splats model requires a point cloud.* If you are not an editor of the task, you cannot upload.

If training on Lonestar6 is not enabled on the server, the Train tab says: *Training on LS6 is not enabled on this server. You can still upload a model under Versions.*

### If your sign-in expires during training

A training run keeps going on Lonestar6 while you are signed out. If your Tapis session expires, the dialog says: *Your Tapis session has expired, so this run cannot be followed or imported until you sign in again.* Choose **Sign in again**. See [While it runs](while-it-runs.md#your-tacc-sign-in-expires).

<!-- VERIFY-R2: The Release 2 plan (WS2.5) adds a cost line before Train: "node · ≤ N h · ~X SU on ALLOCATION", with a warning when the time estimate exceeds the limit. It is not in the current dialog. Check on the final build. -->
