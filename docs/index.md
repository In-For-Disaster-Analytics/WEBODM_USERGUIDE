# WebODM at TACC

This site is a guide to WebODM at TACC, the drone-imagery processing service run by the DSO team at the Texas Advanced Computing Center (TACC). You upload photos from a drone survey, choose the outputs you want, and WebODM processes them. The heavy processing runs on TACC's Lonestar6 system, so each run uses time from a TACC allocation.

The service is at https://webodm.tacc.utexas.edu.

## Who this is for

Researchers, students and their collaborators who process drone imagery. You know your field. You do not need to know photogrammetry options, batch queues or Tapis to get started, and this guide explains the parts you will see.

If you manage the server or merge upstream releases, this guide is not for you.

## What you need

- A TACC account.
- An active Lonestar6 allocation. A run is charged to an allocation, measured in service units (SUs). The default allocation is BCS26030 (Open Drone Map Suite). If you are not on it, ask the allocation owner to add you. See [Getting started](getting-started.md).

## What is in this guide

Read the pages in order the first time. After that, use them as reference.

1. [Getting started](getting-started.md): sign in with TACC and set up HPC access.
2. [Set up a run](set-up-a-run.md): create a task, choose outputs and quality, and check the compute plan.
3. [While it runs](while-it-runs.md): read the task states, deal with queue waits, and leave the page.
4. [When a run fails](when-a-run-fails.md): read the advice WebODM shows and what to do for each kind of failure.
5. [Edit and re-run](edit-and-rerun.md): change settings and restart without losing your work.
6. [Outputs and viewers](outputs-and-viewers.md): use the 2D map, the 3D view, Guided GCPs and Gaussian splats.
7. [Share and publish](share-and-publish.md): share a task or project, and publish to CKAN.
8. [Getting help](getting-help.md): contact the DSO team with the details they need.
9. [Glossary](reference/glossary.md): the terms used in the application.

## General WebODM features

For how to create projects, upload images and use general processing options, see the upstream WebODM documentation at https://docs.webodm.org. This guide covers only what is specific to the TACC deployment.
