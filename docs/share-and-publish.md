# Share and publish

You can share a task or a project with a link, or publish a task to the CKAN data portal. Sharing and publishing make your data visible to other people. Read this page before you turn either one on.

## Share a task or a project

Open **Share** from the task or project. The window is titled **Share This Task** or **Share This Project**.

Opening the window does not change anything. Sharing stays off until you choose to turn it on.

### Create a public link

1. Choose **Create public link**.
2. Read the message: *A public link lets anyone who has it view the maps and 3D models and download the outputs, without signing in.*
3. Copy the link and send it to the people you choose.

When the link is on, the window says: *Anyone with the link can view the maps and 3D models and download the outputs. Untick to turn the link off.*

To turn the link off, untick the box.

### Allow edits

**Allow edits** lets people with the link change the map overlays and the saved 3D view. The window says: *Anyone with the link can also change map overlays and the saved 3D view.* Leave this off unless you want collaborators to change the view.

<!-- VERIFY-R2: The planned Release 2 change adds a Copy button to the share window (WS0.1). Check on the final build. -->

Embedding the view in another web page is not offered in this release. The embed code is hidden.

## Publish a task to CKAN

CKAN is the DSO data portal. Publishing sends the task to CKAN, so its record can be found and linked from there.

1. Open the **Publish to CKAN** panel for the task.

<!-- VERIFY-R2: The panel is added by the CKAN plugin (coreplugins/ckan/public/CKANPublishPanel.jsx). The task action that opens it was not confirmed in the code read for this draft. Check where it appears on the final build. -->

2. Type a message to the publishing assistant, or press **Send**. Use the message box to correct the details the assistant proposes. The box says: *Type a correction or press Enter to send…*
3. When the assistant has the details ready, read them and choose **Confirm & Publish**.
4. Wait while WebODM publishes. The panel says: *Publishing to CKAN… this may take a minute.*
5. When it succeeds, the panel says **Published ✓** with a link to **View on CKAN →**.

If publishing fails, the panel shows the error after **Error:**.

### Publishing makes the task public

If the task is not public yet, the panel shows a box you must tick before you can confirm. It says:

> Publishing makes this task public: anyone with the CKAN links can open its map and 3D view and download its outputs, without signing in.

**Confirm & Publish** stays disabled until you tick the box. Only tick it when the data can be shared publicly.

<!-- VERIFY-R2: The approved Release 2 plan (WS0.1, share-2) requires editor permission to publish or confirm, and checks that the CKAN thread belongs to you. Confirm on the final build that a viewer cannot publish, and update this section. -->

## Check before you share or publish

- Share only the links you intend to share. Anyone with a public link can view the maps and 3D models and download the outputs, without signing in.
- Turn a link off when you no longer want it shared.
- Publishing is a public release. Check the title, description, and outputs before you confirm.
