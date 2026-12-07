# Getting started

Before your first run, sign in with TACC and set up HPC access. WebODM cannot start a Lonestar6 job until both are done.

## 1. Sign in with TACC

1. Open https://webodm.tacc.utexas.edu.
2. On the sign-in page, choose **Sign in with TACC**.
3. Sign in with your TACC account.

If you don't have a TACC account, request one at https://accounts.tacc.utexas.edu/register. The sign-in page links there too.

After you sign in, you land on the dashboard.

## 2. Set up HPC access

Before WebODM can run jobs for you on Lonestar6, your TACC account needs a credential on each system the job uses. WebODM asks TACC (Tapis) to create it for you.

1. In the left menu, choose **HPC access**. The page checks three things: **TACC sign-in**, **Job access on each system**, and **Allocation**. Each check shows **Ready**, **Needs action** or **Couldn't check**. Choose **Check again** to re-check. The dashboard also shows a banner when access is missing or cannot be confirmed.
2. Read the status. Two results are possible:
   - **Your TACC account is not yet set up to run jobs on Lonestar6 from WebODM.** The banner lists the systems where access is missing, under **Missing access on:**.
   - **HPC access is set up. You can now process imagery on Lonestar6.** This message appears when setup finishes. You can start runs.
3. If access is missing, choose **Set up HPC access**. The banner explains that TACC creates an SSH key for your account on each listed system. It takes a few seconds and only needs to happen once.
4. Wait until the status shows **HPC access is set up.**

If the banner shows an error instead, read the message. Use **Retry** to try again. The messages you may see include:

- **Your TACC sign-in has expired. Please log out and log in again.** Sign out, then sign in again with TACC.
- **Your TACC account does not appear to have access to Lonestar6.** You need an active allocation before WebODM can set this up.
- **Could not confirm HPC access:** followed by a message. If the message does not explain the problem, contact support. See [Getting help](getting-help.md).

If the banner says the status is missing, the **Start Processing** button stays disabled until access is set up. The wizard shows **Set up HPC access above first: Lonestar6 cannot run this job without it.** If WebODM cannot confirm your access, it asks before it starts a run. The question is **WebODM could not confirm your HPC access, so Lonestar6 may refuse this job. Start anyway?**

## 3. Know your allocation

Each Lonestar6 run is charged to an allocation.

- The default allocation is **BCS26030 (Open Drone Map Suite)**.
- If your account does not hold BCS26030, WebODM uses your first active allocation.
- You can only use an allocation your account is on. If you don't have one, contact dso@tacc.utexas.edu about collaborating. The banner says: **You need an active Lonestar6 allocation before WebODM can set up HPC access for your account. If you don't have one, contact dso@tacc.utexas.edu about collaborating.**

The allocation you choose is shown in the **Compute** step of the wizard. See [Set up a run](set-up-a-run.md).

## Next

Go to [Set up a run](set-up-a-run.md) to create your first task.
