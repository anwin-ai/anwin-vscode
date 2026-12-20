# Anwin

**A higher order of code intelligence.** Precise. Proven. Production-ready.

Anwin understands your entire codebase: every service, every call, every data flow. Ask how anything works, see what a change will touch before you make it, and let Wingman carry the work from your first question to a shipped change, with security and compliance checked along the way. All without leaving VS Code.

**Ask → Plan → Approve → Build → Ship**

## Why teams choose Anwin

- **Answers grounded in your real code.** Anwin knows how your whole system fits together, across services and languages, not only the file you have open.
- **From question to pull request.** Wingman plans the change, waits for your approval, writes it, builds it and ships it the way you choose.
- **Impact before you change.** See everything a change touches before you make it.
- **Security and compliance built in.** Security findings and checks for 15 compliance frameworks, including PCI DSS v4.0, SOC 2, ISO 27001:2022, HIPAA and GDPR, appear while you work, each with a fix.
- **Your code, your rules.** Work on any folder on your computer, with or without git, or on repositories from GitHub, GitLab and Bitbucket. Anwin Supreme, for your own servers, is available on request.

## Built for every role on the team

- **Developers** getting to know an unfamiliar codebase, or changing a familiar one with confidence.
- **Tech leads** who want to see a change's reach before it merges.
- **Security and compliance teams** who need findings and posture where the code is written.
- **Organisations** that want one shared, always-current understanding of their systems.

## What you can do

### Wingman, your engineering partner

Wingman lives in the right-hand side bar and streams its reasoning as it works. With Wingman you can:

- ask about code and flows;
- trace a bug to its cause;
- get business-level explanations;
- generate new code or whole modules, or change existing code;
- ask compliance questions, and fix security and compliance findings;
- run git operations;
- ask about your workspace.

Code opens in the editor when you want it: watch a change being written, review it in the diff editor, insert a snippet at the cursor, or compare it with your file.

### Plans you control, changes you trust

Every change starts as a plan you approve, revise or reject. Wingman then writes it, builds your project with it and shows the live output. Review the result in the editor and choose: push, open a pull request, or approve without pushing. Nothing is pushed until you decide.

The **Changes** view keeps everything Wingman is working on in one place: merge, open a pull request, check out the branch locally, try again or discard.

### Security Explorer

Every security finding in one place, by severity, each with an explanation and a fix you can apply through Wingman. Details and fixes follow your plan, exactly as on the web.

### Compliance Explorer

Your compliance posture, following your plan exactly as on the web: counts per framework, details and fixes. Anwin checks 15 frameworks:

- PCI DSS v4.0, payment card security;
- GDPR, personal data protection;
- HL7 FHIR R5, healthcare interoperability;
- DPDP Act 2023, digital personal data protection;
- HIPAA, healthcare data privacy;
- CERT-In, cyber incident directives;
- ISO 27001:2022, information security management;
- SOX, financial audit controls;
- NIST 800-53 r5, federal security controls;
- NIST CSF 2.0, cybersecurity framework;
- OWASP Top 10 2025, web application risks;
- OWASP ASVS 5.0, application security verification;
- CWE Top 25, software weakness patterns;
- SEI CERT, secure coding standard;
- SOC 2, service organisation controls.

### Codebase Explorer

The knowledge your system holds, laid out for the whole team:

- overview and domain knowledge (entities, flows, terminology and patterns);
- API map, data map and events;
- configuration, layers and components;
- files and git operations.

All of it is searchable and linked to your files.

### In the editor, where you work

Findings, hover details, CodeLens, impact and trace appear right in your code. A commit check for staged files follows your organisation's policy.

### Start anywhere

Add any folder from your computer, import a repository from GitHub, GitLab or Bitbucket, or choose **Start with an idea** and build a new project with Anwin from scratch.

42 languages, including Java, Kotlin, Scala, Groovy, Python, JavaScript, TypeScript, Go, Ruby, PHP, C#, C, C++, Rust, Swift, Dart, Lua, Haskell, Elixir, Erlang, Solidity, SQL, GraphQL, shell scripts, HTML (including JSP and other templates) and CSS, plus configuration files such as YAML, JSON, XML, TOML, properties files, Terraform and Dockerfiles.

### Built for the enterprise

**Anwin Supreme**, which runs on your own servers, is available on request: contact sales@anwin.ai. Your team uses one account across VS Code and the web: the same projects, plan, credits and history.

## Get started

1. Click the **Anwin** icon in the activity bar and choose **Sign in with browser** (or **Create free account**). Confirm the code in your browser.
2. Open the **Project** switcher. Search your projects, or add one: **Add a folder from this computer**, **Import a repository**, or **Start with an idea**.
3. Ask Wingman anything in the right-hand side bar.

Using Anwin Supreme on your company's servers? Before signing in, turn on **Self-hosted (Anwin Supreme)** on the sign-in screen or in Settings, and enter the server's address. Anwin checks that it is your Anwin server before you sign in, then connects only to that server.

## Commands

| Command | Shortcut |
|---|---|
| Anwin: Open Wingman | Cmd+Option+I on macOS, Ctrl+Alt+I on Windows and Linux |
| Anwin: Ask Wingman About Selection | Cmd+Option+K on macOS, Ctrl+Alt+K on Windows and Linux |
| Anwin: Switch Project | Command Palette |
| Anwin: Add a Folder from This Computer… | Command Palette |
| Anwin: Import a Repository | Command Palette |
| Anwin: Start with an Idea | Command Palette |
| Anwin: Show Impact | Command Palette |
| Anwin: Check Staged Changes | Command Palette |

## Plans

