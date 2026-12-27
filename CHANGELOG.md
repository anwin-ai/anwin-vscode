# Changelog

## 1.8.3 — 27 December 2026

- Security and compliance findings show the finding itself, without a weakness number, in the Problems panel, the lists, the tooltips and the questions sent to Wingman.
- On a self-hosted install whose licence has expired, the status bar shows how many days are left before Anwin stops. When it has stopped, the status bar, the Anwin view and Wingman say so until a new licence is uploaded.

## 1.8.2 — 25 December 2026

- The status bar and the Wingman header show the percentage of your credits left instead of a number of credits, and answers no longer list the credits they used.
- Choosing the compliance standards to follow no longer speaks of a lock of 0 months when your choice stays open.
- Hovering over a line with a security finding shows the finding's title without a weakness number.
- **Security Explorer** lists the real issues first, with the same numbers as on the web, and everything else under **All findings**.
- **Explain Selection** and **Ask Wingman About Selection** ask you to select the code first when nothing is selected.

## 1.8.1 — 20 December 2026

- The README has a new section, **Data Anwin sends**: when the extension sends anything, what it sends, where it goes, and how it is used and kept. The extension's description says the same in one sentence.
- To ask about Anwin Supreme for your own servers, the README now gives sales@anwin.ai.

## 1.8.0 — 15 December 2026

- On a self-hosted install with usage limits, the status bar shows how much of your tightest limit you have used, for example **Today 40 of 200 requests**. Its tooltip lists each limit for you and your organisation and when daily and monthly use resets.
- A new setting, **Anwin › Agents: Enabled**, lets you stop the coding assistants in this editor from using Anwin's tools. It is on by default.
- Hovering over a method also lists the business rules Anwin found in it and the last passport of a change to its file, with a link to that change.

## 1.7.0 — 15 December 2026

- When your Anwin server needs a newer version of the extension, Anwin says so once, at sign-in or on any later request, and offers **Install from VSIX…** on a self-hosted install or **Check for Updates** on Anwin cloud.
- On a self-hosted install, licence warnings from your Anwin server appear at most once a day. When the install's licence has stopped, Anwin shows the server's message once, pauses background refreshes and keeps you signed in. It carries on by itself once the licence is valid again.
- On self-hosted installs, credits no longer appear in the status bar, the Wingman header or under answers.
- Plans with custom credits show **Custom** in the status bar and the Wingman header.
- When your Anwin server offers no other sign-in options, the sign-in note asks you to sign in with your Anwin email and password.
- Anwin looks for a new version of the extension only after you sign in to Anwin cloud, and never with Self-hosted on.

## 1.6.0 — 14 December 2026

- Above methods, functions and classes in a linked project, **N business rules** shows how many business rules Anwin found there. Click it to see each rule with its kind and values, then choose one to read it in full. The rules load in the background, so the editor never waits, and refresh when you save. Turn it off with the **Rule Lens** setting.
- **Check My Changes Before Push** sends the files your branch changed since it left its upstream, with their commit messages, to Anwin, and shows the result next to your code: impact, business rules added, removed or changed and which were not asked for, security findings and how many are on lines you changed, compliance, and whether a coding assistant wrote the commits. **Open the Full Passport** opens it on the web.
- When your branch has commits that are not pushed yet, **Check before push** appears in the status bar.
- Before Wingman pushes, Anwin offers **Check First** or **Push Now** when this folder has changes of its own. Nothing is forced.

## 1.5.0 — 14 December 2026

- Coding assistants in Visual Studio Code can use Anwin's tools: they can list your projects, search the code, read files, see what a change affects, trace a request, look up business rules, and read security findings, compliance violations, database tables and house rules. Every tool only reads.
- After you sign in, Anwin makes its own agent token for this editor, named **Visual Studio Code**, for all your projects and for 90 days. It is kept in the editor's secret storage and renewed before it runs out.
- If the token is revoked, Anwin tells you and offers **Connect Again**. It never makes a new one without asking.
- Signing out revokes the token.
- **Copy Agent Connection Settings** copies the address and header for another coding tool that you set up by hand.
- When your plan does not include connecting other coding tools, Anwin says so once and adds nothing.
- **Open Preview** opens your project's preview in the browser, and starts it first when it is stopped. When there is no preview, Anwin shows why.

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
