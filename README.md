# apps

A collection of independent PWAs served from GitHub Pages at https://tintack.github.io/apps/.

Each subfolder is a self-contained app with its own:

- `manifest.json` (unique `id`, `start_url`/`scope` of `./`, relative icon paths)
- service worker registered with a relative path and `scope: "./"`, so it only controls that subfolder
- cache names prefixed with the app name (e.g. `hnhn-`), and it only deletes its own caches, so apps on the same origin don't clash

| App | URL |
| --- | --- |
| [hnhn](hnhn/) | https://tintack.github.io/apps/hnhn/ (history imported from menghanl/hnhn via git subtree) |
| [aho](aho/) | https://tintack.github.io/apps/aho/ |

To add an app, create a new subfolder following the same rules and link it from `index.html`.