The extension is free. Your Anwin account's plan sets your projects, code size and credits, and the same plan works in VS Code and on the web. See [anwin.ai](https://www.anwin.ai) for plans.

## Settings

| Setting | Default | Description |
|---|---|---|
| `anwin.selfHosted.enabled` | `false` | Use your company's own Anwin Supreme server instead of Anwin cloud. |
| `anwin.selfHosted.address` | empty | Your Anwin Supreme server's address (URL or IP). Used only when self-hosted is on. |
| `anwin.wingman.showCodeInEditor` | `false` | Open the code Wingman refers to in the editor automatically, instead of offering to. |
| `anwin.wingman.followGeneratedCode` | `false` | Open each file while Wingman writes it, so you can watch the change take shape. |
| `anwin.wingman.openChangesInEditor` | `false` | Open a finished change in the diff editor automatically, instead of offering to. |
| `anwin.findings.enabled` | `true` | Show security and compliance findings in the editor as you work. |
| `anwin.codeLens.enabled` | `true` | Show findings, Impact and Ask Wingman above methods. |
| `anwin.hover.enabled` | `true` | Show how a method connects across your codebase when you hover over it. |
| `anwin.requestTimeoutSeconds` | `30` | How long to wait for Anwin to respond, in seconds, before a request times out. |

## Privacy and security

Anwin is built for code that matters.

- **Only what you ask for leaves your machine.** Code is sent only when you ask Wingman something, or when you add a folder from your computer. That folder then stays in sync with Anwin while VS Code is open, until you stop it.
- **Secrets stay on your machine.** Folder sync never sends `.env` files, keys or certificates, and respects `.gitignore`.
- **Credentials stay protected.** Your session and each folder's sync key are kept in your operating system's secure storage.
- **You stay in control.** Commands Wingman wants to run on your computer ask first, unless you choose to always allow them for a project. Nothing is read or sent from untrusted folders.
- **No telemetry.** The extension collects no usage tracking.
- **Updates through your editor.** Installed from the Visual Studio Marketplace, Anwin is kept up to date by Visual Studio Code itself and downloads nothing else. The copy published on Open VSX, when installed in Visual Studio Code, checks open-vsx.org for a newer version once a day, sending nothing about you or your code, and installs it only when you choose **Update Now** and the file matches the checksum Open VSX publishes. With Self-hosted on, Anwin never checks the internet for updates.
- **Your servers, if you prefer.** Anwin Supreme, which runs on your own servers, is available on request.

## Data Anwin sends

- **When.** When you sign in, ask Wingman something, open an Anwin view, or hover over code in a project you opened in Anwin. If you add a folder from your computer, its files are also sent automatically in the background while Visual Studio Code is open, until you stop the sync. Nothing is sent before you sign in, and nothing is sent from untrusted folders.
- **What.** Your sign-in details; the questions you ask, the files you attach and the code you select; the paths of the files you look at in a connected project; the files of a folder you add (never `.env` files, keys or certificates, and never what `.gitignore` excludes); and your editor's name and version, the extension's version, your operating system and your computer's name, so that your sessions and devices show correctly in your account. The extension collects no usage tracking.
- **Where it goes.** Only to Anwin cloud, hosted on Amazon Web Services in the Mumbai region (India), or, with Self-hosted on, only to your company's Anwin Supreme server.
- **How it is used and kept.** Only to provide Anwin to you and your organisation, never to train models, and never sold. It is shared only with the sub-processors listed in section 6 of our [Privacy Policy](https://www.anwin.ai/privacy), which also sets out where they process data. Your code and project data are kept until you delete the project or close your account; other retention periods are in section 8 of the Privacy Policy.
- **Anonymisation.** Personal data is not anonymised, because it is tied to your account; only aggregated usage statistics are de-identified.

[Privacy Policy](https://www.anwin.ai/privacy) · [Terms](https://www.anwin.ai/terms) · [EULA](https://www.anwin.ai/eula) · [Data Processing Agreement](https://www.anwin.ai/dpa)

## Questions

**Is Anwin free?**

The extension is free. Your Anwin account's plan sets your projects, code size and credits. See [anwin.ai](https://www.anwin.ai).

**Does my code leave my computer?**

Only when you ask Wingman something, or when you add a folder for Anwin to keep in sync. Folder sync never sends `.env` files, keys or certificates.

**Which languages are supported?**

42 languages, including Java, Kotlin, Scala, Groovy, Python, JavaScript, TypeScript, Go, Ruby, PHP, C#, C, C++, Rust, Swift, Dart, Lua, Haskell, Elixir, Erlang, Solidity, SQL, GraphQL, shell scripts, HTML (including JSP and other templates) and CSS, plus configuration files such as YAML, JSON, XML, TOML, properties files, Terraform and Dockerfiles.

**Which code hosts are supported?**

GitHub, GitLab and Bitbucket. You can also add any folder from your computer, with or without git.

**Does Wingman change my code without asking?**

No. Every change starts as a plan you approve, nothing is pushed until you choose to, and commands Wingman wants to run on your computer ask first.

**Do I need a separate account for VS Code?**

No. You use the same Anwin account as on the web, with the same projects, plan and history.

**Can we run Anwin on our own servers?**

Anwin Supreme, for your own servers, is available on request: contact sales@anwin.ai.

## Requirements

VS Code 1.106 or later, and an Anwin account (free to create). Anwin needs a connection to Anwin cloud, or to your Anwin Supreme server when self-hosted.

Behind a proxy, or with your company's own certificates, Anwin uses VS Code's **Http: Proxy** setting and your system's certificate store. Keep VS Code's **Http: Fetch Additional Support** and **Http: System Certificates** settings on (they are on by default).

## Support

Questions or problems: **support@anwin.ai**
