# Creating Plugins for Avia Client (Desktop)

Avia Client plugins are JavaScript files that are loaded from a direct URL and injected into the desktop client at runtime.

When a plugin is added in Avia Client, the client fetches the file from the provided URL and executes it directly inside the app.

---

# How the Plugin System Works

1. You write a `.js` file.
2. You host it online (typically GitHub).
3. You copy the **raw direct file URL**.
4. You paste that URL into Avia Client’s plugin loader.
5. Avia fetches and executes the script.

If your code works when pasted into DevTools inside Avia Client, it will work as a plugin.

---

# Hosting Your Plugin on GitHub

### Step 1: Create a Repository

Create a public GitHub repository and upload your plugin file, for example:

```
my-plugin.js
```

### Step 2: Get the Raw File URL

Click your file → click **Raw** → copy the URL.

It will look like:

```
https://raw.githubusercontent.com/USERNAME/REPO/branch/my-plugin.js
```

This raw URL is what you paste into Avia Client.

Important:
Do NOT use the normal GitHub page URL.
It must be the raw file link.

---

# Plugin File Requirements

Your plugin should:

* Be a single `.js` file
* Be self executing (wrap in an IIFE)
* Avoid duplicate execution
* Handle UI re-renders properly
* Not rely on unstable DOM structure when possible

---

# Recommended Plugin Template

```js
(function () {
  if (window.__MY_PLUGIN_LOADED__) return;
  window.__MY_PLUGIN_LOADED__ = true;

  function apply() {
    // Your modifications here
  }

  const observer = new MutationObserver(() => {
    apply();
  });

  function init() {
    apply();
    observer.observe(document.documentElement, {
      childList: true,
      subtree: true,
    });
  }

  if (document.body) {
    init();
  } else {
    requestAnimationFrame(init);
  }
})();
```

This prevents multiple injections and ensures the plugin persists during navigation and UI updates.

---

# Why MutationObserver Is Important

Avia Client dynamically updates its interface.

Without observing DOM changes:

* Your modifications may disappear
* UI updates may override your changes

Using a `MutationObserver` ensures your plugin stays active.

Host it → copy raw URL → paste into Avia Client → done.

---

# Testing Before Publishing

To test your plugin:

1. Open Avia Client (desktop).
2. Open DevTools.
3. Paste your code into the console.
4. Verify it works.
5. Upload it to GitHub.
6. Add the raw link to Avia’s plugin loader.

If it works in the console, it will work as a plugin.

---

# Summary

Avia Client plugins are:

* Hosted JavaScript files
* Loaded from a raw URL
* Executed directly in the desktop client
* Self-contained and runtime-based
* Easy to distribute and update

Updating your GitHub file automatically updates the plugin for users on next load.
