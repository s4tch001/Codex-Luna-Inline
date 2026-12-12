# Codex Luna Inline

Get inline code suggestions in VS Code using GPT-5.6 Luna or GPT-6 Luna through your local Codex CLI. Sign in with your ChatGPT account; this extension does not need an OpenAI API key or separate API billing.

## Before you start

- VS Code 1.125 or newer.
- Git, Node.js 22 or newer, and npm if you are building from this GitHub repository.
- The Codex CLI and a ChatGPT account or workspace with Codex access.
- Codex CLI 0.144.0 or newer for GPT-5.6 Luna. GPT-6 Luna requires 0.155.0 or newer. Model availability depends on your account, plan, workspace, and client version. See the [Codex model guide](https://learn.chatgpt.com/docs/models).

## Install from this GitHub repository

### 1. Download the source

In PowerShell, run:

~~~powershell
git clone https://github.com/s4tch001/Codex-Luna-Inline.git
cd Codex-Luna-Inline
~~~

On macOS or Linux:

~~~bash
git clone https://github.com/s4tch001/Codex-Luna-Inline.git
cd Codex-Luna-Inline
~~~

You can also open the repository page, choose **Code → Download ZIP**, and extract it. Open a terminal in the extracted Codex-Luna-Inline folder before continuing.

### 2. Build the VS Code extension

Run these commands from the repository folder:

~~~sh
npm ci
npm run package
~~~

The package command builds the extension and creates:

~~~text
codex-luna-inline-0.4.0.vsix
~~~

### 3. Install the VSIX

If the VS Code command-line tool is available, run:

~~~sh
code --install-extension ./codex-luna-inline-0.4.0.vsix --force
~~~

Or install it from the VS Code interface:

1. Open **Extensions** in VS Code.
2. Select the **…** menu.
3. Choose **Install from VSIX…**.
4. Select **codex-luna-inline-0.4.0.vsix** from the repository folder.
5. Reload VS Code if prompted.

To install a newer version later, pull or download the latest repository, run **npm ci** and **npm run package** again, then install the newly generated VSIX with **--force**.

## Sign in and get your first suggestion

1. Open a **trusted** folder or workspace in VS Code.
2. Open the Command Palette with **Ctrl+Shift+P** (**Cmd+Shift+P** on macOS).
3. Run **Codex Luna Inline: Choose / Sign in to ChatGPT Account**.
4. Choose **Sign in with ChatGPT** and finish the browser login.
5. Wait for the status bar to show **Codex Luna** as ready.
6. Open a code file and pause after typing. An inline suggestion should appear.

The Codex CLI does not provide an account list to the extension. Choose the account in the browser login. To switch accounts later, run **Codex Luna Inline: Switch ChatGPT Account**.

## Use the completions

- Press **Tab** to accept the visible inline suggestion.
- Press **Alt+backslash** (**Option+backslash** on macOS) to request a suggestion immediately.
- Click the **Codex Luna** item in the status bar for account and login actions.
- Run **Codex Luna Inline: Toggle Automatic Completions** to turn automatic suggestions on or off.
- VS Code's **editor.inlineSuggest.enabled** setting must be enabled.

## Configure settings

The extension already contributes settings to VS Code. Open **Settings** with **Ctrl+,** (**Cmd+,** on macOS) and search for **Codex Luna Inline**. You can change each value in the Settings UI; the model and reasoning options use dropdowns.

To edit **settings.json** directly, open the Command Palette and run **Preferences: Open User Settings (JSON)**. Add the settings you want to override. This example shows every extension setting and its default:

~~~json
{
  "codexLunaInline.enabled": true,
  "codexLunaInline.codexPath": "codex",
  "codexLunaInline.model": "gpt-5.6-luna",
  "codexLunaInline.reasoningEffort": "low",
  "codexLunaInline.debounceMs": 250,
  "codexLunaInline.timeoutMs": 20000,
  "codexLunaInline.maxPrefixChars": 30000,
  "codexLunaInline.maxSuffixChars": 15000,
  "codexLunaInline.maxWholeFileChars": 80000,
  "codexLunaInline.usePersistentServer": true,
  "codexLunaInline.maxSuggestionLines": 12,
  "codexLunaInline.excludedFiles": [
    "**/.env",
    "**/.env.*",
    "**/*secret*",
    "**/*credentials*",
    "**/*.pem",
    "**/*.key",
    "**/id_rsa*",
    "**/.npmrc",
    "**/.pypirc"
  ]
}
~~~

| Setting | Default | What it controls |
| --- | --- | --- |
| **codexLunaInline.enabled** | **true** | Turn automatic inline completions on or off. |
| **codexLunaInline.codexPath** | **codex** | Codex CLI executable name or absolute path. |
| **codexLunaInline.model** | **gpt-5.6-luna** | Choose **gpt-5.6-luna** or **gpt-6-luna**. |
| **codexLunaInline.reasoningEffort** | **low** | Reasoning effort: minimal, low, medium, high, or xhigh. Low is a good starting point for inline suggestions. |
| **codexLunaInline.debounceMs** | **250** | Wait after typing before asking for a suggestion. Range: 100–5000 ms. |
| **codexLunaInline.timeoutMs** | **20000** | Maximum wait for a completion. Range: 5000–120000 ms. |
| **codexLunaInline.maxPrefixChars** | **30000** | Maximum source characters before the cursor in large files. |
| **codexLunaInline.maxSuffixChars** | **15000** | Maximum source characters after the cursor in large files. |
| **codexLunaInline.maxWholeFileChars** | **80000** | Send the whole file up to this size; use a focused context window for larger files. |
| **codexLunaInline.usePersistentServer** | **true** | Reuse the warm Codex process for faster completions. |
| **codexLunaInline.maxSuggestionLines** | **12** | Maximum lines in one suggestion. Range: 1–50. |
| **codexLunaInline.excludedFiles** | Secret-file globs | Patterns for files that must not be sent for completions. |

New installations use GPT-5.6 Luna by default. Choose **GPT-6 Luna** in the model setting to switch models. GPT-6 Luna needs Codex CLI 0.155.0 or newer; update Codex CLI with **npm install -g @openai/codex** if needed, then restart VS Code.

## Sign-in commands

| Command | Purpose |
| --- | --- |
| **Codex Luna Inline: Choose / Sign in to ChatGPT Account** | Sign in with ChatGPT or open account actions. |
| **Codex Luna Inline: Sign in with ChatGPT** | Start the browser-based ChatGPT login. |
| **Codex Luna Inline: Switch ChatGPT Account** | Sign out of the saved Codex CLI account and sign in again. |
| **Codex Luna Inline: Sign out** | Remove the saved Codex CLI login. |
| **Codex Luna Inline: Check Login Status** | Check whether the Codex CLI login is ready. |
| **Codex Luna Inline: Show Output Log** | View extension errors and completion timing. |

## Privacy and file safety

Completion context from your open source file is sent to Codex through the authenticated local CLI. The extension supports trusted workspaces only. Files matching the excluded-file patterns are skipped; add your own sensitive-file patterns to **codexLunaInline.excludedFiles** when needed.

Each completion runs with read-only, ephemeral Codex settings and no tools or network access. API-key and access-token authentication are rejected. Your ChatGPT/Codex usage limits still apply. Do not enable the extension for source code that must not be sent to Codex.

## Troubleshooting

### Codex CLI not found

Install or update Codex CLI with **npm install -g @openai/codex**, restart VS Code, and check **where.exe codex** in PowerShell or **which codex** on macOS/Linux. If it is installed in a custom location, set **Codex Luna Inline: Codex Path** to the executable path.

### Sign-in or API authentication error

Run **Codex Luna Inline: Switch ChatGPT Account**, then choose **Sign in with ChatGPT**. The extension uses the saved ChatGPT login and does not accept API keys or access tokens.

### No suggestion appears

- Make sure **editor.inlineSuggest.enabled** is on.
- Run **Codex Luna Inline: Check Login Status**.
- Check that the workspace is trusted and the current file is not excluded.
- Open **Codex Luna Inline: Show Output Log** for the error message.

### GPT-6 Luna is unavailable

Update Codex CLI to version 0.155.0 or newer and restart VS Code. Your plan or workspace may also control which models are available. If GPT-6 Luna is not available to your account, select GPT-5.6 Luna in the model setting.

### Completions are slow

Keep reasoning effort at **low**, increase **codexLunaInline.debounceMs** to make requests less frequent, or reduce the context-size settings for large files. Network and model response time are separate from the typing delay.

## Build and checks

To work on the source code:

~~~sh
npm ci
npm run check
npm test
npm run package
~~~

The package command creates the installable VSIX in the repository folder.
