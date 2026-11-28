# This fork

A personal build of [RAZDA4A XEN](https://github.com/crossducking/RAZDA4A-XEN) (`dev`, Wave 13, `f7e5948`),
itself derived from [VIctory](https://github.com/Marvisak/VIctory), tuned and tested on an
**AMD Radeon RX 9070 XT (RDNA 4)** with a Ryzen 7 9800X3D and 32 GB of RAM.
GPL-3.0-or-later, like everything it is built from.

## What it adds to RAZDA4A XEN `dev`

AMD stability:

- **RDNA 4 shader compiler crash** (`amdxc64.dll+0x861b9f`): a raw view's size is asked through a
  handle of its own (DTsordas' fix, cherry-picked).
- **Residency without `MakeResident`**: new memory is resident at creation and only its mapping is
  waited for. The `MakeResident` path was the prime suspect of a `0x50` bugcheck in `amdkmdag.sys`
  on this card. `VICTORY_WAIT_RESIDENT=1` restores it.
- `VICTORY_UPLOAD_POOL_MB`: the list upload pool's limit (64 MB on PCs with up to 32 GB of RAM).

Ported from [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) pull requests
(by hand: the trees have diverged):

- #991 (0xkn0wh3r3): upload and shared buffers cut from 64 MiB blocks instead of one allocation each
  (`VICTORY_BUFFER_POOL=0`: as before).
- #1197 (CristianCiubancan): mesh vertex blocks no longer cut off at a 4 MiB window's end (vehicle
  panels, paint, decals). `VICTORY_WINDOW_REACH_KB`, 2048.
- #1183 (seabed-dev): small unordered-access textures get their host copies with their views.
- #145 (lido772, the part not already here), #1259 (Damokles2).
- Opt-in only: #125 `VICTORY_WAIT_SPIN`, #126 `VICTORY_WIDE_CHUNK`, #1125 `VICTORY_PIPELINE_NOW_FIRST`,
  #1122 `VICTORY_AMBIENT_ASIDE`, #7 `VICTORY_TEXBACK_ASYNC`, and from #68 `VICTORY_OWN_UPSCALER`.
  In tests here `WAIT_SPIN` + `WIDE_CHUNK` + `TEXBACK_ASYNC` together gave texture glitches; they
  stay off.

From [VIctory-RDNA](https://github.com/XaviFortes/VIctory-RDNA) `4cc5b117` (XaviFortes): uploads
under 1 MiB stay off the copy queue (`VICTORY_UP_QUEUE_MIN_KIB`), and the refresh compare reuses
one vector per thread.

## Settings used here

The RAZDA4A XEN "balanced" settings with the `wave13_fps` profile, Series S, `VICTORY_FSR_PC=1`,
no frame generation (`VICTORY_FIDELITYFX_FRAMEGEN=0`), `VICTORY_THIN_THREADS=6`,
`VICTORY_SCRATCH_SPARE_MB=512`, `VICTORY_KEEP_FREED=1`, `VICTORY_UPLOAD_POOL_MB=512`, and the
profiler off. Warm the pipelines before playing (`victory warm`, all of them once: it also lists the
few that crash the driver's compiler, which the runtime then skips).

`AGENTS.md` and the README files are RAZDA4A XEN's own and describe that project.
