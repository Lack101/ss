# mech-assets

Files for the Starfall mech chip. Upload all three to a public GitHub repo.

| File | What it is | Goes in config.txt |
|---|---|---|
| `texture_atlas.jpg` | colour texture (A + B merged, 2048x2048) | `CFG.TextureURL` |
| `model_full.bin` | full model (11,508 triangles) | `CFG.FullURL` |
| `model_lite.bin` | lite model for distance / busy frames (3,452 triangles) | `CFG.LiteURL` |

## Steps

1. On github.com: **New repository** -> name it (e.g. `mech-assets`) -> **Public** -> Create.
2. **Add file -> Upload files**, drag in the three files above, **Commit changes**.
3. Click a file, then the **Raw** button. Copy that address. It looks like
   `https://raw.githubusercontent.com/YOURNAME/mech-assets/main/texture_atlas.jpg`
   (use the `raw.githubusercontent.com` link, not the normal `github.com/.../blob/...` page).
4. In `brawler/config.txt`:

```lua
CFG.TextureURL = "https://raw.githubusercontent.com/YOURNAME/mech-assets/main/texture_atlas.jpg"
CFG.SkinSource = "url"
CFG.FullURL = "https://raw.githubusercontent.com/YOURNAME/mech-assets/main/model_full.bin"
CFG.LiteURL = "https://raw.githubusercontent.com/YOURNAME/mech-assets/main/model_lite.bin"
```

5. With `SkinSource = "url"` you can delete `brawler/model_data.txt` and its include line in `main.txt`
   (keep `model_rig.txt`). That takes the chip from about 1 MB down to about 100 KB.

If the mech model is CC-BY from Sketchfab, add its author and the licence to this README.
