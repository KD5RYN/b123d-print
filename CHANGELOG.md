# Changelog

## 0.3.18 — 2026-12-10

- **A part still left as the `new_part` template says so** (#181): `build_part`, `render_preview`,
  `check` and `export` (failed results and the review-required refusal included) start with a
  NOTICE while the script is still the template, a 40x20x10 placeholder box or, with
  `sketch_first`, a 60x30x4 plate. The comparison leaves out the module docstring, where
  `new_part` puts the name and description, and ignores line endings and trailing spaces; a
  script copied from a bundled example is never flagged. Over HTTP or SSH the notice says the
  client's own file tools do not reach the server: send the whole script with `write_part`. The
  real case: a client edited its downloaded copy, built on the server again and again and got
  the box. `download_part` now says the copy it brings home is for viewing and slicing, ESSENTIALS
  rule 5 and AGENTS.md say the same, and `docs/using/tools.md` matches.
- Printer table: OrcaSlicer 528f6c8f1a4f, adding the Anycubic Kobra 3 Max V2 and the Prusa MK4S
  MMU3 and MK4S MMU3 HF (#187).
- Dependencies: numpy 2.5.5, py-gearworks 0.0.25, `setup-uv` 10.4.0, `create-pull-request`
  8.1.3, `docker/login-action` 4.8.0, `mkdocs-material` 9.8.2 (dev) and `anthropic` 2.16.0
  (eval) (#185, #188).

## 0.3.17 — 2026-11-01

- **Replicate a physical part** (#165): a workflow for copying a part you have in hand, often
  injection-molded, as a printable one. The `replicate_part` prompt plans the measurements (tool,
  datum, three readings for critical sizes, the photos to take) as a draft `MEASURE.md`, sorts
  every dimension into critical (mating interfaces, hole sizes and spacings, fits, sealing and
  bearing faces, snaps, threads, the mating envelope) or free, and proposes what to do with each
  molded feature for FDM, with the reason: draft, coring and thin walls, ribs, sink marks,
  parting lines, ejector marks and gates, living hinges and snaps, molded threads, the material
  change. Rules C1–C12 (sourced, BEST_PRACTICES §19), a docs page and an AGENTS.md section.
- **`replication_spec`** (MCP tool; CLI `b123d-print spec [--strict]`; export format `spec`,
  `<name>_spec.md` in `out/docs/`): `MEASURE.md` with Class, Source, Field and Why changed
  columns, joined with the script's real `Dims` values (variants, derived values and
  `hole_comp()` included), as one table of measured vs modeled values, with flags: a critical
  value still an estimate or not measured, readings spread wider than their accuracy (draft, an
  oval hole), a critical value modeled differently with no reason, a `Field` the script lacks. A
  variant's own changes are labeled, not flagged. Read-only and sandboxed; builds nothing.
- The `plate_2gang_to_1gang` example is now also the replicate example: the molded original's
  drawing in `ref/` (not a mesh) and its `MEASURE.md` replication spec. `new_part` from an
  example copies its `MEASURE.md`.

- **Patterns instead of position loops** (#170). Part scripts place repeated features with
  build123d's `GridLocations`, `PolarLocations`, `HexLocations`, `Locations` and `mirror`, and cut
  or add every copy in one boolean: 400 holes took 0.22 s fused and 10.2 s one boolean at a time
  (900: 0.73 s and 58.6 s). A new guide page, Patterns (its code runs in the tests against the
  pinned build123d), a section in AGENTS.md, the first-result rules, the new-part prompt and the
  part template say so.
- **Five pattern recipes**, tested for their feature counts: `bolt_circle`, `hole_grid`,
  `hex_grille` (whole hex cells with a set web: vents, grilles, lightening), `slot_grille`
  (builder mode) and `grip_ridges`; `ribs` now uses `GridLocations`.
- **A build hint for booleans in loops:** `build_part` and `b123d-print build` say which lines do
  a boolean on every pass of a `for` loop (a literal pair such as `for sx in (-1, 1)` is left
  alone), and a build that times out lists it among the fixes.
- The examples place their repeated features in one boolean (`Locations`, `GridLocations`,
  `mirror`, lists of cutters); every piece keeps its volume, face count and size.
- **Shapes from profiles: four recipes for what boxes and cylinders make badly** (#166), tested:
  `hollow(part, wall, open="top")` hollows any body with an even wall square to the surface
  (build123d `offset(openings=)`), round fillets and curves included, instead of subtracting a
  smaller copy; `transition_loft(a, b, length, wall=, collar_a=, collar_b=, shift=)` lofts from
  one section to another (round to square, big to small) for duct, hose and funnel adapters,
  hollow with open ends; `swept_section(path, section)` sweeps a constant section along a path
  drawn in XY, lying flat, for hooks, handles and rails; `revolved_profile(points, radius=)`
  revolves an (r, z) outline with rounded corners for knobs, pulleys and wheels.
  `section_shape` turns a diameter, `(w, h)` or `(w, h, r)` into a section. AGENTS.md says when
  to use each.
- **Two bundled examples** (CC0): `rounded_enclosure` (a hollowed rounded box and a lid drawn
  from 2D sketches, with Wall, Gap and fit checks) and `hose_adapter` (a round pipe to a
  rounded-rectangle port, standing on the round end without supports).
- **An `organic` design style for natural objects** (#151; also `natural`, `sculpted`,
  `figurine`): fruit, plants, animals, figurines, shells, sculpture. The review asks how the part
  was modeled, not how curved it is: is anything still a box or a cylinder, do the sections vary
  along the length, are the joins blended with big lofted collars, a few defining features and a
  little asymmetry rather than small detail. Its print notes: lay the long curve along the layers,
  a flat base, tree supports, variable layer height. It suggests on sharp outside edges (over 5 %)
  and notes supports on curved faces; no symmetry threshold. The rules are DS-O1..O5 in the
  design guide, whose §4 note that turned down a general "organic" style is rewritten: that was
  about a taste for curves, this is about modeling.
- **Four organic recipes**, tested: `spine_loft(spine, sections)` lofts cross-sections placed
  across a curved spine (a 0 at an end closes it to a point, for a rounded tip);
  `tapered_sweep(path, sections)` sweeps a changing profile along a path
  (`sweep(multisection=True)`) for stems, tentacles and horns; `organic_blend(a, b, at_a, at_b)`
  joins two bodies with a lofted collar that carries on each one's taper, sewn rather than fused
  (a fuse along the tangent join took 30-45 s), instead of a fillet; `flat_base(part, depth)` cuts
  a flat underside so a rounded part stands on the bed.
- **A bundled `banana` example** (CC0): a whole banana lying on its side, body, stem, collar and
  flat base from the four recipes, style `organic`, tree supports. `design_metrics` on it takes
  about 1.5 s and 50 MB, and finds nothing to suggest.
- The rules in the first results (ESSENTIALS), the server instructions, AGENTS.md and the prompts:
  for a natural object, use the `organic` style and start from a recipe, not from primitives.
- **Fix: a lofted body cut flat still reached under the bed for the checks.** OpenCascade
  bounds a face by the whole parameter rectangle of its surface, so a lofted face with a cut
  through it still reported the old lowest point, as deep as the cut: the bed face was flagged as
  an overhang, tip-over found "nothing on the bed", and sizes and layer counts were off. The
  checks, `design_metrics`, the print sheet and the size report now bound such faces from their
  mesh (`render.bbox`).
- **Fix: a 0.00 mm "knife edge" where two curved faces meet in a section.** A section's edges meet
  within about 1e-5 mm, not exactly; the loop's closing point duplicated its first, and the
  near-zero segment between them read as a knife edge at a collar or at the end of a bed strip.
- **New `decorative` design style** (#152) for vases, planters, lamp shades and ornaments
  (aliases `vase`, `planter`, `lamp_shade`, `ornamental`). Its rubric asks for a form that reads
  from a step back (a twist, a taper, a few strong pattern features at least 2 line widths
  across), the vase-mode rules, and for lamp shades thin even walls, LED bulbs and an air gap to
  the bulb. New rules DS-D1..D7 in the design guide, from the PrusaSlicer, OrcaSlicer and Cura
  documentation and lithophane guides (the bulb-gap figure is provisional: one source).
- **Vase mode:** `design_metrics` measures whether every layer is one closed contour and how far
  the wall leans from vertical, inward as well as outward (M16); the decorative style notes
  whether the part can print in vase mode (new style field `vase_mode_note`). A part script says
  it prints in vase mode with `PRINT = {"vase": True, "why": ...}`: the print sheet then gives
  the slicer switch ("Spiral vase" / "Spiralize Outer Contour"), the one-line wall and how to
  widen it, estimates for one wall with no infill and no top, and the layers or the lean that
  cannot print that way. `vase` with `walls`, `infill` or supports is an error.
- **Recipes `twisted_loft`** (a star or polygon section lofted with a twist and a taper;
  `star_section`), **`patterned_surface`** (flutes that follow a revolved profile, straight or
  spiralling; `fluted_section`) and **`vase_shell`** (a solid body of revolution for vase mode
  that refuses a wall leaning past the overhang limit; `vase_lean`).
- New CC0 example **`twisted_vase`**: a six-pointed star with a quarter turn, printed in vase mode.
- **A `toy` design style for toys and children's things** (#153; also `kid_safe`, `kids`,
  `child_safe`, `children`). Its rules (DS-K1..K7 in the
  [design guide](https://kd5ryn.github.io/b123d-print/DESIGN_GUIDE/#37-toy-kid-safe)) come from the
  toy-safety rules themselves: 16 CFR 1501 and 1500.48-.53, ASTM F963, EN 71-1 and Canada's Toys
  Regulations: no piece that fits the small parts cylinder (31.7 mm across, 25.4-57.1 mm deep),
  nothing a child can grip that breaks off small under the use-and-abuse pull and twist, every edge
  rounded, no 5-12.7 mm finger traps, sturdy walls, and a note on material and food contact. It
  flags likely problems; it is not a safety certification, and every toy review says so.
- **`design_metrics` measures three new things** (fast, from the mesh and the symmetry grid):
  whether the whole part fits the small parts cylinder, tried in many orientations (M17); a small
  feature on a root too thin for a child's 90 N pull or 0.45 Nm twist (M18); round holes a finger
  can get stuck in (M19). New style-file fields: `small_parts_check`, `min_neck_safety`,
  `finger_holes_check`, `toy_material_note`.
- **Text on curved faces and along paths** (#168): the `text_on_surface` recipe wraps text onto
  a cylinder, cone, sphere, revolved or spline face (`method="wrap"`, keeps the letters' size;
  a closed face's seam is handled) or projects it across face edges (`method="project"`), raised
  or sunk along the surface normal; `text_on_path` follows an arc on a round tag or lid;
  `text_label` takes several lines (`text_align`) and a `font_path`. The text is its own solid, so
  it can be a second-colour inlay (`part & text`). New CC0 example **`text_knob`**: a 6 mm D-shaft
  knob with "VOL" wrapped into its tapered side and "VOLUME" sunk along an arc on top.
- **The validity check fails on a face that does not mesh** (a hole in the exported STL/3MF), as
  a boolean of wrapped text with a revolved spline face sometimes leaves.
- **Fix: the thin-feature check read wide strokes at an angle as thin walls.** An XZ or YZ
  section grazing the upright corner of a letter on an arc cut a 0.02 mm sliver in both planes,
  which then confirmed each other. A wall thin across a level direction is upright, and only the
  XY section, which shows its true thickness, now confirms it and gives its size.
- **Multi-colour parts: several bodies in one 3MF object** (#167). `bodies(base=..., inlay=(shape,
  "white"))` declares bodies that print together (a text or logo inlay on an AMS / MMU printer),
  as a part, a dict value or a lazy piece. The 3MF holds one object with a named, coloured part
  per body, in order (the slicer loads it as one object with parts; give each its filament);
  STEP keeps the names and colours; STL writes the union plus one file per body; renders and the
  GLB draw each body in its colour; the build cache keeps them. The checks run on the bodies'
  union, and a new automatic `bodies` check fails on bodies that overlap and warns on one that
  touches no other or is narrower than a line width. The print sheet gets a **Bodies
  (multi-colour)** table and the layers the bodies share. New `inlay` recipe (the pocket cut by
  the insert itself) and an `inlay_tag` example.
- **Sketch first, an option the AI offers per part** (#169): for parts that are mostly a 2D
  shape made solid (brackets, plates, clips, spacers; knobs and pulleys; hooks and handles), the
  2D sketch is drawn and confirmed before any 3D. A script's optional `sketches(d)` hook returns
  named 2D shapes, lazy like pieces; `render_sketch` (CLI `b123d-print sketch`) draws one on a
  mm grid with automatic dimensions (overall size, holes and slots grouped by size, inside corner
  radii, centres as ordinates from the lower-left corner) and runs the sketch checks: one closed
  region, narrowest neck against `min_wall`, inside corners under R0.5, holes under 1 mm, the
  bed. `new_part(..., sketch_first=True)` / `b123d-print new --sketch` scaffolds it. New recipes
  `rounded_outline(points, radii)` (one radius per corner; refuses radii that do not fit, where
  FilletPolyline would make a bad face silently) and `slot(a, b, width)`, a bundled
  `sketch_bracket` example, and a [Sketch first](https://kd5ryn.github.io/b123d-print/using/sketch-first/) page.

## 0.3.16 — 2026-10-28

- **`deploy/compose.yaml` passes `B123D_PRINT_LINK_TTL`** to the server, so how long download,
  zip, 3D view and upload links last can be set in `deploy/.env` (default still 1 hour).
- **Fix: the style review crashed on lofted (organic) parts on the shared server** (#150).
  `design_metrics`' symmetry measure ran three OpenCascade booleans of the part with its mirror
  image. On a lofted banana that took 7 s and about 1 GB extra (1.7 GB peak), and on Linux it went
  over the 2 GB per-job memory cap. OpenCascade aborted instead of raising, so the job crashed.
  Symmetry is now measured on an occupancy grid built from mesh sections: 0.2 s and a few MB, the
  same values within 0.03 on every bundled example, and it no longer gives up where the boolean
  failed (`jar_lid`).
- **Jobs never write core dumps:** each job runs with `RLIMIT_CORE` 0. The crashed job had left a
  1.7 GB `core` file in the part's `out/`. The out/ tidy filed it under `docs/`, and
  `download_part` refused the part as too large. `core`/`core.<n>` files are also never sorted,
  listed or downloaded.
- **A crash under the memory cap says so:** a job that dies of SIGABRT, SIGSEGV or SIGBUS while a
  cap is set is reported as "crashed …, most likely because it ran out of memory: the limit is
  N GB per job", with advice, instead of "worker exited … and no result".

## 0.3.15 — 2026-10-25

- **Models keep to the design workflow: a review checklist in the tool results** (#146). Models,
  non-Claude ones above all, skipped the style, `design_metrics` and `suggest_orientation` and
  went straight to export. The server now keeps, per part and per version of its script (a hash:
  any edit starts afresh), which steps ran: a style, a passing check, preview and section,
  `design_metrics` with the part's style, `suggest_orientation`. `build_part`, `check`,
  `design_metrics` and `export` end with one short **Before printing** block: only the missing
  steps, each with the exact call, or one "Ready to print" line; shown unchanged again, it is just
  the next call. It is stored in `out/.cache/review.json`, the same locally, over HTTP and over
  SSH. Calibration coupons say `"review": "exempt"` in `PRINT` (a new key) and get none.
- **`export` notices skipped steps.** The new `review` setting (workspace or user config, or
  `B123D_PRINT_REVIEW`): `warn` (default) exports, starts the result with `Exported WITHOUT ...`
  and adds a **Design review** section to the print sheet; `required` refuses until the steps
  are done, unless `export(..., skip_review="<the user's reason>")`, which the print sheet
  records; `off` is the old behaviour.
- The rules in the first results (ESSENTIALS) and the descriptions of `design_metrics`,
  `suggest_orientation` and `export` now give the whole order: sizes, style, build, preview and
  section, check, `design_metrics`, `suggest_orientation`, export.

## 0.3.14 — 2026-10-25

- **Fix: Linux sandbox could not start a uv-managed Python.** With `uvx b123d-print` on Linux,
  the job's `bin/python` links into uv's minor-version folder (`cpython-3.12-linux-x86_64-gnu`,
  itself a link to `cpython-3.12.15-...`). Bubblewrap hides HOME behind a tmpfs and bound only
  the link's target, so that path did not exist in the sandbox and every build failed with
  `bwrap: execvp .../bin/python: No such file or directory`. The sandbox now also binds each
  folder on the interpreter's symlink chain, read-only, and still nothing else of HOME or the uv
  cache. CI only caught it once the GitHub runners stopped providing a system Python 3.12; the
  `wheel` job now forces a uv-managed Python (`UV_PYTHON_PREFERENCE=only-managed`).
- Dependencies: `setup-uv` 10.3.1, `gh-action-pypi-publish` 1.14.3 (GHSA-5xjx-3w67-w9x9),
  `anthropic` 1.17.0 (dev), and a new `python:3.12-slim-bookworm` digest (#138, #139, #140).

## 0.3.13 — 2026-10-24

- **Fix: every build failed with "Can't fork" after about 8 hours on the Docker deployment**
  (0.3.12). The worker's healthcheck runs a bubblewrap probe every 30 s, and each one left an
  orphaned process behind. Process 1 in the container was the worker itself, which never reaps
  orphans, so the zombies piled up. 0.3.12's new `pids_limit: 1024` turned that slow leak into
  a hard failure. The image now runs **`tini`** as process 1, which reaps them. Restarting the
  worker container clears an affected 0.3.12 server until it is upgraded.
- **The monitoring catches it next time:** the worker checks its container's process limit every
  10 s. At 80 % in use it logs why and writes `worker.degraded`, its Docker healthcheck turns
  unhealthy, and `/health` answers 503 with `"worker": "degraded"`. Before, `/health` only knew
  that the worker's heartbeat was fresh. CI now runs the healthcheck repeatedly and fails if any
  zombie stays behind in the worker.

## 0.3.12 — 2026-10-22

- **Fair build slots on a shared server** (#73, #71): one client could fill every build slot and
  make everyone else wait (a 3 s `measure` took 28.5 s behind another client's six builds). The
  single first-come queue is replaced by a fair one (`sched.py`): a free slot goes to the client
  (token) with the fewest builds running, round-robin, and one client's own calls keep their
  order. `--quick-slots` (default 1 over HTTP with 2+ slots) keeps a slot for quick calls
  (`measure`, `section`, `list_faces`, `list_edges`, `hardware_list`), so they never wait behind
  long builds. `--client-jobs` (default 4 over HTTP) caps the calls one client may have running
  and waiting: more are refused at once with "server busy: you have 4 jobs running or queued
  ...; wait for one to finish", not queued without end, and a call that waited a whole
  `--timeout` for a slot is refused instead of starting after its client gave up. A `check`
  splits over at most 2 workers (3 on 4 cores was slower), and over 1 while another client
  waits. The worker container also claims queued jobs round-robin by client. `--max-builds`
  keeps its meaning: builds at once, all clients together. Over stdio and SSH (one client) the
  only change is the check split.
- **Memory limit per build** (#71): `--max-memory` / `B123D_PRINT_MAX_MEMORY` (default `2g`;
  `0` = no limit). A build over it fails with "the build used more than 2 GB of memory, the limit
  per job on this server" and the server and other builds go on, instead of the kernel's OOM
  killer taking other clients' builds with it. Linux: `RLIMIT_DATA`, set before bubblewrap starts
  so the job cannot raise it; Windows: the Job Object's memory limit; macOS has none. The Compose
  worker gets `mem_limit` (`B123D_PRINT_WORKER_MEMORY`, default `6g`) and `pids_limit: 1024` as
  the backstop, and a job the kernel kills is reported as most likely out of memory, not as a
  shutdown. `list_parts` reports the limits.

- **Uploads streamed to disk, a few at a time** (#132, #71): a signed upload link
  (`upload_reference`, `curl -fT`) used to collect the whole file, up to 50 MB, in the server's
  memory, with no limit on how many ran at once. Now the body goes to a hidden temp file next to
  the target (`ref/.<name>.<random>.part`) in pieces of about 1 MB and is renamed into place once
  it is all there and checked, so the file is never seen half written. Too large, refused, failed
  or cut off, the temp file is removed; one a stopped server left behind goes a day later.
  Chunked bodies work as well as ones with `Content-Length`. `--client-uploads` (default 2,
  `B123D_PRINT_CLIENT_UPLOADS`) and `--max-uploads` (default 8, `B123D_PRINT_MAX_UPLOADS`) cap
  uploads at once per token and in all; more are refused before the body is read with "server
  busy: ..." (HTTP 429 / 503). New links end in `?by=<token name>`, covered by the signature, so
  the cap counts the token that asked for the link; links from 0.3.11 still work until they
  expire (counted per workspace). Not-replacing links now cannot replace a file that another
  upload stored meanwhile (a hard link, which fails when the name exists). Every other check
  (signature, purpose, expiry, 50 MB, names, symlinks, content) is unchanged.

## 0.3.11 — 2026-10-21

- **`out/` sorted into folders, and a "What to save" page** (#124): every export used to write
  everything into one flat `parts/<name>/out/` list. Now `out/print/` holds what you open in the
  slicer (3MF, STL and the print sheet; fit-test templates in `out/print/templates/`),
  `out/cad/` STEP and GLB, `out/images/` previews, sections, before/after and compare pictures,
  and `out/docs/` the BOM, hardware JSON and the offline 3D view; `out/README.md` lists the
  files to slice. Local, HTTP (`download_part`, signed links, the 3D view) and SSH (`b123d-print
  pull`) all give the same tree, and the `formats` filter works as before. Old flat parts: the
  next export (or any tool run on the part, or a `pull` into the folder) moves the old files
  into their folders, so a part never has both layouts; downloading an old flat part still
  works. A 0.3.1–0.3.10 client pulling over SSH from a 0.3.11 server still gets a flat `out/`;
  upgrade it for the folders. Signed links and pulls only reach files in `out/` and these
  folders, never through a symlink. New page: [What to save](https://kd5ryn.github.io/b123d-print/using/what-to-save/)
  (only the script, `ref/` and `b123d-print.toml` need keeping; on a shared server, the copy
  `download_part` brings home is your record).

- **Version history, and resuming a project on a shared server** (#125): `b123d-print init` and
  first-run setup offer to keep a version history of the project folder (git underneath; nothing
  without a yes; `init --git` / `--no-git`), with a `.gitignore` that keeps out `out/`, downloaded
  zips, tokens, client configs and caches. New MCP tools `save_version`, `list_versions`,
  `restore_version` and CLI commands `save`, `versions`, `restore`, in plain words ("Saved
  shelf_bracket as version 3: ARM_L 115 → 130"). A save takes each part's script, `ref/`,
  `MEASURE.md`, the `.py` files beside the script and `b123d-print.toml`. Going back saves the
  old files as a new version: no reset, no lost history, files added later kept, refused while
  the part has unsaved changes. The agent offers "Save this version?" after a change that built
  and passed its checks and never saves on its own. Git runs with a fixed argument list, the
  repository's hooks and fsmonitor off, and refuses a repository whose own config defines a
  filter. On a shared (HTTP/SSH) server the history stays on the user's machine: the tools run
  no git there and return the commands for the project folder, and a part missing on the server
  (removed after 30 days unused) is resumed from the user's copy with `new_part`, `write_part`
  and `upload_reference`. [What to save](https://kd5ryn.github.io/b123d-print/using/what-to-save/)
  has "Versions" and "Resume a project later".

## 0.3.10 — 2026-10-21

- **Calibration per printer on shared servers, and printer nicknames** (#121): on an HTTP or
  SSH server, `save_setup` stored `hole_comp` for every printer of the workspace, so switching
  printers kept the old printer's numbers. Measured values (`hole_comp`, `hole_comp_h`, the fits,
  `max_overhang`, `max_bridge`) now go to `[calibration."<printer>/<material>"]` tables in the
  workspace's `b123d-print.toml`, the same shape as `calibration.toml`, and `use_printer`
  switches them with the printer. `save_setup` takes the other coupon results too
  (`calibration={"clearance": 0.18}`). Old flat values still load and still win; `save_setup`
  points them out, and `save_setup(move_flat=True)` moves them under the active printer.
  `b123d-print printer calibrate --workspace` writes the same tables locally; `calibration.toml`
  works as before. **Nicknames** for two printers of the same model:
  `use_printer(name="bambu_lab_p2s", nickname="p2s-garage")` (CLI: `printer use bambu_lab_p2s
  --nickname p2s-garage`); each keeps its own calibration, and `list_parts` shows the active one
  with its measured values ([docs](https://kd5ryn.github.io/b123d-print/using/printer-profiles/#two-printers-of-the-same-model)).
- **Holes are corrected in the slicer by default** (#121): models stay true to size (a 4 mm
  hole is cut at 4.00; a hole for a 4 mm dowel at 4 + 2 × clearance), and the hole coupon's
  result goes into the slicer's X-Y hole compensation: half the diameter error, per side. The
  setup and `calibrate_hole_comp` prompts say so and give the number; the `hole_comp` check no
  longer warns that holes print small, it reminds you to set the slicer's hole compensation
  (`printer calibrate hole_comp 0` or `save_setup(hole_comp=0)` records that you did).
  `hole_comp` / `hole_comp_h` stay as an opt-in (default 0) to build the correction into the
  files; then `export`, the build output, `save_setup` and the print sheet say in capitals that
  every hole is cut that much larger, for that printer only, with the slicer's X-Y hole
  compensation at 0. The fit coupon is printed with the same slicer settings as real parts. The
  docs give the calibration order: the slicer's XYZ cube for shrinkage (per filament, in the
  slicer; no new coupon or scale setting), then the hole, fit and overhang/bridge coupons,
  redone when the slicer's compensation or the filament changes. The agent's dimension list
  says whether a hole's size is the printed hole or what goes in it, and its report gives each
  hole's cut size ([docs](https://kd5ryn.github.io/b123d-print/using/hole-compensation/)).
- **Print intent** (#115): the print sheet told the hole-compensation coupon to use supports,
  although the coupon tests holes printed without them. A part script now states how it must be
  printed with a `PRINT` mapping (module level, or in `Dims` per variant): `supports` (`none`,
  `auto`, `build_plate_only`, `tree`), `walls`, `infill`, `infill_pattern`, `brim`,
  `orientation: "locked"`, and a required `why`. Unknown keys and bad values are errors that list
  the valid ones. It overrides the recommendation, never the facts: the sheet still lists the
  faces that would need supports, then "**Supports: none, set by the part**: <why>". Every
  recommendation now names its source: *set by the part*, *your settings* (new `supports`,
  `walls`, `infill` settings) or *suggested from the geometry/style*; walls and infill feed the
  estimates. With `supports: "none"` the overhang and bridge checks report their findings as
  accepted (OK, with the why) instead of warning; a FAIL is never turned into a pass.
  `suggest_orientation` notes a locked orientation. The hole, fit and overhang/bridge coupons
  declare it ([docs](https://kd5ryn.github.io/b123d-print/scripts/convention/#print-intent)).
- **A hardware list to order from** (#116): the bought parts a script declares in `hardware(d)`
  now come out as one readable table, Qty | Item | Specification | Used for | Source/link |
  Status. Identical items are merged and summed, items without a confirmed specification say
  **check before ordering**, and a total line ends it. The new `hardware_list` tool returns it
  in the result, for the assistant to show in chat. `count=` multiplies it ("for 4 brackets"),
  several parts (or the whole workspace) merge into one list, and `format="csv"` returns CSV.
  It runs sandboxed and builds nothing. CLI: `b123d-print bom [parts] [--count N] [--csv]`. Two
  opt-in export formats write the same list: `bom` (`<name>[_<variant>]_bom.md`, readable as
  plain text and on GitHub) and `bom_csv` (`_bom.csv`, UTF-8, RFC 4180, guarded against
  spreadsheet formula injection). Both are included in `all` and in the download/pull filters.
  The print sheet's hardware table points to the list
  ([docs](https://kd5ryn.github.io/b123d-print/using/slicing/#what-do-i-need-to-buy)).
- The download/pull format filters now tell the text formats apart by name: `print` brings only
  `*_print.md`, so it no longer brings the `_bom.md` too.

## 0.3.9 — 2026-10-21

- **The workflow rules reach every client** (#110): non-Claude clients (OpenCode, Qwen Code,
  Grok Build, Antigravity with Gemini) passed neither the `b123d-print://guide` resource nor the
  server instructions to the model, so it modeled on guessed dimensions and left exports on the
  server. Now: a `read_guide` tool returns the guide (`essentials=true`: a short checklist); the
  results of `list_parts`, `new_part` and a part's first `write_part` end with that checklist
  (confirm dimensions and wait, named `Dims` in mm, verify, bring the files home); the first 512
  characters of the server instructions (all Codex keeps) state those rules and "call read_guide"
  on their own; `new_part`, `write_part` and `export` descriptions name the rules they need
  ([docs](https://kd5ryn.github.io/b123d-print/using/tools/)). Measured with `gemma4:31b-cloud` on the
  new `ask_missing_dims` eval task (below): 0 of 8 runs asked first before, 7 of 8 after.
- **OpenCode**, **Qwen Code** and **pi** are documented, tested clients ([docs](https://kd5ryn.github.io/b123d-print/getting-started/mcp-clients/#opencode)):
  OpenCode's own config format (`"mcp"`, `"type": "remote"`), Qwen Code's (`httpUrl`) and pi's (`pi mcp add`, a
  `description` for the system prompt, a longer `timeout`; its `description` now says "call read_guide first"), all tested over HTTP with the Ollama model `gemma4:31b-cloud`. The client table also marks Claude Desktop, Claude Code, Antigravity,
  Codex and Grok Build as tested, and the Codex snippets raise its 60 s tool timeout.
- `token add` prints ready-to-paste config for each tested client: Claude Code, OpenCode, Qwen Code, pi,
  Antigravity, Codex (token from an environment variable) and Grok Build, besides the generic
  JSON.
- Eval: dialog tasks score an agent's first turn instead of a script; the first one,
  `ask_missing_dims`, leaves the sizes out and passes only when the agent lists what it has and
  needs, asks, and writes nothing. A new `ollama` agent runs any OpenAI-compatible endpoint (a
  local Ollama by default), and `B123D_EVAL_INSTRUCTIONS=full|512|none` imitates clients that
  keep all, the first 512 characters or none of the server instructions
  ([docs](https://kd5ryn.github.io/b123d-print/contributing/evals/)).

## 0.3.8 — 2026-10-20

**Upgrade shared servers.** Workspace isolation below closes two security advisories that are
published with this release.

- **Workspace isolation on a shared server** ([docs](https://kd5ryn.github.io/b123d-print/using/sandbox/#what-keeps-workspaces-apart)):
  per-job mounts so one client's part script cannot reach another client's files, the job queue or
  the shared config. The macOS and Linux sandboxes bind or allow only the job's own workspace, the
  Python install and its config, and hide the rest; each workspace gets its own Matplotlib cache.
  The Docker HTTP deployment's network-less `worker` container now runs each job in its own
  bubblewrap mount namespace; it needs unprivileged user namespaces, so `deploy/compose.yaml` ships
  a custom seccomp profile (`deploy/seccomp-bwrap.json`) and `apparmor:unconfined` for the worker,
  and if the sandbox cannot start the worker **refuses jobs and reports unhealthy** instead of
  running them unisolated (`B123D_PRINT_SANDBOX=none` is the explicit opt-out). The audit hook
  captures its configuration and avoids rebindable names when it is installed and refuses reads of
  other workspaces and the tokens file; it remains best-effort defense in depth, not an isolation
  boundary on its own.

- **Wall mounts** (#99, [recipes](https://kd5ryn.github.io/b123d-print/using/recipes/)): `keyhole_mount` and
  `mounting_slot` recipes for hanging parts on existing screws. Screw sizes come from the ISO 273
  clearance and ISO 4762 socket-head tables, or explicit diameters; adjustment travel and an
  optional head recess that leaves a retaining lip. A printable fit coupon and section drawings
  in the docs.
- **PCB supports** (#98, [recipes](https://kd5ryn.github.io/b123d-print/using/recipes/)): `pcb_standoff`, a
  `pcb_board` stand-in and sourced mounting patterns for the Raspberry Pi Zero (v1.2 drawing) and
  Pico (RP2040 Rev3 datasheet); custom hole coordinates too. Pilot sizes stay explicit and hole
  compensation is applied once.
- **Hardware bill of materials** (#100): a part script can declare the bought parts with
  `hardware(d)` (quantities per variant, specification, confirmed or not, source and units). The
  print sheet lists them, and `formats="hardware"` (or `all`) exports a versioned
  `<name>_hardware.json`. `Hardware.from_bd_warehouse` reuses bd_warehouse's fastener data, and a
  declared item can bring an imported STL/STEP/3MF model as an assembly stand-in. HTTP and SSH
  downloads include the JSON when asked.
- Tests: the end-to-end and real-SSH fixtures give a build 120 s (was 60 s) as a hang guard; the
  calibration coupon's metrics needed more on slow runners. Production limits are unchanged.

## 0.3.7 — 2026-10-20

- **Place assembly pieces by contact** ([docs](https://kd5ryn.github.io/b123d-print/using/fit/#placing-pieces-by-contact), #56):
  `place_on(piece, face_a, target, face_b, offset=0.0, spin=0.0, shift=(0.0, 0.0))` turns and
  moves `piece` so its flat `face_a` rests on `target`'s flat `face_b` (coplanar, opposed
  outward normals; faces picked by global side `"bottom"` / `"top"` / `"+X"`, `list_faces` id,
  point or `Face`), and `align_axis(piece, axis_a, target, axis_b=None, *, clock=None, offset=None,
  flip=False, keep_contact=None)` lines up round holes, bosses or pins coaxially across pieces
  (sliding in the contact plane after `place_on`, with `clock=` to clock around a second hole/pin
  pair). Preserves `Part.label` and `Part.color`.
- **The MCP server starts in about a second and holds ~66 MB** instead of ~6 s and ~440 MB
  (#76): `import b123d_print` and the server front no longer load build123d, OCP, matplotlib or
  scipy, which only the sandboxed workers need. The package's names (`Wall`, `import_model`,
  `render`, ...) are imported when first used, so part scripts' `from b123d_print import ...`
  is unchanged; `find_parts`, `resolve_part` and `timing_lines` now live in the light
  `b123d_print.partfiles` (still importable from `project`). The CLI's light commands start
  faster too. A test keeps it that way.
- **`check` reuses each unchanged piece's findings** (#72): the worker saves the findings of the
  per-piece checks (thin features, overhang, holes, bed edge, tip-over, gaps within a piece, and
  `Wall` / `Probe` in the print frame) in the part's `out/.cache/`, keyed by the piece's geometry,
  the check's arguments, the settings and the b123d-print code. After changing one piece only
  that piece is checked again; checks across pieces (overlap, `Mates`, `Gap` between parts,
  `frame="assembly"`, `Motion`, `Slide`) and the build-volume fit always run. A broken entry is
  rechecked; `fresh=True` checks everything again.
- **`export` writes only what changed** (#75): each file it writes is stamped (in `out/.cache/`)
  with what it was made from; a file still as written for the same pieces, format and code is
  left alone, and a file you edit or delete is written again. Fit-test templates are cached by
  the piece they are cut from and their spec. Without `png`, export no longer builds the
  assembly. Template previews (`_template_<id>.png`, `_where.png`) from `export` are now ~800 px
  wide; `make_template` keeps them full size. `tools/bench_multi_piece.py --check` times it.
- **Antigravity** ([docs](https://kd5ryn.github.io/b123d-print/getting-started/mcp-clients/#antigravity-agy-cli-and-ide)):
  Google Antigravity (the `agy` CLI and the IDE, driving Gemini) is a documented, tested client:
  the global (`~/.gemini/config/mcp_config.json`) and per-project (`.agents/`) config with
  `serverUrl` and a Bearer header, reloading with `/mcp`, approvals (`permissions.allow` with
  `mcp(b123d-print/*)` and `command(unzip)`; one command at a time, no `&&` or pipes), and
  bringing the files home from a shell without network. Gemini CLI's section gains the remote
  (`httpUrl`) config. The FAQ and Troubleshooting cover a part left on the server.
- **Files home by default**: on a remote server (HTTP or SSH), the results of `export` and
  `make_template` end with a **NEXT STEP**: a part is not done until its files are on the user's
  machine, with the exact `download_part` call, and `download_part(name, embed=True)` when the
  agent's shell has no network and the part fits the 8 MB embed limit. The server instructions,
  `AGENTS.md` (the `b123d-print://guide` resource) and the prompts say the same.
  `download_part(embed=True)` now also works over SSH, and an embedded zip comes with the one
  `unzip -o <saved zip> -d <project folder>` command. Locally (stdio) nothing changes. The HTTP
  end-to-end test runs the Antigravity flow: export, `download_part(embed=True)`, unzip into a
  fresh project folder, compare.

- **Pinned build tooling** (#70): every GitHub Action in the workflows is pinned to a full commit
  SHA (version in a comment), including `pypa/gh-action-pypi-publish`, which tracked the
  `release/v1` branch (now v1.14.2), and the Dockerfile's `python:3.12-slim-bookworm` and
  `ghcr.io/astral-sh/uv:0.13.0` images by their multi-arch index digest. A moved upstream tag can
  no longer run in the release jobs that hold OIDC, package or write tokens, and the GHCR image
  is built from known bases. Dependabot updates them weekly (one grouped PR for actions, one for
  images), and CI fails on an unpinned `uses:` or base image. How to update the pins by hand:
  [Releasing](https://kd5ryn.github.io/b123d-print/contributing/releasing/#pinned-actions-and-images).
- **First-run setup** ([docs](https://kd5ryn.github.io/b123d-print/getting-started/quick-start/#tell-it-your-printer), #66):
  `b123d-print setup` asks for the printer (search words, then pick one), material, export
  formats, default style and a measured hole compensation, and writes them to the user config
  (`--workspace`: the workspace's `b123d-print.toml`; with a printer, hole compensation goes to
  its calibration for that material). Flags for scripted use (`--printer`, `--material`,
  `--formats`, `--style`, `--hole-comp`, `--hole-comp-h`, `--no-input`). A value already set is
  never replaced without a yes or `--overwrite`. Over MCP, the new prompt `setup_workspace` walks
  the assistant through the same questions and the coupons (hole, fit, overhang and bridge, in
  that order), and the new tool `save_setup` saves the answers (where `use_printer` saves:
  per workspace on a shared server), reporting values already set as conflicts until
  `overwrite=true`. `list_parts` in generic mode now tells the assistant to offer setup, and
  `AGENTS.md` says to offer it once before the first part. Quick start has a "Tell it your
  printer" step.
- **Tutorials** ([docs](https://kd5ryn.github.io/b123d-print/tutorials/first-bracket/), #68): a
  new "Start here" section with two end-to-end sessions recorded from the real server: a shelf
  bracket from install to print (setup, confirming dimensions, sections, checks, the structural
  design review, `suggest_orientation` with a load, a fit-test template, export, files home
  locally and on a shared server, the slicer and print sheet, then "the holes are tight"), and a
  remix of a downloaded STL (where the file goes, `describe_model`, the license, MODIFY,
  inherited findings, `before_after` and `compare`, a template, export, attribution).

## 0.3.6 — 2026-10-20

- **From part to print** ([docs](https://kd5ryn.github.io/b123d-print/using/slicing/), #65): a new
  page on taking an exported part into Bambu Studio, OrcaSlicer and PrusaSlicer: which file (3MF,
  STL or STEP) and why, keeping the exported print orientation, walls and infill (the
  `structural` style's 4-6 walls), hole compensation once (the CAD's, not the slicer's too),
  elephant's foot, supports and brims from the checks, the expected Bambu "invalid config"
  message, and parts with several pieces. New export format **`print`** (off by default; `all`
  includes it): `out/<name>[_<variant>]_print.md`, a one-page print sheet per variant with each
  piece's size, volume, filament and time (the design_metrics estimates), the faces that need
  supports, long bridges, tip-over and brim advice, the material and printer, walls and infill
  for the part's style, screw holes that want more walls, the script's `Wall` checks, the fits
  and hole compensation applied, and the script's new optional `PRINT_NOTES` (assembly order,
  glue, inserts). About a second per piece; `download_part` and `b123d-print pull` bring it home.
- **More MCP clients** ([docs](https://kd5ryn.github.io/b123d-print/getting-started/mcp-clients/#which-clients), #67):
  a table of clients (local or remote, Bearer header, images to the model, prompts, tested or
  not) and setup from each client's own docs for claude.ai custom connectors, ChatGPT, Grok
  (xAI's Grok Build and superagent-ai/grok-cli), Windsurf, Zed and LM Studio, plus a local
  stdio proxy (`mcp-remote`, `mcp-proxy`) for clients that can start a command but can't send a
  header. The HTTP page says plainly which clients can't send a Bearer header (ChatGPT; claude.ai
  without the Request headers beta), what to do instead, and why tokens in URLs are not offered.
- **FAQ** ([docs](https://kd5ryn.github.io/b123d-print/faq/), #69): the questions a new user has
  (skills, assistants and cost, plugin vs MCP server vs Docker, install, units, why holes print
  small, accuracy, the slicer, timeouts, where files go, updating, privacy and network, the
  sandbox messages, Windows), each linking to the page with the details; and a **Print
  problems** table in Troubleshooting (fits, holes, warping, tip-over, layer breaks, too big for
  the bed, an assistant that skips the checks).

- **Choose fillet and chamfer edges by id** ([docs](https://kd5ryn.github.io/b123d-print/using/tools/#choosing-edges-for-fillets-and-chamfers), #53).
  New tool `list_edges` (CLI `b123d-print edges`), like `list_faces`: every edge with a stable
  id, its type (line, circle, arc, ellipse, spline), length, end points or center and radius,
  whether it is convex, concave (an inside corner), tangent or a seam, and the two faces it
  joins (flat ones by their `list_faces` id); filters by face, type, convexity and nearness to a
  point. `highlight=<ids>` draws the chosen edges in red and returns a selector for them: the
  shortest `filter_by`/`group_by`/`sort_by` chain (on `part.edges()`, an outermost face's edges,
  or the new `convex_edges(part)` / `concave_edges(part)`) that selects exactly those edges,
  checked by evaluating it on the part, to put in the script instead of ids that change with
  the model. The fillet and chamfer diagnosis now points to `list_edges`.

- **Motion clearance** ([docs](https://kd5ryn.github.io/b123d-print/using/checks/#motion-clearance)):
  new check specs `Motion` (a piece of `assembly(d)` turned about an axis between two angles: a
  hinge, a flip lid, a latch) and `Slide` (moved along a direction: a drawer, a sliding lid),
  declared in `checks(d)` and run by `check`. The motion is sampled coarsely, split where a
  collision could hide between two steps, then the first contact is bisected or the smallest
  clearance closed in on (`max_evals` caps it; bounding-box prefilters skip far pairs). The
  result gives the smallest clearance with its angle or position, the first collision with the
  interference volume, and a render and section of the worst pose in `out/`. New example
  `flip_hinge`: the print-in-place hinge recipe folded 180° with every gap held at 0.2 mm
  (folded 220° it fails where the leaves meet); typical print-in-place clearances are in the docs.

**Eval benchmarks for orientation and coordinate mistakes**
([docs](https://kd5ryn.github.io/b123d-print/contributing/evals/#benchmarks-orientation-coordinates-mirrors-units-assemblies),
repo-only tooling in `eval/`, not in the package): five written tasks in `eval/benchmarks.toml`,
each scored pass/fail on the agent's script, to catch regressions when the model changes: a shelf
bracket described in use (built on Z=0, ranked at or near the top by `suggest_orientation`, no
large supports, no tip-over), holes dimensioned from a corner datum with the origin at the centre,
a left/right mirror pair (a mirror image, not a copy), a plate drawn in inches, and a box with a
screwed lid whose `assembly(d)` must pass `check_fit`. Shared scorers in
`eval/b123d_eval/scoring.py` build the script once in the sandbox and read the geometry
(`pieces`, `on_bed`, `size`, `origin`, `holes`, `orientation`, `supports`, `tip_over`, `compare`,
`mirror_of`, `fit`). Each task has a reference script and known bad scripts; `eval/run.py
selftest` (and CI) scores them all with no model. `eval/run.py run --suite bench` runs an agent on
them and writes a report of every check.

## 0.3.5 — 2026-10-19

- **HTTP: the workspace is resolved once.** The auth layer works out the request's workspace and the
  tools use exactly that one. A request that names the workspace more than once, or differently in
  `?workspace=` and the `X-B123D-Workspace` header, is refused with 400. Upgrade shared HTTP servers
  with named tokens.

## 0.3.4 — 2026-10-19

**Fix and adjust parts with fewer rewrites and less guessing**
([docs](https://kd5ryn.github.io/b123d-print/using/tools/#build-failures-dimensions-and-measurements)):
- **Build-failure diagnosis.** A failed `build_part`, `render_preview`, `section`, `check` or
  `export` result now carries a `DIAGNOSIS`: the likely cause, where (file, line, function, code
  and the piece being built), the evidence read from the failing build123d call, and specific
  fixes ("fillet r 3 on edges between faces 4 mm wide: try r <= 1.9 (R in Dims: set_params(...))").
  Covers fillets and chamfers, 2D offsets (splines: offset a polyline), 3D offsets and shells,
  booleans (coplanar, tangent, slivers, "Unable to clean"), lofts, sweeps, extrusions, missing
  `Dims` fields, `build()` returning the wrong type, empty selections, missing imports, and
  timeouts, which now name the piece that was building (the worker reports its progress). A
  build that runs but is invalid, empty, 2D or off the bed gets `problems` in `build_part`.
  New tool `diagnose_failure` (CLI `b123d-print diagnose`): each piece built on its own, the
  largest fillet radius that works, bad faces and edges, tiny edges and sliver faces of an
  invalid solid, and whether `fix()` repairs it.
- **Change one dimension.** New tools `params` (the `Dims` fields with type, value and source
  comment, derived values, variant overrides; read from the ast, never run) and `set_params`
  (an exact in-place edit of the defaults, or of a variant's overrides, that keeps comments and
  formatting; refuses unknown fields, expression defaults and wrong types; rebuilds and reports
  size and volume before and after, with the call that undoes it). CLI: `b123d-print params`,
  `b123d-print set <part> FIELD=VALUE`.
- **Measure.** New tool `measure` (CLI `b123d-print measure`): the gap between two pieces or
  assembly labels (stand-ins included) or their interference volume, a wall's thickness at a
  point, the distance or angle between two flat faces from `list_faces`, and a hole's diameter,
  printed size after `hole_comp` and depth; in mm with the points, and an optional highlight
  picture.

**Fit between pieces** ([docs](https://kd5ryn.github.io/b123d-print/using/fit/)): `check_fit`
(MCP), `b123d-print fit` (CLI) and the `Mates` check for `checks(d)`, on the pieces of
`assembly(d)` as placed, stand-ins included.
- **Interference:** pairs that overlap (FAIL, with the volume, center and extent of the overlap)
  and pairs closer than the clearance without touching (WARN, with the gap and where); faces
  resting on each other are contact. Male/female joint pairs (a script's `joints(d)`, or
  `Mates(joints=...)`) are measured against their own clearance.
- **Hole alignment:** round holes of two pieces on one axis are partners (a counterbore and its
  clearance hole count as one hole); partners further than `hole_tol` (0.2 mm) apart fail, and
  their diameters are read as M2-M6 screw holes (ISO 273 clearance, pilot, CNC Kitchen insert):
  a pair no single screw explains warns, as does a hole whose axis runs into solid material of
  the next printed piece. Bounding-box pre-filter and a pair cap keep it fast.

**Outline tracing** ([docs](https://kd5ryn.github.io/b123d-print/using/tracing/)): `trace_outline`
(MCP) and `b123d-print trace` turn a flatbed scan or a photo on a grid into a 2D outline in mm,
with its holes. Scale from the scan's DPI (read from the file), a grid's cell size, a credit card
or other rectangle of known size, or two points a known distance apart. Otsu threshold, grid
lines cleaned away, sub-pixel contour, simplified to a tolerance in mm (or spline through-points);
writes the points (JSON), a snippet for the part script and an overlay PNG to confirm. Uses only
what was already installed (numpy, scipy, Pillow and contourpy via matplotlib) and runs in the
sandbox. `upload_reference` and `b123d-print push` now also take PNG, JPEG, TIFF and BMP images.

**Recipe library** ([docs](https://kd5ryn.github.io/b123d-print/using/recipes/)): twelve tested
build123d recipes in `b123d_print.recipes`, served by the `recipe` tool, the
`b123d-print://recipes` resources and `b123d-print recipes`: teardrop / flat-roof holes,
counterbores and countersinks (sized from bd_warehouse's fastener tables), hex nut traps, magnet pockets, snap arms with strain sizing,
living hinges, print-in-place hinges, lids with a lip, embossed and debossed text, a fillet-safe
bed chamfer, zip-tie and cable slots, ribs and gussets. Each has printing notes and sources, and
its demo part is built and passes `check` in the tests.
- `AGENTS.md`: trace a scan instead of measuring an outline point by point, use a recipe before
  improvising a feature, run the fit check on assemblies.

**Measuring for the AI**, a new guide ([docs](https://kd5ryn.github.io/b123d-print/using/measuring/)):
how to measure a real object and hand the numbers over, especially large, complex or curved
parts. Which method for which part (calipers, a flatbed scan or a photo on a grid, profile
gauges and bent wire for curves, a **table of offsets** at fixed stations along a datum for large
parts), the common errors (Abbe error, the tape's hook, level vs along the surface, parallax and
lens distortion), how to photograph with a scale reference, a copy-paste measurement sheet and
offsets table (units, datum, accuracy, CONFIRMED or estimated, a `MEASURE.md` as the source of
truth), checking with a fit-test template, a 1:1 print-out or a test section, and worked
examples including a 1.5 m curved trim. Sourced.
- The workflow rules (`AGENTS.md`) and the `design_part_from_photos` prompt: ask for
  units, a datum, the critical dimensions and their accuracy; suggest the method for the part's
  size and shape and an offsets table for large or curved ones; ask for a scale in photos;
  record confirmed values in `Dims` with their source and accuracy.

**Big and multi-piece projects** without rebuilding everything for every step
([docs](https://kd5ryn.github.io/b123d-print/scripts/convention/#big-and-multi-piece-projects)):
- **Build cache.** The MCP server's sandboxed worker saves each piece it builds (and the
  assembly) as BREP in the part's `out/.cache/`; `build_part`, `render_preview`, `section`,
  `check`, `export` and the other tools read it back instead of building again. Keyed by every
  `.py` file in the part's folder, the variant and its Dims, the settings a build can read, the
  versions of b123d-print, build123d and OCP, and the hash of every other file the build read in
  the part's folder. A miss or a broken entry rebuilds. Not cached: builds that read a file
  elsewhere in the workspace, remixes that load a model (`import_model` has its own cache), and
  `original(d)`. `fresh=true` on those tools rebuilds; `B123D_PRINT_NO_CACHE=1` turns it off.
  The cache stays inside the part's `out/` folder and never widens what a script can read or
  write.
- **One piece at a time.** `build(d)` may return a dict of zero-argument functions (lazy
  pieces), each built only when needed. `build_part` gained `parts=`; `parts=` on
  `render_preview`, `section` and `export` now builds only those pieces. CLI: `b123d-print build
  --only a,b` and `uv run parts/x/x.py --only a,b`. Plain shapes work as before.
- **Where the time goes.** `build_part` and `b123d-print build` report each piece's face count
  and build time (and whether it was cached), with a hint for a piece over ~1,500 faces or
  ~10 s: dense polyline or many stacked offsets: fewer curve points, a spline, or build once and
  mirror/copy the result.
- **The build time limit is now 240 s** (was 120): `--timeout`, `B123D_PRINT_TIMEOUT` and the
  compose/`.env` examples. That stays under the 300 s an MCP client waits for a result; checks
  keep their own 300 s limit.
- The workflow rules (`AGENTS.md`) have a "Big and multi-piece projects" section: build each
  distinct piece once and mirror it, keep curves to the points they need, use `parts=` instead
  of inventing variants, read the timing report, consider a script per piece.
- `tools/bench_multi_piece.py` times build + render + export of a six-piece part with and
  without the cache.

**Threads, fasteners and gears.** Part scripts can now import two build123d part libraries
([docs](https://kd5ryn.github.io/b123d-print/using/threads-fasteners-gears/)):
[bd_warehouse](https://github.com/gumyr/bd_warehouse) 0.4.0 (Apache-2.0: threads including
bottle threads, screws, nuts, heat-set inserts and their hole sizes, gears and worms, OpenBuilds
V-slot parts) and [py_gearworks](https://github.com/GarryBGoode/py_gearworks) 0.0.24 (Apache-2.0:
spur, helical, herringbone and bevel gears, racks). Both build inside the sandbox unchanged.
- A sourced guide: when to model a thread (M6 and up, coarse, upright, the user's clearance,
  faded ends) and when to use inserts, nuts or pilot holes instead; how bd_warehouse's holes
  meet `HOLE_COMP`, so a hole is compensated once (`InsertHole` cuts its table's drill size,
  0.19 mm over CNC Kitchen's 5.6 mm M4 hole); gears (module, backlash, profile shift, helical
  and herringbone, orientation, materials); mounting to 2020 V-slot.
- New examples: `jar_lid` (a 38-400 bottle thread), `insert_bracket` (M4 heat-set inserts and
  counterbored screw holes from bd_warehouse's tables), `gear_pair` (a meshed py_gearworks pair
  with profile shift and a backlash `Gap` check) and `vslot_mount` (a plate keyed into 2020
  V-slot, with the rail and T-nuts as stand-ins).
- The workflow rules (`AGENTS.md`) and the `design_part_from_photos` prompt say which library to
  use for what, and to keep modeled threads to sizes that print.
- bd_vslot is not included: its rails fail to build with build123d 0.13.

**View in 3D**: turn a part around in the browser before printing, without a slicer
([docs](https://kd5ryn.github.io/b123d-print/using/formats/#3d-view-in-the-browser)).
- `export` makes a 3D view per variant (`view="print"`, the default: the printable parts on the
  bed; `"assembly"`: `assembly(d)` with its stand-ins; `"none"`). Over HTTP it returns a signed
  **view link** (`/view/...`: no token, bound to the workspace, expires with the download links),
  which `download_part` lists too; locally it writes a self-contained `out/<name>_view.html`
  (viewer and model inline: opens offline from `file://`). New CLI command `b123d-print view
  <part>` (`--assembly`, `--variant`, `--parts`, `--open`).
- The viewer: orbit, pan and zoom; the pieces listed with their sizes, each one to show or hide;
  the bed grid at Z = 0; the overall size and extent in mm and a bounding box; a section plane
  across X, Y or Z; iso, top, front and right views.
- Security: the view page is one static file with a strict Content-Security-Policy (scripts and
  styles from the server only, no inline script, `connect-src 'self'`, no framing),
  `nosniff`, `no-referrer`; the model is served as `model/gltf-binary`; piece names are shown as
  text; view signatures have their own purpose and never open other links (and the reverse).
  The offline HTML allows only its own inline scripts, by hash, and no network.
- New export format **`glb`** (binary glTF: one named, colored node per piece), for web and 3D
  apps; not in the default set (`all` now includes it).
- The viewer library, [three.js](https://threejs.org) r186 (MIT), is vendored in the package
  (640 KB, 160 KB gzipped): the server and the browser need no internet. Its license notice heads
  the bundle, ships as `three-LICENSE.txt` (listed in `license-files`) and travels inside every
  view HTML; `tools/vendor_viewer.py` rebuilds it from the npm tarball (integrity-checked) and
  records its provenance. `THIRD_PARTY.md` and the credits page list it.
- `AGENTS.md`: offer the 3D view after an export.
**Splitting parts**, a new guide ([docs](https://kd5ryn.github.io/b123d-print/using/splitting/))
and joint helpers for parts too big for the bed or better printed in pieces: when to split,
where to cut, a joint selection table, clearances per fit with the test-snippet habit (a
fit-test template of the joint), adhesives by gap, finishing seams, and worked examples (a long
trim split into keyed pieces). Sourced; new rules J6–J8 in BEST_PRACTICES, J2 and J3 updated.
- New module `b123d_print.joints`: `split(part, plane, joints, clearance)` cuts a part into two
  pieces with matching joint features. `Dowel` (round or square, loose or a plug), `Bowtie`
  (a butterfly key), `Dovetail`, `Lap` and `Insert` (the CNC Kitchen heat-set pocket, the
  screw's clearance hole and head access). The female is the male grown by the clearance on
  every side; loose keys and pins come back laid flat for printing, and placed for
  `assembly(d)`. Each joint's `pair(clearance)` gives the matching male and female on their own.
- New example `split_trim`: a 420 mm strip in two pieces with a bowtie key and square pins
  (variant `dovetail`), with `Gap` and `Wall` checks and fit-test templates of the joint.
- The workflow rules (`AGENTS.md`): a splitting step (propose cuts and a joint and wait, use the
  joints helpers, offer a fit test of the joint, add assembly notes).
- Corrections to commonly repeated advice: thin CA does not fill a 0.25–0.3 mm gap (epoxy or CA
  gel with activator does); "die swell" is real but the slicer's extrusion width absorbs it;
  elephant's foot, over-extrusion, corner bulge and faceted holes are what make fits tight.

**Print orientation**: a new MCP tool, `suggest_orientation(name, variant?, piece?, load?, image?)`,
and CLI command, `b123d-print orient`, rank the ways to put a part on the bed
([docs](https://kd5ryn.github.io/b123d-print/using/tools/#suggest_orientation)). The candidates
are the six axis-aligned orientations and every large flat face of the part's convex hull,
at most 12. Each is scored with the existing estimates: supports (bridges apart), print time,
bed contact, long bridges, tip-over and, with a `load` direction or the `structural` style,
how far the load points out of the layers (DS-T1). The result is a ranked table with the
`Rot(x, y, z)` to apply in `build(d)`, and says how (and what `UP` becomes). It never edits the
script.
- **tip-over**, a new automatic check (`TipOver`, warn only, rule B6): a part tall on a small
  first layer, which the nozzle can knock over. It measures with OrcaSlicer's Auto brim
  formula (height, and the footprint's width and second moment of area), plus a footprint
  that is a thin strip or a centre of mass outside it, and suggests a brim, mouse ears, laying
  the part down, or printing several together. The new `tip_speed` setting (200 mm/s) scales
  it; `0` turns it off.
- `design_metrics`' supports estimate is about 4 times faster on detailed parts, and lists the
  bridges it found.
- `AGENTS.md`: run `suggest_orientation` before exporting a part that isn't obviously
  flat-bottomed.

## 0.3.3 — 2026-10-19

**A `structural` design style** for parts that carry load: brackets, mounts, clamps, hooks,
hinges, gears, tool holders (also `strong`, `load_bearing`, `heavy_duty`). New sourced rules
DS-T1..T11 in the [design guide](https://kd5ryn.github.io/b123d-print/DESIGN_GUIDE/#34-structural-load-bearing)
(load along the layers, walls before infill, filleted inside corners, wall thickness, ribs,
bolted joints, hole edge distance, material and heat, annealing, snap fits, slicer settings).
- `design_metrics` measures four more things for every part: **inside corners** (sharp,
  filleted, chamfered shares, and the smallest fillet radius over the wall it joins), **hole
  edge distance** (screw holes, in diameters), **slenderness across the layers** (a long run
  standing on a small section) and, for a style that sets `min_wall_lines`, the **thinnest
  walls** in line widths.
- New style-file thresholds `max_sharp_inside_share`, `min_inside_radius_ratio`,
  `min_wall_lines` and `max_z_slenderness`; `structural` uses them (0.1, 0.5, 3 lines, 5.6).
- New example `shelf_bracket`: an L with a brace, lying on its side, filleted and clean under
  the new style.
- The structural sources first read only as search text were fetched and checked: PETG's HDT
  is 72–76 °C (not 78), Prusa does not single out cubic infill, a washer gives bearing area (a
  compression limiter is what fights creep), and "less part cooling" was dropped (CNC Kitchen:
  PLA wants part cooling; too hot a nozzle hurts as much as too cold). MDPI, Xometry, Stratasys
  and Bambu Lab pages block automated access and stay marked *search, not fetched*.
- **Fixed:** the edge metric (M7) counted inside (concave) edges as sharp outside edges, so
  `max_sharp_edge_share` and `min_treated_edge_share` (rugged, soft, modern) over-reported parts
  with inside corners.
- The MCP `initialize` response names the server's version (`serverInfo.version` was empty).
- Releases publish the MCP Registry entry and open the plugin's pin bump on their own.
- The Claude plugin's version is now the server version it runs: a release leaves `plugin/` alone,
  and the plugin moves (version, pin and lock) when the release's plugin-pin pull request is merged.

## 0.3.2 — 2026-10-19

**Fit-test templates.** A quick thin print cut from the real part, to check its size, hole
pattern and mating fits before printing the whole part ([docs](https://kd5ryn.github.io/b123d-print/using/templates/)):
- Three kinds: **slice** (the part between two planes, `XY`/`XZ`/`YZ`), **face** (one flat face
  with its holes as a plate) and **crop** (the part inside a box). 1.2 mm thick by default; cut
  from the part as built, so hole compensation and clearances are the part's.
- Each is laid flat (template face down, centered), joined by a 1 mm base plate when it falls
  apart into pieces (or a crop has little to stand on), labeled `<part> <id>` where there is room
  (never through a feature; `label=False` for none), and checked like a part. A plane or box that
  misses the part is a clear error.
- MCP tools `list_faces` (flat faces with stable ids, normals, areas, round holes; `highlight`
  draws one in red to confirm it with the user) and `make_template` (writes
  `<name>_template_<id>.*`, a picture of where it comes from, the findings, download links over
  HTTP); prompt `fit_test`. CLI: `b123d-print faces` and `b123d-print template --slice | --face |
  --crop`.
- Part scripts may define `templates(d)` (`Template.slice`, `Template.face_of`, `Template.crop`):
  export writes them with every variant. The `esp_ir_blaster` example has two; the part template
  has a commented one.
- Python: `slice_template`, `face_template`, `crop_template`, `list_faces`.
- The workflow rules (`AGENTS.md`), prompts and skill: offer a fit-test template before the full
  print when a part mates with something or has a hole pattern, and confirm the face or region
  with the user first.
- `render` draws colors with alpha see-through (the highlight pictures).

**Fixed:** a server shutdown that arrived just after a build was claimed but before its process
started no longer lets that build run on until its timeout (also fixes a flaky CI test).

**Sharing:** `b123d-print mcp …` starts the MCP server (the same as `b123d-print-mcp`), so
`uvx b123d-print mcp` works; `server.json` describes the server for the MCP Registry
(`io.github.KD5RYN/b123d-print`); the docs show the one-command plugin install.

## 0.3.1 — 2026-10-18

**Bringing parts home from a remote server.** Over HTTP and SSH the server is a workbench, not
storage; clients now get the whole part back in one step, in the same layout a local install
writes into the project folder (`parts/<name>/<name>.py`, `out/`, `ref/`).
- `download_part(name, variant?, formats?, embed?)` (MCP tool): over HTTP one signed, expiring
  link (no token) to a zip of the whole part, `curl -fLo <name>.zip '<link>'` and unzip it in the
  project folder; also a `b123d-print://download/{workspace}/{part}` resource. Over SSH it gives
  the `b123d-print pull` command; locally it says the files are already there.
- `b123d-print pull` now copies the whole part (script, `out/`, `ref/`) into `parts/<part>/` of
  the project folder (`-o`, default the current folder) instead of only the `out/` files into
  `-o`; new `--variant`. Needs a 0.3.1 server (`ssh-serve` gains `pull --tree`); 0.3.0 clients
  still get what they got before.
- "MCP tools and links only, the server copy is temporary, never ssh/scp": in the descriptions of
  the tools that write files, in their results over HTTP and SSH (and in `check` once it passes),
  in the server's instructions, `AGENTS.md`, the Claude Code skill and the prompts, which end
  remote work with a required step: `download_part`, unzip, check the files are there, report.
- Over HTTP and SSH, results show workspace-relative paths only (also in error tracebacks and
  `list_parts`, which now names the workspace), never the server's own folders.

**Workspace retention (HTTP).** A named workspace nobody has used for 30 days is removed, checked
at startup and hourly and logged by name; never while a request or build for it is in flight.
`--retention-days` / `B123D_PRINT_RETENTION_DAYS` (`0` = never); in `deploy/compose.yaml` and the
new `deploy/.env.example`. The shared root workspace and SSH and local folders are never removed.

**Faster checks on remixes.** Checking a part made from a downloaded mesh (~10,000 triangles) is
several times faster:
- Section outlines no longer use `Wire.order_edges` and `Edge.positions`, which took seconds per
  section on the thousand-edge outlines of mesh-derived solids. A `Wall` check on such a section:
  14 s → 1 s; it also cuts its section once instead of twice.
- `Wall` measurements cast their rays against only the nearby part of the outline first
  (same results; a test compares them with the full cast).
- `ThinFeature` cuts mesh-derived parts from their triangulation from 400 mostly flat faces up
  (was: over 1500 faces).
- The checks on a remix's original are cached in `out/.cache/` (keyed by its geometry, the
  check, the settings and the b123d-print version): after the first `check`, only the remix is
  checked.
- A remix's thin spot that matches none of the original's listed spots is checked against the
  original's geometry, so knife edges the original already had are labeled inherited every time
  (four identical clips tie, and which one a section reports was arbitrary).
- `tools/bench_mesh_checks.py` times `check` on a generated 10,000-triangle remix.

**Parallel checks.** Over MCP (stdio, HTTP incl. the separate worker container, SSH; Windows
too) one `check` runs in up to `--max-builds` sandboxed workers at once, each with its share of
the checks (the original's included), balanced by an estimate of each check's cost; the server
merges the findings back in order. Workers still cannot start processes: the server starts
them, and each takes a build slot. Each worker builds the part from the cached conversion; the
first to need a mesh converted converts it while the others wait for it. One build slot, or a
small part, is one worker, as before. On the generated 41,000-triangle remix (Apple M4,
`tools/bench_mesh_checks.py --workers N`): 45 s → 30 s (3 workers) / 27 s (4) for the first
check, 26 s → 19 s / 16 s after. A worker takes ~3 s to start, so the 10,000-triangle remix
gains less: 10.8 s → 8.3 s first, 7.7 s → 6.5 s after (3 workers).

**Partial results at the time limit.** A `check` that runs out of time returns every finding it
finished, plus a `timeout` FAIL naming the check that was running and the ones not run, instead
of the worker being killed with nothing.

**A separate time limit for `check`:** `--check-timeout` / `B123D_PRINT_CHECK_TIMEOUT`, default
300 s (or `--timeout` if longer); builds, renders and exports keep `--timeout` (120 s).
`deploy/compose.yaml` reads both from `.env` (`B123D_PRINT_TIMEOUT`, `B123D_PRINT_CHECK_TIMEOUT`),
so a host can change them without editing the file.

## 0.3.0 — 2026-10-18

**Design review.** After the print checks pass, the assistant can review a part for its purpose
and a design style, and suggest changes; it never changes the part without your OK.
- Five styles: `functional` (default), `modern`, `least_cost`, `rugged`, `soft`. Set `STYLE` in
  `Dims` (variants can override it) or `style` in the workspace config. The industrial look is
  functional with `EDGES = "chamfer"`.
- `design_metrics` (MCP tool) and `b123d-print metrics` (CLI): size, filament (a simple estimate,
  roughly ±20 %) and cost, print time (one rule, a rough estimate), supports, shallow slopes that
  show layer steps, edge treatment (sharp / filleted / chamfered, distinct radii), mirror
  symmetry, likely screw sizes, seam corners and water traps; then the findings the style's
  thresholds trigger, each citing a `DS-*` rule.
- `design_review` prompt; a "Design review" step in `AGENTS.md`; `design_part_from_photos` asks
  for a style.
- Optional script fields `SHOW` (sides seen in use), `UP` (side up in use) and `EDGES`.
- Styles are TOML files: write your own in `~/.config/b123d-print/styles/` or the workspace's
  `styles/` folder, start from another with `based_on`, or replace a built-in by its name;
  `b123d-print styles` lists them.
- New settings `style`, `filament_price`, `print_flow`; material profiles gain `density`.
- [Design styles and review](https://kd5ryn.github.io/b123d-print/DESIGN_GUIDE/): the rules
  (`DS-*`), sourced like the FDM design rules.

**Releases:** each version now gets a GitHub Release page made from its CHANGELOG section
(older versions are filled in too), and PyPI links to the changelog and releases.

## 0.2.1 — 2026-10-18

**Native Windows support for local use.** The MCP server and the CLI run on Windows 10/11 with
`uvx`, like on macOS and Linux; CI now tests Windows too (unit tests, MCP end to end over stdio
and HTTP).
- Part scripts run in a separate process inside a Job Object: a CPU-time limit, and on a timeout
  (or when the server stops) the worker and anything it started are killed together. There is
  **no OS sandbox** on Windows: process isolation and the audit hook only. Use WSL2 (with
  bubblewrap) or Docker when you need isolation; `list_parts` says which you have.
- The build limit shared by all server processes works on Windows too (`msvcrt` file locks).
- The audit hook also blocks `_winapi.CreateProcess` and registry writes, and compares paths
  case-insensitively on Windows.
- HTTP mode stops gracefully on Ctrl-Break (Windows has no SIGTERM); SIGHUP reload is POSIX only.
- Windows as an SSH client: `--ssh` keeps backslashes in paths (`ssh -i C:\Users\...`), and
  `pull`/`push` work with the built-in `ssh.exe`. SSH mode's server side stays macOS/Linux.
- CLI output no longer fails on a console that is not UTF-8 (characters it cannot show become `?`).

**Fixed:** HTTP mode behind a reverse proxy (Caddy) sometimes cut a reply off ("peer closed
connection without sending complete message body"): replies sent without reading the request body
(a 401/403, a refused upload link) now first read and discard it, up to 8 MiB; beyond that the reply
closes the connection.

## 0.2.0 — 2026-10-17

The part-script convention is unchanged from 0.1.0; existing scripts keep working.

**Remixing an existing model**
- `import_model("ref/bracket.stl")` loads an STL, 3MF or STEP as a solid to change. Meshes are
  welded, small gaps closed, triangles oriented, and coplanar triangles merged into planar
  faces (curves stay faceted); units are checked (`scale="inch"`), meshes over `max_triangles`
  (new setting, default 50,000) are refused with advice to simplify, the conversion is cached.
- Reference files go to `parts/<part>/ref/`: `b123d-print push` over SSH, the `upload_reference`
  tool (base64, or a signed upload link for `curl -fT`) over HTTP.
- New tools `describe_model` and `before_after`, prompt `remix_part`, command `b123d-print to-step`.
- The checks also run on the original: findings it already had are labeled *inherited from the
  original* and never fail the check. Exports of a remix add before/after and deviation images.
- New example `remix_bracket`.

**Faster**
- Tessellation reads triangles by index (rendering and the overhang check on a 9k-face solid:
  20 s -> 1 s each); the thin check slices the triangle mesh on solids with many faces.

**Remote use**
- **SSH mode (recommended for a home server):** MCP over `ssh`, one `authorized_keys` line per
  machine pins the key to the MCP server and its own workspace (`restrict`, forced command).
  `b123d-print setup-ssh` writes the line and the client config; `b123d-print pull` fetches
  exported files; a build limit shared by all sessions.
- **HTTP mode (many agents, evals):** Streamable HTTP with **named tokens** (`b123d-print-mcp token
  add|list|revoke`, each limited to its workspaces, logged by name), per-client workspaces, a
  server-wide build limit, health check, graceful shutdown.
- **Exported files over HTTP** come back as signed, expiring download links (no token, no SSH)
  and as `b123d-print://files/` resources.
- **Docker:** a two-container setup for HTTP — the worker that runs part scripts has no network
  at all; `deploy/compose.yaml` example.

**Checks and design rules**
- Sourced FDM best practices (`docs/BEST_PRACTICES.md`, rule IDs cited by checks and AGENTS.md).
- New checks: thin features (fail below one line width), horizontal holes (teardrop), bridge span
  and one-wall ceilings (`max_bridge`), fillets on bed edges, print-in-place gaps.
- Checks report what they measured; `Wall`/`Probe` can be declared in the assembly frame, so
  flipping a part for printing cannot silently redirect them; a reminder when holes are cut
  with no hole compensation set.
- New calibration prints: `fit_coupon`, `overhang_bridge_coupon`, `hole_coupon` with horizontal
  holes; `b123d-print printer calibrate` stores the results per printer + material.

**Tools**
- `compare`: a part against a reference STL/3MF/STEP (aligned distances, score, deviation view);
  CLI and MCP tool. A repo-only eval harness scores agents against reference parts.
- `export`: `parts=` filter, file count and size, a note when the default formats are used.
- `render_preview`: multi-part builds use `assembly()` or lay parts side by side; image `size=`.
- Optional printer/material profiles (405 printers from OrcaSlicer's library) with a fit check.

**Project**
- Docs site: https://kd5ryn.github.io/b123d-print/ (with drift tests against the code).
- Dependabot and a monthly OrcaSlicer printer-table sync.

## 0.1.0 — 2026-10-17

First release: package + CLI, MCP server (stdio, sandboxed part scripts), print checks (overlap,
overhang, wall, probe), STEP/STL/3MF/PNG export, examples, Docker image, Claude Code plugin.
