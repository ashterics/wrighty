<img src="./banner.png" alt="Wrighty. Drafted, then proven." width="100%">

**Record it once. Get a Playwright test you can trust.**

Wrighty is a desktop app for testing websites and web apps. Use your app the way a customer would, and Wrighty turns each click into a test step. You don't have to write any code.

<img src="./screenshot.png" alt="A Wrighty test shown as a flowchart. Each step has a green seal, and the selected step's settings are on the right." width="100%">

## What you can do

- **Record a test by using your app.** Wrighty saves clicks, typing, choices and pop-ups as steps. For a password field, it saves a placeholder instead of the password.
- **Add checks as you go.** When something appears, such as a message or a new table row, Wrighty offers to check for it in every run.
- **Edit the test as a flowchart.** Add if/else branches and loops, or reuse steps such as signing in.
- **See what's proven.** A step gets its green seal only once Wrighty has found it working on the real page.
- **Find out why a test failed.** Reports show a screenshot, console messages and network requests from the moment it broke.
- **Fix a test that stopped working.** When your app changes, Fix with AI finds the element that now does the same job and shows you each change before anything is saved. It never changes what a check expects.
- **Keep your tests.** Export them as standard Playwright specs and run them anywhere Playwright runs. Exported specs leave your variable values out unless you choose to include them.

## Install

Download the installer from the [latest release](../../releases/latest). You need [Google Chrome](https://www.google.com/chrome/) installed.

**macOS (Apple silicon)**

1. Open `Wrighty-<version>-mac-arm64.dmg` and drag Wrighty to **Applications**.
2. Open Wrighty. The app is not signed with an Apple Developer ID, so macOS blocks it the first time.
3. Go to **System Settings → Privacy & Security** and choose **Open Anyway**.

**Linux (Debian or Ubuntu, x64)**

```bash
sudo apt install ./Wrighty-<version>-linux-amd64.deb
```

To update, install the newer version over the old one. Your projects and settings are kept.

## Plans

<table>
<tr>
<td width="33%" valign="top">
<h3>Free</h3>
<p><b>₹0</b><br><sub>forever</sub></p>
<p>To try Wrighty on a real application</p>
<ul>
<li>2 projects</li>
<li>Record, edit and run tests</li>
<li>Reports and run history</li>
</ul>
</td>
<td width="33%" valign="top">
<h3>Pro</h3>
<p><b>₹200</b> / month<br><sub>₹500 for 3 months · ₹1,500 for a year</sub></p>
<p>Everything in Free, and</p>
<ul>
<li>Unlimited projects</li>
<li>Export and import Playwright specs</li>
<li>Run tests on every git commit</li>
</ul>
</td>
<td width="33%" valign="top">
<h3>Max</h3>
<p><b>₹300</b> / month<br><sub>₹800 for 3 months · ₹2,500 for a year</sub></p>
<p>Everything in Pro, and</p>
<ul>
<li>AI assistant that records tests for you</li>
<li>AI fixes for tests that stop working</li>
<li>AI step names and failure summaries</li>
<li>Knowledge base from your own documents</li>
<li>Connect your own AI agents over MCP</li>
</ul>
<p><sub>AI needs your own Claude Code or Anthropic API key, paid for separately.</sub></p>
</td>
</tr>
</table>

## Good to know

- **You need Google Chrome.** Wrighty runs your tests in it.
- **Your tests stay on your computer.** If you use AI features, Wrighty sends what they need, such as page text, to Claude.
- **AI features need your own Claude access.** That means Claude Code or an Anthropic API key.
- **Keep Wrighty up to date.** Each version keeps working for 90 days after a newer one comes out. After that, you can still view and export your tests, but you need to update to record, edit or run them.

## Uninstall

Before you remove Wrighty:

1. If you added commit hooks, open each project's **Settings → Commit hooks** and choose **Uninstall**. This removes the script Wrighty wrote into your repository.
2. If you connected an AI agent over MCP, run `claude mcp remove wrighty`, or delete the `wrighty` entry from your agent's MCP settings. If you copied the skill, delete `~/.claude/skills/writing-wrighty-tests`.

Then quit Wrighty and remove the app.

**macOS:** move **Wrighty** from **Applications** to the Trash.

**Linux:**

```bash
sudo apt remove wrighty
```

Removing the app keeps your data, so reinstalling brings your projects back. To delete your data too:

> **Warning:** this permanently deletes every project, test case, run report, saved login and API key. It cannot be undone. Export any specs you want to keep first.

```bash
# macOS
rm -rf ~/Library/Application\ Support/Wrighty ~/Library/Logs/Wrighty

# Linux
rm -rf ~/.config/Wrighty
```

## Questions and bugs

[Open an issue](../../issues). Issues are public, so leave out passwords and customer data.

This repository is for downloads and support. Wrighty's source code isn't public.
