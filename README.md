### Quick Filters

Browse repositories by group:
- **[PS Vita Core Libraries (`vita-suite`)](https://github.com/search?q=user%3Ahypnomalice+topic%3Avita-suite&type=repositories)** — standalone C11 hardware libraries for VitaSDK
- **[PS Vita Ports (`vita-port`)](https://github.com/search?q=user%3Ahypnomalice+topic%3Avita-port&type=repositories)** — native console/PC ports & static recompilations
- **[All PS Vita Repos (`psvita`)](https://github.com/search?q=user%3Ahypnomalice+topic%3Apsvita&type=repositories)** — everything PlayStation Vita

---

### PS Vita Core Libraries

Clean-room MIT C11 hardware libraries built for real PlayStation Vita hardware (`VitaSDK`).

| Library | Release | Focus | Notes |
| --- | --- | --- | --- |
| **[VitaGXM](https://github.com/hypnomalice/VitaGXM)** | [`v1.5.1`](https://github.com/hypnomalice/VitaGXM/releases/tag/v1.5.1) | Native `SceGxm` 3D graphics | Available in [`vitasdk/packages`](https://github.com/vitasdk/packages) (`vdpm`) |
| **[VitaGCX](https://github.com/hypnomalice/VitaGCX)** | [`v1.1.0`](https://github.com/hypnomalice/VitaGCX/releases/tag/v1.1.0) | GameCube / Wii GX translation | Built on `VitaGXM`, specialized TEV shader banks |
| **[VitaGS](https://github.com/hypnomalice/VitaGS)** | [`v1.0.0`](https://github.com/hypnomalice/VitaGS/releases/tag/v1.0.0) | PS2 GS / GIF / VIF / VU1 translation | Built on `VitaGXM`, NEON CLUT & offscreen RTT |
| **[VitaGCM](https://github.com/hypnomalice/VitaGCM)** | [`v1.0.0`](https://github.com/hypnomalice/VitaGCM/releases/tag/v1.0.0) | GameCube OS / DVD / MEM1 / CARD HLE | `.iso`/`.gcm` FST + async DVD, 24 MiB MEM1 + 16 MiB ARAM, atomic `.gci` saves |
| **[VitaCRI](https://github.com/hypnomalice/VitaCRI)** | [`v1.0.0`](https://github.com/hypnomalice/VitaCRI/releases/tag/v1.0.0) | CRIWARE `.ADX` / `.AFS` / `.SFD` | ADX v3/v4 NEON decoder, AFS v1/v2 archives, Sofdec→MP4 resolver |
| **[VitaStream](https://github.com/hypnomalice/VitaStream)** | [`v1.0.0`](https://github.com/hypnomalice/VitaStream/releases/tag/v1.0.0) | Layered VFS, LZ4 & async LRU cache | Priority `.vpak` + mod overlays, background worker, pin-safe RAM cache |
| **[VitaInput](https://github.com/hypnomalice/VitaInput)** | [`v1.0.0`](https://github.com/hypnomalice/VitaInput/releases/tag/v1.0.0) | Controls, stick curves & gyro | `SceCtrl` `ANALOG_WIDE`, `SceMotion`, touch zones, INI profiles |
| **[VitaAudio](https://github.com/hypnomalice/VitaAudio)** | [`v1.0.0`](https://github.com/hypnomalice/VitaAudio/releases/tag/v1.0.0) | Low-latency ARM NEON mixer | Core-2 `SceAudioOut`, GC DSP-ADPCM, PS2 VAG |
| **[VitaMedia](https://github.com/hypnomalice/VitaMedia)** | [`v1.0.0`](https://github.com/hypnomalice/VitaMedia/releases/tag/v1.0.0) | Hardware video & image decode | `SceAvPlayer` H.264/MP4, `SceJpeg`, GC `.THP`, NEON `NV12`/`I420` |
| **[VitaNet](https://github.com/hypnomalice/VitaNet)** | [`v1.0.0`](https://github.com/hypnomalice/VitaNet/releases/tag/v1.0.0) | Networking & HTTP/TLS | `SceNet`/`SceHttp`/`SceSsl`, non-blocking UDP/TCP, CRC-32 framing, LAN beacons |

---

### PS Vita Ports & Homebrew

| Project | Target | Description |
| --- | --- | --- |
| **[Drakengard-VITA](https://github.com/hypnomalice/Drakengard-VITA)** | PS2 → PS Vita | WIP native static recompilation port of *Drakengard* (`SLUS-20732`) on `VitaGXM`/`VitaGS`/`VitaAudio`/`VitaInput`/`VitaMedia` (bring your own disc) |
| **[PS2Recomp-Vita](https://github.com/hypnomalice/PS2Recomp-Vita)** | PS2 → PS Vita | `PS2Recomp` runtime fork with native PS Vita backends (`VitaGXM`, `VitaGS`, `VitaAudio`, `VitaInput`, `VitaMedia`) |
| **[melee-vitagxm](https://github.com/hypnomalice/melee-vitagxm)** | GameCube → PS Vita | Fork of the Native port of *Super Smash Bros. Melee* (NTSC-U 1.02) on `VitaGXM` (bring your own disc) |
| **[Super-Vita-Ball-2](https://github.com/hypnomalice/Super-Vita-Ball-2)** | GameCube → PS Vita | Unofficial native port of *Super Monkey Ball 2* (requires legal disc dump) |
| **[Pokemon-Channel-Vita](https://github.com/hypnomalice/Pokemon-Channel-Vita)** | GameCube → PS Vita | Static recompilation port of *Pokémon Channel* (`GPAE01`) |
| **[Project-VITAnum](https://github.com/hypnomalice/Project-VITAnum)** | Nintendo DS → PS Vita | Native static decompilation of *Pokémon Platinum* with modernized controls |
| **[Vitlyss](https://github.com/hypnomalice/Vitlyss)** | PC (Unity) → PS Vita | Porting toolkit, Vita `CGPROGRAM` shaders, offline shims, and Unity 2018.2 pipeline for *ATLYSS* |

---

### Other Projects

| Project | Description |
| --- | --- |
| **[reskate-deck-tool](https://github.com/hypnomalice/reskate-deck-tool)** | Classic and 3D lenticular skateboard deck graphic tool for ReSkate |
| **[ReSkate-Super-Monkey-Ball-2](https://github.com/hypnomalice/ReSkate-Super-Monkey-Ball-2)** | *Super Monkey Ball 2* rolling game and spectator cabinet for ReSkate |
