# CopyCode Plugin for Joomla 6

A lightweight Joomla system plugin that automatically adds a **Copy** button to code snippets in your articles, making it easy for visitors to copy code to their clipboard with a single click.

Perfect for documentation sites, tutorials, developer blogs, and any website that publishes code examples.

<img width="1280" height="640" alt="copycode" src="https://github.com/user-attachments/assets/63e9dd9f-89ca-42d6-b48d-305ec52630dd" />

## Features

- Automatically adds a copy button to code blocks
- Uses the modern Clipboard API
- No content changes required
- Lightweight with no external dependencies
- Uses Joomla language strings for button text
- Compatible with Joomla 6
- Loads assets only on the site frontend

## Requirements

- Joomla 6.1 or later
- A modern browser with Clipboard API support

## Installation

1. Download the latest installable package from the [GitHub Releases](https://github.com/brianteeman/copyplugin/releases) page.
2. In the Joomla Administrator, go to **System → Install → Extensions**.
3. Upload the plugin package.
4. Enable the **System - CopyCode** plugin.

## Usage

Simply add code to your articles using the standard HTML markup:

```html
<pre><code>
echo "Hello World";
</code></pre>
```

When the page is displayed, the plugin automatically adds a copy button to each code block.

No additional editor plugin or custom markup is required.

## Configuration

The plugin has no configuration options.

Enable it and it works automatically.

## Language Strings

The plugin includes language strings for:

- Copy
- Copied
- Copy failed

These can be overridden using Joomla's standard Language Overrides feature.

## Browser Support

The plugin uses the Clipboard API, which is supported by all current major browsers.

Older browsers that do not support the Clipboard API will simply be unable to copy the code.

## Updates

Joomla checks the update manifest at:

`https://raw.githubusercontent.com/brianteeman/copyplugin/main/manifest.xml`

The manifest points to the installable ZIP attached to the latest GitHub Release. The package is named `plg_system_copycode.zip`.

## Creating a Release

The release workflow builds the installable Joomla package and attaches it to a GitHub Release. It runs automatically when a version tag beginning with `v` is pushed, or can be started manually from the Actions tab.

Before creating a release:

1. Update the version in both `copycode.xml` and `manifest.xml`. The two version numbers must match.
2. Commit and merge the changes to `main`.
3. Create and push a tag for that version, for example:

   ```bash
   git tag v1.1.1
   git push origin v1.1.1
   ```

The workflow checks out the tagged source, creates `plg_system_copycode.zip` from the Joomla extension files, and creates the GitHub Release with the ZIP attached. If the release already exists, the workflow replaces the package asset.

The update manifest always downloads the package attached to the latest GitHub Release. Do not create a release until the tagged package has been tested.

## License

GNU General Public License version 2 or later.
