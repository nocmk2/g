# g · PaperCart 15-API Runtime

Stateless 3x Retina 2D game cartridge runtime hosted on GitHub Pages.

- **Zero game content stored on GitHub**: each game is a short JS cartridge calling 15 minimal APIs (`stage`, `hud`, `draw`, `spawn`, `kill`, `all`, `onHit`, `onDrag`, `onTap`, `onTick`, `fx`, `feel`, `sfx`, `over`, `timer`), compressed with `deflate-raw` into `#p=Z.<base41>` or `#p=z.<base64url>` and executed inside `<iframe sandbox="allow-scripts">`.
- Legacy `#c=` Ink Sling Maker links automatically forward to `./maker/`.
