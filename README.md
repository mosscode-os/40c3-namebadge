# 40C3_Namebadge

**English** · [Deutsch](README.de.md)

> [!WARNING]
> **Never tested on real hardware.** Mosscode has so far only run in the desktop simulator and in host tests. The drivers for the M5Stack PaperMono (e-paper, touch, LoRa, NFC, power) have not run on a real device yet; hardware bring-up starts in mid-December 2026. Flashing may fail or leave the device in a state that needs recovery. Use at your own risk.

*Unofficial fan project, not affiliated with the 40C3 or the CCC. The graphics come from the 40C3 design package (CC0), see `assets/NOTICE.txt`.*

Name badge for the 40C3 "Model Citizens": at the top a citizen from the congress's Citizen Creator (head, eyes, nose, mouth, body), below it "HELLO / my name is" and the name, in the colors and fonts of the 40C3 style guide, filling the whole screen in portrait orientation.

*Screenshots from the simulator, German UI.*

<table>
<tr>
<td align="center"><img src="docs/images/46-namensschild-name.png" width="200" alt="Enter name"><br>Enter name</td>
<td align="center"><img src="docs/images/47-namensschild-editor.png" width="200" alt="Editor"><br>Editor</td>
<td align="center"><img src="docs/images/48-namensschild-teile.png" width="200" alt="Parts"><br>Parts</td>
</tr>
</table>

<table>
<tr>
<td align="center"><img src="docs/images/49-namensschild.png" width="200" alt="Name badge"><br>Name badge</td>
<td align="center"><img src="docs/images/50-namensschild-ruhezustand.png" width="200" alt="Sleep state"><br>Sleep state</td>
</tr>
</table>

- First start: enter your name (OS keyboard), then put the citizen together.
- On the badge: a tap opens editing. There, a tap on a row changes that part (left half goes back, right half forward). After the last part comes "nothing": then that part is missing, e.g. a citizen without a nose or just a head without a body. "NAME" changes the name, "FERTIG" (done) shows the badge.
- A long press returns to the home screen; this applies to every canvas. In sleep state the badge stays displayed.

The app shows two things from gate ABI 0.12: a custom full-screen image (`mc_canvas_*`, permission `CANVAS`) and files in the package (`mc_asset_read`, no permission needed).

Languages: German and English (texts in `assets/strings.txt`, name and description in `app.json` under `i18n`); the app follows the system language.

## Building

Needs the [Mosscode SDK](https://github.com/mosscode-os/sdk) (clang with the `wasm32` target, `wasm-ld`) and the `spore` tool from the OS repo. If `sdk/` and `mosscode/` sit next to this repo or one level up (a working folder with `apps/<app>`), this is enough:

```sh
./build.sh            # -> build/org.mosscode.namebadge-1.2.0.spore
```

Otherwise give the SDK with `MOSSCODE_SDK=/path/to/sdk`. The app reaches the store through the catalog [mosscode-os/spores](https://github.com/mosscode-os/spores) (`apps/org.mosscode.namebadge/spore.json`), which builds and signs it from a fixed commit of this repo.

To try it in the simulator: place the unpacked app in `sd/apps/org.mosscode.namebadge/` (`app.json`, `app.wasm`, `assets/`) and enable developer mode in the settings, see the SDK README.

## Assets

`assets/` is generated with `tools/gen_assets.py` from the 40C3 design package and is checked into the repo. To regenerate it (needs Python 3 with Pillow and `rsvg-convert`):

```sh
curl -LO https://events.ccc.de/congress/2026/infos/styleguide/40c3-styleguide-full-latest.zip
unzip -d 40c3 40c3-styleguide-full-latest.zip
tools/gen_assets.py 40c3
tools/preview.py preview.png --name "Mossi" --all all-parts.png   # badge and all parts as PNG
```

| File | Content |
| --- | --- |
| `citizen.bin` | 45 parts (7 bodies, 10 heads, 10 mouths, 6 noses, 12 eyes) and the 40C3 logo, run-length encoded in 4 levels, already placed in the 360 × 390 px avatar field |
| `fonts.bin` | Bitmap fonts (1 bit): Jersey 10 at 150/120/96/76/60/48/40 px, Hack Bold 30 px, Hack Regular 20 px |

Colors: the style guide's dark background (`#031202`) becomes black, the main color (`#75B54B`) light gray and the light `#DFEED5` white.

The positions of the parts on the 1000 × 1000 area follow the unofficial [Citizen Creator by sebastian-tschen](https://github.com/sebastian-tschen/40c3-citizen-creator) (CC0), so the citizens look the same.

## Licenses

- Code: MIT, see [LICENSE](LICENSE).
- Parts and logo: 40C3 design team, CC0 1.0.
- Fonts: Jersey 10 under the SIL Open Font License 1.1, Hack under MIT and the Bitstream Vera License. The license texts are in `assets/` and therefore also in the package.
