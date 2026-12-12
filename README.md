# Static Pages for Bludit

Navigation menu with static pages.

## Install

From the Bludit admin panel: **Plugins → Add a plugin**, then look for it in
the plugins directory.

To install a specific version by hand, download `static-pages.zip` from the
[releases](../../releases) and unpack it into `bl-plugins/` so the files end up
in `bl-plugins/static-pages/`.

## Releasing

Bump `version` in `metadata.json`, then push a tag with the same version. The
release workflow builds `static-pages.zip` and attaches it:

```bash
git tag v4.0.0
git push origin v4.0.0
```

Then open a pull request in [bludit/plugins](https://github.com/bludit/plugins)
updating `version` and `download` in `plugins/static-pages.json`.

## Licence

MIT.
