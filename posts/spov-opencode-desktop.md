---
title: "spov in OpenCode's desktop app"
slug: spov-opencode-desktop
status: published
date: '2026-12-25T20:00:00.000Z'
metaDescription: "Use spov's Modal sandboxes from the OpenCode desktop app, either with the experimental spov GUI plugin or through spov fly --desktop."
metaTitle: "spov in OpenCode's desktop app"
---

Spov sandboxes can now be used in combination with the new OpenCode desktop app, either as an OpenCode GUI plugin or through `spov fly --desktop`.

> **New to spov?** It's an open source tool that runs OpenCode in disposable, remote [Modal](https://modal.com) sandboxes containing only the repositories you choose. You can work in a session interactively and have the changes synced back to your local checkout, or hand off a goal and let the agent work on its own until there's a pull request or a report. Read more in [the introduction post](https://jimmyutterstrom.com/blog/2026/11/21/spov/).

<video controls playsinline preload="metadata" poster="/images/spov-opencode-desktop/video-poster.jpg" style="max-width: 100%; height: auto;">
  <source src="/images/spov-opencode-desktop/spov-desktop.mp4" type="video/mp4">
  <track kind="captions" src="/images/spov-opencode-desktop/spov-desktop.vtt" srclang="en" label="English">
  <a href="/images/spov-opencode-desktop/spov-desktop.mp4">Watch the video</a>
</video>

In the past I personally only used OpenCode in the terminal, and because of that spov has mostly been optimized for such workflows. However, I recently checked out the latest [OpenCode desktop app](https://opencode.ai/desktop). It feels pretty good, and I noticed that experimental GUI plugin support has been added. This produced a first, experimental spov OpenCode GUI plugin where you can turn things around and start sandboxes from OpenCode itself rather than using the spov CLI. You can also start working on a feature on your local machine and then, if you wish, send it over to a spov sandbox through the integrated "Send this project" action.

To complement the OpenCode GUI plugin, there's also a new `spov fly` launch flag that can be used to open a new spov session in the OpenCode desktop app instead of the web/browser view or the terminal. This is done by simply passing the `--desktop` flag to `spov fly`.

[![The OpenCode desktop app with a spov sandbox session on the left and the sandbox's dev server open in the built-in browser on the right](/images/spov-opencode-desktop/plugin-browser.png)](/images/spov-opencode-desktop/plugin-browser.png)

An additional bonus is that this combo also makes it easier to work on projects where you may want to preview a web page, for example, since the OpenCode desktop app's default integrated browser also works with spov sandbox sessions. This means that OpenCode running in your spov sandbox can easily bring up an interactive dev client in the browser, while everything is still safely running in the sandbox.

## How to use spov with the OpenCode desktop UI

You'll need spov 0.17.1 or later, set up with `spov init`, and version 2.6 or later of the OpenCode desktop app. Then there are two ways to go:

**From OpenCode, with the plugin.** Install it once:

```sh
spov desktop-plugin install
```

Restart OpenCode and allow the plugin when asked. You'll then find `spov` at the end of the title bar (or type `/spov`), where you can start a new sandbox, or open, stop and resume the ones you already have. "Send this project" starts a sandbox from the project you have open, and "Bring back" returns the work to your local checkout and stops the sandbox.

**From the terminal, with the CLI.** Run this in the repository you want to work on:

```sh
spov fly --desktop
```

This opens the session in a separate OpenCode window, with its own settings. When you close it, the work is synced back to your checkout and the sandbox is stopped. The flag also works with `spov attach` and `spov resume`.

The plugin is still experimental: more features are planned, and some areas may still need more polish.
