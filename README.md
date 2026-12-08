# GordianXI media

Images and GIFs shown in [GordianXI](https://github.com/jimmy58663/GordianXI) issues and pull requests. Nothing here
is code; each file is linked from one issue or PR body.

## Layout

| Folder | Holds |
|---|---|
| `issues/<number>/` | images for GordianXI issue `#<number>` |
| `pulls/<number>/` | images for GordianXI pull request `#<number>` |
| `misc/<topic>/` | images not tied to one issue or PR (docs, discussions) |

Numbers are those of `jimmy58663/GordianXI`.

## Names

A file is named for what it shows, in two to eight lowercase words joined by hyphens: `fade-out-after-cast.gif`,
`chat-log-colours-side-by-side.png`. No ids, dates or hashes; the folder already says which issue or PR it belongs to.

## Adding one

```bash
bin/gx-media add pr 912 ~/shots/fade.gif fade-out-after-cast
bin/gx-media attach issue 930 ~/shots/wash.png missing-weapon-skill-screen-wash
bin/gx-media list pr 912
```

`add` commits and pushes the file and prints its Markdown line. `attach` also puts that line into the issue or PR
body in place of a `<!-- image: <name> -->` line. PNG, JPEG and WebP files have their metadata stripped; every file
must be under 10 MB.
