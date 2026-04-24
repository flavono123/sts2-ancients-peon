# STS2 Ancients — OpenPeon Sound Pack

<p align="center">
  <img src="assets/darv_portrait.png" alt="Darv" width="96" />
  <img src="assets/neow_portrait.png" alt="Neow" width="96" />
  <img src="assets/nonupeipe_portrait.png" alt="Nonupeipe" width="96" />
  <img src="assets/tanx_portrait.png" alt="Tanx" width="96" />
</p>

<p align="center">
  <i>"The Ancients are listening."</i><br/>
  An <a href="https://openpeon.com">OpenPeon</a> (CESP v1.0) sound pack of
  Ancient voice lines from
  <i>Slay the Spire 2</i> (2026, Mega Crit).
</p>

<p align="center">
  <a href="#installation">Install</a> ·
  <a href="#categories">Categories</a> ·
  <a href="#source">Source</a> ·
  <a href="#copyright--fair-use-notice">License</a>
</p>

---

Every giggle, roar, and pained *"oof"* from the four Ancients that actually
talk — Darv, Neow, Nonupeipe, and Tanx — wired into your Claude Code /
Codex / IDE events.

Of the nine Ancients in *Slay the Spire 2*, five are silent (Orobas,
Pael, Tezcatara, The Architect, and Vakuu — no VO in the game files yet).
This pack covers the remaining four, which together account for all 62
Ancient voice clips currently shipped in `sfx.bank`.

## The Four Vocal Ancients

| Ancient     | Epithet                    | Clips |
|-------------|----------------------------|------:|
| Darv        | The Hoarder                |    20 |
| Neow        | Mother of Resurrection (Exiled) | 9 |
| Nonupeipe   | Serendipity Incarnate      |    16 |
| Tanx        | Khimera King               |    17 |

## Installation

```sh
git clone https://github.com/flavono123/sts2-ancients-peon.git
peon packs install-local sts2-ancients-peon
peon packs use sts2_ancients
```

Preview any category:

```sh
peon preview session.start      # Nonupeipe welcomes + Darv intros
peon preview input.required     # Neow murmurs + Tanx curiosity
peon preview task.error         # Darv pain + Nonupeipe grossed out
```

## Categories

Mapped from the game's internal `sts2_sfx_VO_{darv,neow,nonupeipe,tanx}_*`
events in `sfx.bank`.

| CESP event         | Game event                                           | Clips |
|--------------------|------------------------------------------------------|------:|
| `session.start`    | `nonupeipe_welcome` + `darv_intro`                   |     9 |
| `task.acknowledge` | `tanx_laughter`                                      |     6 |
| `task.complete`    | `darv_excited` + `darv_endeared` + `tanx_roar`       |    12 |
| `task.error`       | `darv_pain` + `nonupeipe_grossed_out`                |     8 |
| `input.required`   | `neow` + `tanx_confusion_curiosity`                  |    14 |
| `resource.limit`   | `darv_fear` + `darv_outta` + `nonupeipe_eeked`       |    10 |
| `user.spam`        | `nonupeipe_giggle`                                   |     3 |

> Darv the Hoarder covers the full emotional arc — introductions when a
> session begins, excited whoops on completion, pained yelps on error,
> and panicked "outta" cries when resources run thin. Neow the Exiled,
> with only a single emotion group (indistinct murmurs), reads as
> perpetual "hmm?" and anchors `input.required`. Nonupeipe's giggles
> and Tanx's laughter cover the lighter, spammier beats. Tanx's roars
> are the triumphant "yes!" at the end of a task.

<p align="center">
  <img src="assets/darv_epoch.png" alt="Darv timeline portrait" width="320" />
  &nbsp;
  <img src="assets/neow_epoch.png" alt="Neow timeline portrait" width="320" />
</p>

**62 clips total · ~46 MB · 48 kHz stereo WAV**

## Silent Ancients

The following Ancients have no VO in `sfx.bank` and are therefore not
represented in this pack:

- **Orobas**
- **Pael**
- **Tezcatara**
- **The Architect**
- **Vakuu**

If Mega Crit ships voice lines for any of them in a future patch, this
pack will be updated.

## Future: per-Ancient splits

Right now the four voiced Ancients share this pack because none of them
— except Darv — has enough emotion variety to cover the CESP categories
on their own. If Mega Crit expands VO for individual Ancients in future
patches (e.g., Tanx gains `greeting` / `thank_yous` / `die`; Neow
develops distinct emotional groups instead of a single murmur bank),
those Ancients will be extracted into their own packs:

- `sts2_darv` — The Hoarder
- `sts2_neow` — Mother of Resurrection (Exiled)
- `sts2_nonupeipe` — Serendipity Incarnate
- `sts2_tanx` — Khimera King

This pack will remain as the "pantheon" compilation after that, or may
retire in favor of the individual packs — depending on how much each
character's VO grows.

## Source

Audio is extracted from the game's FMOD Studio sound banks:

1. Extract `Slay the Spire 2.pck` with
   [GDRE Tools](https://github.com/GDRETools/gdsdecomp):
   ```sh
   "Godot RE Tools.app" --headless \
       --recover="/path/to/Slay the Spire 2.pck" \
       --output-dir=extraction
   ```
2. Decode the Ancient subsongs from `extraction/banks/desktop/sfx.bank`
   with [vgmstream](https://github.com/vgmstream/vgmstream):
   ```sh
   vgmstream-cli -s <subsong_n> -i -o "?n.wav" \
       extraction/banks/desktop/sfx.bank
   ```

All 62 Ancient VO streams (matching `sts2_sfx_VO_{darv,neow,nonupeipe,tanx}_*`)
were extracted, renamed for clarity (the game's `_v<N>_rr<N>` suffix is
stripped to just the variant number), and mapped to CESP categories by
emotional context.

## Copyright & Fair Use Notice

The audio clips in this pack are short excerpts of voice lines from
*Slay the Spire 2*, copyright © 2026 Mega Crit, LLC. All rights reserved
by the original owners. Character artwork in `assets/` is likewise
Mega Crit property.

**This pack is:**
- **Non-commercial** — not sold, not monetized
- **Fan-made** — created out of appreciation for the game
- **Minimal in scope** — only short Ancient VO grunts and a handful of
  illustrative portrait thumbnails are included; no music, no full
  scenes, nothing that could substitute for the original game

This project makes no claim of ownership over any Slay the Spire 2
assets. If Mega Crit or any rights holder objects to this use, the repo
will be taken down promptly upon request.

The pack manifest, scripts, and documentation in this repository are
licensed under [CC-BY-NC-4.0](https://creativecommons.org/licenses/by-nc/4.0/).
Audio and image assets themselves remain the property of their
respective copyright holders.

## Disclaimer

This is an unofficial fan project and is not affiliated with, endorsed
by, or sponsored by Mega Crit, LLC.
