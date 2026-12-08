# Changelog

## 1.4.13 — 8 December 2026

- Listing and documentation update.
- Messages, status bar items and Output channels spell the name Anwin.
- While Anwin waits for you to sign in or create an account in the browser, **Back to sign in** takes you back to the sign-in options, for example after you close that page.

## 1.4.12 — 4 December 2026

- Before linking a folder to a project, Anwin checks that the folder is a copy of that project's repository. A folder with no repository, or with a different one, gets a warning first, and you choose **Link Anyway** or cancel.
- **Unlink This Folder** in the Anwin menu and the command palette removes the folder's link. The project stays on Anwin. A folder that syncs to Anwin is unlinked with **Stop syncing this folder**.
- **Add a folder from this computer** on a folder that is linked to a project offers **Unlink and Add as New Project**.
- **Explain with Wingman** and **Fix with Wingman** find the finding's code in your file as it is now, even after lines above it moved. Wingman gets the code with its line numbers and names the line the last scan reported when it differs.
- Opening a finding from the tree goes to the line where its code is now.
- **Open on the Web** names the finding and its line, so the web opens on that finding.
- In **Layers**, a layer lists its components. Which layers it calls and is called by moved to the layer's tooltip.

## 1.4.11 — 25 November 2026

- **Fix with Wingman** on a security finding or a compliance violation prepares the fix and opens it next to your code. Nothing changes until you approve it.
- **Approve** and **Reject** sit in the editor's title bar, in the status bar and in the notification. Approving pushes the fix to a new branch, and can open a pull request; in a project started from an idea it saves the fix to the project; in a folder from this computer Anwin writes the fix into your file and records it in the fix audit.
- **Add a folder from this computer** connects the folder and keeps it in sync with Anwin.
- **Stop syncing this folder** also disconnects the folder on Anwin.
- In a folder from this computer, Wingman reads your files from the folder's synced copy, and **Write to my folder** writes its change into your files. A file you changed after Wingman wrote the change is left as it is.
- Once the change is in your folder, **Run the build on this computer** runs the project's build there. VS Code asks first, with **Run** and **Always Run for This Project**, and the result shows on the change.
- With no folder open, **Link a folder on this computer…** is in the project list and in **Add a project**. Choose the folder, then its Anwin project; Anwin links it and opens it.
- Requests about a project carry that project's workspace.
- **Sync now** is not offered on the sample project, which is read-only. When Anwin refuses a sync, its message is shown.
- **Explain with Wingman** on a finding answers from the code at that line.
- Wingman names database tables from the project's entity mappings instead of guessing.

## 1.4.10 — 25 November 2026

- **Trace** now finds methods, fields and classes, including controller methods.
- **Open on the Web** opens Security Explorer or Compliance Explorer on the finding's file in the right project.
- If you reload VS Code while Wingman is still answering, the answer continues where it was instead of stopping part-way.

## 1.4.9 — 24 November 2026

- In a window with no folder open, Anwin reopens with the project you chose last.
- **New Wingman Chat** closes the conversation history and opens an empty chat.
- File links that Wingman shortens with "…" open the right file.
- Codebase Explorer: components under Layers and Components open their file when you click them; expand a row for its details.
- Codebase Explorer: language shares are worked out the same way as on the web.
- **Show git status** reports your clone on this computer: branch, commits ahead or behind, and staged, changed, untracked and conflicting files.
- Changes follow the same order as on the web: once the code is written, run the build, and the ship options appear when it passes. Anwin asks before it pushes.
- If Wingman finishes without an answer this view can show, it says so and offers to try again.

## 1.4.8 — 20 November 2026

- **Update Now** works with Open VSX's current download servers. Every update must match the checksum Open VSX publishes before Anwin installs it.

## 1.4.7 — 19 November 2026

- With Self-hosted on, Anwin checks that the address is your Anwin server, and that this version works with it, before you sign in.
- With Self-hosted on, Anwin connects only to your Anwin server. It never checks the internet for updates.
- On servers where your organisation manages accounts, you sign in with the account your administrator gave you. Account creation, repository import and plans are not shown there.
- Clearer messages when a proxy or an untrusted certificate blocks the connection. Anwin uses VS Code's proxy settings and your system's certificate store.

## 1.4.6 — 19 November 2026

- In VS Code, Anwin now tells you when a new version is available and installs it when you choose **Update Now**. Run **Anwin: Check for Updates** to check at any time.

## 1.4.5 — 18 November 2026

- Listing and documentation update; no functional changes.

## 1.4.4 — 17 November 2026

- The listing now shows the extension as Anwin, published by Anwin Labs.

## 1.4.3 — 17 November 2026

- Return to editor on the sign-in page brings you straight back to VS Code.
- More space on Home between your project, Open Wingman and the views below.

## 1.4.2 — 17 November 2026

First release on the Visual Studio Marketplace.

- Sign in with your browser, or create a free account, and use the same Anwin account, projects, plan, credits and history as on the web.
- Wingman in the right-hand side bar: ask about code and flows, trace bugs, get business-level explanations, generate code and whole modules, change existing code, ask compliance questions and fix findings, run git operations and ask about your workspace, with live reasoning as it works.
- Every change starts as a plan you approve, revise or reject. Review it in the diff editor, apply it to your folder, build your project with live output, then push, open a pull request or approve without pushing.
- The Changes view: merge, open a pull request, check out the branch locally, try again or discard.
- Security Explorer and Compliance Explorer, following your plan exactly as on the web.
- Codebase Explorer: overview, domain knowledge, API map, data map, events, configuration, layers, components, files and git operations, all searchable and linked to your files.
- Findings, hover details, CodeLens, impact and trace in the editor, and a commit check for staged files that follows your organisation's policy.
- Add any folder from your computer, with or without git, import a repository from GitHub, GitLab or Bitbucket, or choose Start with an idea.
- Connect to your company's Anwin Supreme server with the Self-hosted setting.
