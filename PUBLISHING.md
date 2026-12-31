# Marketplace publishing checklist

This folder is the clean source tree for the Mint Canvas OpenIDEA theme.

Before submitting to the community registry:

1. Publish this folder in a public source repository that you control.
2. Confirm that the MIT license and the original color-scheme assets may be redistributed.
3. Install the official `openidea-plugin` tool and run `openidea-plugin check .`.
4. Create and keep a publisher key for the `mint-canvas` namespace, or change the manifest ID to the publisher namespace you control.
5. Build and sign the package with the publisher key.
6. Attach the signed `mint-canvas.theme-1.0.0.oiplugin` file to a repository release.
7. Add the repository URL, release package URL, and SHA-256 to the community plugin registry pull request.

The public package intentionally excludes the original local settings export, IntelliJ keymaps, IDE options, installed-plugin list, and other local settings.
