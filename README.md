**Teny malagasy** · [English](README-en.md)

Safidio ny **Malagasy** ao amin’ny menion’ny fitenin’ny seha-pampiasa. Dika andrana
ny fandikan-teny; izay mbola tsy voadika dia miseho amin’ny teny anglisy.

Raha manangona ity sampana ity, alao ao amin’ny [OpenMalagasy Craft i18n](https://github.com/openmalagasy/craft-i18n)
ilay commit voatondro ao amin’ny `craft-i18n.rev`, dia asio ny lalana feno mankany aminy
ao amin’ny `CRAFT_I18N_DIR`.

<p align="center">
  <a href="https://getartcraft.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/artcraft-logo-white.svg">
      <img alt="ArtCraft" src="docs/brand/artcraft-logo.svg" width="200">
    </picture>
  </a>
</p>

<p align="center">
  <img src="assets/app-icon/hicolor/256x256/apps/ai.storyteller.deckcraft.png" width="128" height="128" alt="DeckCraft kisary: efijery famelabelarana misy tabilao bara amin'ny taila voasary">
</p>

<h1 align="center">DeckCraft</h1>

<p align="center">
  <b>Famelabelarana sy takelaka fampisehoana: rindrankajy maoderina misokatra loharano, nosoratana manontolo tamin’ny Rust.</b>
</p>

<p align="center">
  Mamoròna famelabelarana misy lohahevitra, lamina, endrika, sary, tabilao, kisary, fifindrana ary sarimiaina.
  Sokafy sy tehirizo ny rakitra .pptx, ampidirina ny .ppt, .pot na .pps avy amin’ny PowerPoint 97–2003,
  ary asehoy amin’ny efijery feno. Mandeha amin’ny macOS, Windows, Linux, FreeBSD ary amin’ny
  mpitety tranonkala. Baiko azo alefa amin’ny CLI na amin’ny mpiasa IA amin’ny alalan’ny MCP ny bokotra tsirairay.
</p>

<p align="center">
  <img alt="Status: fampandrosoana aloha" src="https://img.shields.io/badge/status-early%20development-f26b1d?style=flat-square">
  <img alt="Fahazoan-dalana: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue?style=flat-square">
  <img alt="Voasoratra amin'ny Rust" src="https://img.shields.io/badge/written%20in-Rust-b7410e?style=flat-square">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20BSD%20%C2%B7%20Web-555?style=flat-square">
  <br>
  <a href="https://sonarcloud.io/project/overview?id=storytold_deckcraft"><img alt="Notarafina tamin'ny SonarCloud" src="https://img.shields.io/badge/Scanned_by-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white"></a>
  <a href="https://coderabbit.ai"><img alt="Nodinihin'ny CodeRabbit" src="https://img.shields.io/coderabbit/prs/github/storytold/deckcraft?style=flat-square&label=Reviewed%20by%20CodeRabbit&logo=coderabbit"></a>
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="https://getartcraft.com/apps/deckcraft"><b>DeckCraft amin'ny getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Ireo singa mifandraika amin'ny Crafting Apps</a>
</p>

> [!NOTE]
> **ArtCraft dia vondrom-piarahamonina mpanakanto avy amin'ny lafim-piainana rehetra.** Mpanao hosodoko, mpaka sary,
> mpanao sarimihetsika, mpanao sary, mpamorona, mpanao sary mihetsika, mpankafy fialamboly, ary olona naka pensilihazo
> tamin'ny herinandro lasa. Raha manao zavatra ianao dia iray aminay. **[Tongasoa eto amin'ny Discord](https://discord.gg/artcraft).**

<p align="center">
  <img alt="DeckCraft manova sary: ribbon, thumbnails misy fizarana, kisarisary eo amin'ny lamba, naoty ary bar sata" src="docs/images/editor.png" width="900">
</p>

<p align="center">
  <a href="#what-works-today">Inona no miasa</a> ·
  <a href="#getting-started">Manomboka</a> ·
  <a href="#agents-cli-and-mcp">Agent, CLI sy MCP</a> ·
  <a href="#roadmap">Drafitra fampandrosoana</a> ·
  <a href="#downloads">Fisintomana</a> ·
  <a href="#the-crafting-apps">Ny fianakaviana Crafting Apps</a> ·
  <a href="#license-and-credits">Fahazoan-dalana</a>
</p>

<a name="what-works-today"></a>

## Izay efa miasa

DeckCraft dia ao amin'ny alpha, mankany amin'ny beta (jereo ny [Drafitra fampandrosoana](ROADMAP.md)).
Androany dia afaka:

- **Manaova decks**: master slides sy lamina iraika ambin'ny folo miaraka amin'ny placeholder izay mandova toerana sy
  fandrafetana, lohahevitra valo tany am-boalohany misy loko sy endri-tsoratra, fizarana, naoty, fanehoan-kevitra,
  lohapejy sy tongo-tongony, haben'ny slide manokana.
- **Manaova sary**: 150+ endrika efa nomanina miaraka amin'ny tahony manitsy, mpampitohy izay mipetaka amin'ny endrika, endrika malalaka,
  fitaovana miolakolaka sy scribble, manambatra endrika (fikambanana, mitambatra, sombintsombiny, mifanelanelana, manala), gradient,
  famenoana sary sy lamina, tsipika misy tsipika sy zana-tsipìka, aloka, hazavana, sisiny malefaka ary
  fisaintsainana.
- **Manorata**: fanovana lahatsoratra amin'ny toerana misy endritsoratra feno sy fandrafetana fehintsoratra, bala ary fanisana,
  tsanganana, autofit, lahatsoratra mitsangana, saha ary rohibe.
- **Ampio votoaty**: sary misy vokatra sy fanitsiana, tabilao misy fomba, tabilao, fototra SmartArt,
  feo sy horonan-tsary (MP3, AAC, FLAC, ALAC, Ogg, Opus, WAV, AIFF; H.264, HEVC, VP9, AV1).
- **Present**: fifindrana (anisan'izany ny Morph), sary mihetsika fidirana/fanamafisana/fivoahana ary lalana mihetsika,
  fananganana by-andininy, fampisehoana slide amin'ny efijery feno, fijery mpanolotra, penina, fotoana famerenana, famerenana amin'ny haino aman-jery.
- **Fanakalozana rakitra**: sokafy ary tehirizo ireo famelabelarana .pptx, sokafy ny PowerPoint 97–2003 .ppt/.pot/.pps rakitra (manafatra fotsiny: Save mangataka anarana vaovao), manondrana PDF (sary, pejy naoty, taratasy zaraina
  miaraka amin'ny lahatsoratra azo fidina), PNG/JPEG, GIF mihetsika ho an’ny famelabelarana sy drafitra. Tazonin’ny AutoRecover ny asa tsy voatahiry.
- **Fampandehanana ho azy**: baiko 200+ miaraka amin'ny fanafoanana, azo soratana avokoa avy amin'ny CLI, fantsona fanaraha-maso JSON ary
  MCP mpizara ho an'ny mpiasa AI.

<table>
  <tr>
    <td width="50%"><img alt="Endrika voafantina miaraka amin'ny kiheba Shape Format" src="docs/images/shape-format.png"><br><sub>Shape Format kiheba contextual sy fitantanam-pifantenana</sub></td>
    <td width="50%"><img alt="Ny tontonana Format Shape manova ny famenoana gradient" src="docs/images/format-pane.png"><br><sub>Fomba endrika endrika: karazana gradient, lalana ary fiatoana</sub></td>
  </tr>
  <tr>
    <td width="50%"><img alt="Fijerena Slide Sorter miaraka amin'ny fifindrana eo ambanin'ny sary tsirairay" src="docs/images/slide-sorter.png"><br><sub>Slide Sorter miaraka amin'ny fiovan'ny slide tsirairay</sub></td>
    <td width="50%"><img alt="DeckCraft amin'ny maody maizina mampiseho ny diarin'ny tabilao" src="docs/images/dark-mode.png"><br><sub>Fomba maizina, misy tabilao teratany</sub></td>
  </tr>
</table>

<p align="center">
  <img alt="Ireo horonan-tsary valo amin'ny santionan'ny Northern Lights" src="docs/images/sample-deck.png" width="900"><br>
  <sub>Ny tokotanin'ny santionany ao anatiny, navoakan'ny <code>deckcraft-cli render --sample --all</code></sub>
</p>

<a name="getting-started"></a>

## Manomboka

PDF fanondranana mampiasa ny zaraina `craft-pdf` mpanoratra manana endri-javatra fanafarana kilemaina. Jereo
[`crates/pdf/README.md`](crates/pdf/README.md) ho an'ny fiankinan-doha sy ny fitakiana fanamarinana.

```sh
git clone https://github.com/storytold/deckcraft
cd deckcraft
cargo run --release -p deckcraft-cli -- render --sample --all --scale 1 out/
```

Ao amin'ny Linux, mila ny lohatenin'ny ALSA ihany koa ny fananganana ho an'ny feon-tsary fampisehoana: `alsa-lib-devel` amin'ny Fedora,
`libasound2-dev` amin'ny Debian sy Ubuntu, `alsa-lib` amin'ny Arch. Raha tsy misy azy ireo dia mijanona amin'ny `alsa-sys`.

Avy amin'ny endritsoratra [craft-fonts](https://github.com/storytold/craft-fonts): Clone eo akaikin'ity repo ity
(`../craft-fonts`) ary ny fananganana eo an-toerana dia maka azy ho azy; raha tsy misy izany DeckCraft dia mampiasa ny rafitrao
endri-tsoratra.

tsirairay [Ampahany GitHub](https://github.com/storytold/deckcraft/releases) manana fananganana efa vonona, amin'ny Linux toy
ny AppImage, a `.deb`, ny `.rpm` ary tarball. Ao amin'ny Gentoo, ny vondrom-piarahamonina [::snakebyte
overlay](https://github.com/switch87/snakebyte-overlay) Ireo singa mifandraika amin'ny Linux
`app-office/deckcraft-bin` (tsy tazonin'ny ekipa DeckCraft):

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'app-office/deckcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/deckcraft
emerge --ask app-office/deckcraft-bin
```

<a name="logs"></a>

### Diarin’ny rindrankajy

Ny fampiharana desktop dia manoratra azy `log` firaketana amin'ny fahadisoana mahazatra sy ny `logs/deckcraft.log` ao amin'ny
Settings directory, eo anilany `ui.json` Ary `prefs.json` (Linux `~/.config/deckcraft/logs/`, na
`$XDG_CONFIG_HOME/deckcraft/logs/`; macOS `~/Library/Application Support/DeckCraft/logs/`; Windows
`%APPDATA%\DeckCraft\logs\`). Ny fanombohana avy amin'ny menio desktop na ny Dock dia tsy misy terminal, noho izany ity rakitra ity
dia inona no ampifandraisina amin'ny tatitry ny bibikely: ny tatitry ny mpiambina ny lozam-pifamoivoizana, ny fanavotana tsy nahomby,
Misy ampahany natsipin'ny olana amin'ny fanafarana sy ny famoahana feo. Ny fandefasana tsirairay dia manetsika ny
teo aloha log to `deckcraft.1.log` (ary ny iray ho `deckcraft.2.log`), noho izany ny log of a run izay
nianjera dia tafavoaka velona amin'ny fanombohana manaraka. Ny rakitra dia mijanona amin'ny 16 MiB. `--version` tsy manoratra rakitra.

| Variable | Effect |
|---|---|
| `RUST_LOG` | Ny haavon'ny log ho an'ny fahadisoana mahazatra sy ny rakitra log. Default: `info` ho an'ny vata DeckCraft manokana, `warn` ho an'ny zavatra hafa rehetra. env_logger-style directives manolo izany, oh. `RUST_LOG=debug`, `RUST_LOG=warn,deckcraft_pptx=trace` Na `RUST_LOG=info,wgpu_core=warn`; toromarika mifarana amin'ny `*` mandrakotra ny tanjona rehetra manomboka amin'izany (`deckcraft*=debug`). |

Ny logger dia `apps/deckcraft/src/logging.rs`; tsy miditra ny antso an-telefaona amin'ny fotoana tena izy. Ny tranonkala
Ny app dia miditra ao amin'ny console browser.

<a name="agents-cli-and-mcp"></a>

## Mpiasa IA, CLI ary MCP

Ny hetsika rehetra ao amin'ny DeckCraft dia baiko misy id stable, ka ny olona, ny script ary ny mpiasan'ny AI dia mampiasa ny
matoanteny mitovy:

```sh
deckcraft-cli commands format.          # list commands
deckcraft-cli run --sample --cmd 'slide.new={"layout":"titleOnly","title":"Hello"}' --save hello.deckcraft
deckcraft-cli mcp                       # MCP server over stdio (headless)
deckcraft-cli mcp --connect 7990 --control-token-file PATH   # drive the running app with its token file
deckcraft-cli mcp --automation-read-root DIR --automation-write-root DIR   # confine the headless agent to folders
```

<a name="roadmap"></a>

## Drafitra fampandrosoana

Ny DeckCraft dia ao amin'ny **alfa**. Manarona izany **84% amin'ny endri-javatra narahina [`docs/target-app-parity.md`](docs/target-app-parity.md) amin'ny sakany** (92% ny core
iray, refesina) ary manodidina **55% vonona amin'ny asa tena izy amin'ny alàlan'ny fahaiza-manaraka rehetra** (tombanana).
Jereo [ROADMAP.md](ROADMAP.md) ho an'ny sehatra, isa amin'ny refy ary izay manaraka,
[docs/target-app-parity.md](docs/target-app-parity.md) ho an'ny fanombanana feno,
[docs/gaps.md](docs/gaps.md) ho an'ny tsy fahampiana rehetra fantatra sy
[docs/parity-checklist.md](docs/parity-checklist.md) ho an'ny lisitry ny fanamarinana isan-karazany.

<a name="nightly-builds-not-released-yet"></a>

## Kinova amboarina isan’alina (mbola tsy mivoaka)

DeckCraft dia manana misaraka **DeckCraft isan'alina** fantsona ho an'ny fananganana isan'alina tantanin'ny Launcher eo anilany
ny app stable: ny ID fampiharana azy manokana, ny mombamomba ny fonosana, ny lahatahiry data, ny fidirana sy ny varavarankely
kilasy, noho izany dia tsy mamaky na manoratra na oviana na oviana ny firafitry ny DeckCraft, ny autosaves, ny logs, ny mpampiasa
rakibolana na fanjakana tokana varavarankely. Ny fampiharana Nightly dia manomboka amin'ny ArtCraft Launcher ihany
(`--launch-profile nightly-v1 --profile-root <dir> -- <files>`); ny fototry ny mombamomba dia voamarina ary
voafefy amin'ny angon-drakitra stable rehetra ary mametraka lahatahiry, ka tsy afaka miverina amin'ny varavarankely Nightly
fanjakana stable. Ny Nightly dia tantanin'ny Launcher ary tsy manavao tena.

Ny vidiny sy ny fotoana nitarika ny Linux `.tar.gz` manomboka amin'ny alàlan'ny môdely mpandefa ifampizarana kanonika
(`packaging/linux/nightly-launch.sh`, nadika avy amin'ny `craft-common-actions`'s
`scripts/nightly-launcher.sh.in`): `deckcraft` manomboka `deckcraft-bin` eo anilany amin'ny alina-v1
mombamomba eo ambanin'ny mombamomba ny fonosana Nightly. Ny endrika distro dia mitazona ny fandefasana azy manokana
(`packaging/linux/nightly-package-launch.sh`) sy ny lahatahiry mombamomba azy manokana; ny AppImage, ny deb/rpm
fonosana, ny Flatpak sy ny Arch handoff dia mandalo `--famoahana-profile isan'alina-v1 --profile-root <dir>
-- <files>` ho an'ny GUI, noho izany dia atokana ny kopia tsy misy fonosana na distro-install raha tsy misy ny Launcher.

Mipetraka ao ny fonosan'ilay fantsona `packaging/nightly-common.sh`, `packaging/{linux,macos,windows}/nightly*`
Ary `.github/workflows/nightly*.yml`. Ny rindranasa mpamokatra sy mpanao sonia dia voasoratra anarana ary mety ho
nalefan'ny mpitantana ny famoahana nodinihina ihany; mbola tsy misy fandaharam-potoana na fandefasana mandeha ho azy.
Vakio [`docs/nightly-release-preparation.md`](docs/nightly-release-preparation.md) alohan'ny voalohany
fanaraha-maso mihazakazaka. Ny fantsona dia natambatra amin'ny `DECKCRAFT_BUILD_CHANNEL=nightly-v1`, izay koa
mifidy ireo kisary misy lafika lalina kokoa voarakitra ao
[`assets/app-icon/nightly-provenance.json`](assets/app-icon/nightly-provenance.json).

<a name="downloads"></a>

## Fisintomana

**Ampidino ny DeckCraft** avy amin'ny GitHub: ny [Kinova farany](https://github.com/storytold/deckcraft/releases/latest) manana ny fananganana rehetra voatanisa etsy ambany, ary [Kinova rehetra](https://github.com/storytold/deckcraft/releases) manana dikan-teny teo aloha sy ny fanamarihany. `<ver>` ao amin'ny anaran'ny rakitra no misy ny laharan'ny dikan-teny, ary `SHA256SUMS.txt` mitanisa checksum ho an'ny rakitra tsirairay.

### Windows

| Kinova | Fampidirana | Azo alefa tsy mila fampidirana |
|---|---|---|
| x64 (64-bit Intel/AMD) | `deckcraft-<ver>-windows-x64.msi` | `deckcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon sy PC ARM hafa) | `deckcraft-<ver>-windows-arm64.msi` | `deckcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32-bit) | `deckcraft-<ver>-windows-x86.msi` | `deckcraft-<ver>-windows-x86-portable.zip` |

Ny installers sy ny executables dia voasonia code.

**Raha tsy misokatra amin'ny Windows ny fampiharana:** DirectX 12 ihany no manomboka amin'ny alàlan'ny default ny app desktop.
Ny famelana ny wgpu hamorona ohatra OpenGL dia mety hianjera amin'ny mpamily grafika sasany (AMD's
`atio6axx.dll`) alohan'ny hisehoan'ny varavarankely, ka ny fampiharana dia hitsidihana ao amin'ny Task Manager ary hiala.
`WGPU_BACKEND` manafoana ny default ho an'ny famahana olana (ohatra `dx12` Na `vulkan`). In
PowerShell, avy amin'ny lahatahiry misy ny executable:

```powershell
$env:WGPU_BACKEND = "vulkan"
& .\deckcraft.exe
Remove-Item Env:WGPU_BACKEND                     # restore the default for later launches
```

Ny mazava `gl` Ny override dia mety hamerina ny fianjeran'ny mpamily amin'ny rafitra voakasika. Ampahany macOS, Linux
ary tsy miova ny default backend web.

DirectX 12 shaders dia natambatra miaraka amin'ny FXC, izay ampahany amin'ny Windows, ka tsy `dxcompiler.dll` Na
`dxil.dll` ilaina ("Very ny fitaovan'ny ray aman-dreny" eo am-piandohana, #153). `$env:WGPU_DX12_COMPILER = "dxc"`
(na `"auto"`) dia misafidy ny fitantanana DXC an'ny wgpu indray amin'ny famahana olana.

### macOS

Mifidiana `aarch64` ho an'ny Apple silicone na `x86_64` ho an'ny Intel na aiza na aiza ampiasain'ny anaran-drakitra `<arch>`. Ny `universal` Ny fampidinana dia mandeha amin'ny Mac.

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| App, Apple silicone na Intel | `deckcraft-<ver>-macos-<arch>.dmg` | Voasonia sy notary; `DeckCraft.app/Contents/MacOS/deckcraft-cli` dia ny fitaovana andalana baiko |
| Fitaovana baiko, Apple silicon na Intel | `deckcraft-cli-<ver>-macos-<arch>.zip` | Voasonia sy notary |

### Linux

| Endrika | x86_64 | aarch64 (ARM64) | Fanamarihana |
|---|---|---|---|
| AppImage | `deckcraft-<ver>-linux-x86_64.AppImage` | `deckcraft-<ver>-linux-aarch64.AppImage` | Mihazakazaka na aiza na aiza; fanavaozana ny tenany amin'ny [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (`.zsync` rakitra) |
| Flatpak | `deckcraft-<ver>-linux-x86_64.flatpak` | `deckcraft-<ver>-linux-aarch64.flatpak` | Sandboxed; `flatpak install --user <file>` |
| Debian/Ubuntu | `deckcraft-<ver>-linux-x86_64.deb` | `deckcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `deckcraft-<ver>-linux-x86_64.rpm` | `deckcraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `deckcraft-<ver>-linux-x86_64.tar.gz` | `deckcraft-<ver>-linux-aarch64.tar.gz` | Esory na aiza na aiza |

RISC-V 64 (riscv64): `deckcraft-<ver>-linux-riscv64.tar.gz`, tarball ihany (voatambatra; mila glibc 2.39+, oh. Ubuntu 24.04+).

**Tranomboky amin'ny fotoana maharitra.** Ny rafitra fikandrana, ny GPU ary ny famakiam-bokin'ny rakitra DeckCraft dia ilaina
rehefa manomboka ny fampiharana (`dlopen` amin'ny alalan'ny `x11-dl`, `xkbcommon-dl`, `ash`, `glutin` Ary `rfd`) kosa
ny mifandray amin'ny, noho izany `ldd` tsy mampiseho na iray aza amin'izy ireo: fametrahana izay mahafa-po ny fiankinan-doha mifandray
mbola mety tsy hahomby amin'ny fanombohana miaraka amin'ny hadisoana amin'ny loader ary tsy misy soso-kevitra amin'izay hapetraka. Ihany
`libasound.so.2` (feon'ny fampisehoana slide) dia fiankinan-doha mafy amin'ny fotoana mifandray, ary ny an'ny `deckcraft`
GUI - `deckcraft-cli` tsy mampiasa feo na fampisehoana. Ny `.deb` Ary `.rpm` manambara ny napetraka ao
`packaging/linux/nfpm.yaml`; Ny fametrahana tarball na rafitra musl dia tsy maintsy manome izany:

```sh
apk add libx11 libxcursor libxrandr libxi libxkbcommon xkeyboard-config \
        wayland-libs-client alsa-lib \
        vulkan-loader mesa-vulkan-swrast \
        mesa-gl mesa-egl mesa-dri-gallium \
        xdg-desktop-portal
```

Alpine Linux `v3.22` anarana etsy ambony; Ny variana musl an'i Void dia mampiasa mitovy `/lib/ld-musl-x86_64.so.1`
loader ary ireo tranomboky mitovy amin'ny `libX11 libXcursor libXrandr libXi libxkbcommon xkeyboard-config
wayland alsa-lib vulkan-loader mesa xdg-desktop-portal`. Tsy misy musl build eo amin'ny famoahana
mbola artifacts - izany no ilain'ny fananganana avy amin'ny loharano amin'ny fotoana fandehanana, ary inona ny musl ho avy
mila artifact (#954).

- `mesa-vulkan-swrast` dia ny rindrambaiko Vulkan mpamily: mandeha na aiza na aiza, VM sy container
  tafiditra ao. Amin'ny tena GPU dia apetraho ny mpamily ny mpivarotra anao (`mesa-vulkan-intel`,
  `mesa-vulkan-ati`, `mesa-vulkan-nouveau`, …).
- Raha tsy misy Vulkan dia miverina amin'ny famoahana CPU amin'ny alàlan'ny mpamily GL an'ny Mesa ny fampiharana. Mandeha izany, saingy
  miadana - fetran'ny mpamily, fa tsy bug DeckCraft.
- `xdg-desktop-portal` (miaraka amin'ny `xdg-desktop-portal-gtk` Na `-kde`; `-wlr` tsy manana mpifidy rakitra, noho izany
  amin'ny fametrahana wlroots compositors `zenity`) no resahin'ny fifanakalozan-kevitra Open sy Save; `xkeyboard-config` mitazona ny angona fitendry XKB `libxkbcommon` mamaky.
- fontconfig sy freetype dia tsy ilaina: DeckCraft mamaky `/usr/share/fonts` ny tenany ary mampiditra azy
  endri-tsoratra fanolorana.

Ilaina ihany koa ny fananganana avy amin'ny loharano amin'ny musl `build-base pkgconf alsa-lib-dev` (`alsa-lib-dev` dia ny
lohatenin'ny ALSA).

### FreeBSD

Mitaky FreeBSD 15.1 na aoriana ny arisiva FreeBSD voaorina mialoha. Izy ireo dia miorina manohitra
FreeBSD 15.1-MATY; Ny famoahana FreeBSD taloha dia tsy tohanan'ireo binary ireo.

| Kinova | Rakitra |
|---|---|
| x86_64 | `deckcraft-<ver>-freebsd-x86_64.tar.gz` |
| aarch64 (ARM64) | `deckcraft-<ver>-freebsd-aarch64.tar.gz` |

<a name="web-webassembly"></a>

### Tranonkala (WebAssembly)

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| Site static | `deckcraft-web-<ver>.zip` | Mihazakazaka amin'ny navigateur maoderina; mampiantrano azy amin'ny mpizara static rehetra |

<a name="the-crafting-apps"></a>

## Ny fianakaviana Crafting Apps

Ny DeckCraft dia iray amin'ireo **Crafting Apps**: fitaovana famoronana maimaimpoana maimaim-poana avy amin'ny
[ArtCraft](https://getartcraft.com/) ekipa, samy nosoratana avy amin'ny scratch amin'ny Rust ary samy afaka
mijoro ho azy.

| | App | Inona no anton'izany | Kaody | Fanazavana |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Fanovana sary: sosona, saron-tava, karazana ary rakitra PSD tena izy | [GitHub](https://github.com/storytold/photocraft) | [Tranonkala](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Vector fanoharana | [GitHub](https://github.com/storytold/vectorcraft) | [Tranonkala](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Fanovana horonan-tsary, loko ary feo | [GitHub](https://github.com/storytold/filmcraft) | [Tranonkala](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Tranomboky sary sy fampandrosoana manta | [GitHub](https://github.com/storytold/lightcraft) | [Tranonkala](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Mamaky, mandamina ary miaro ny PDF | [GitHub](https://github.com/storytold/pdfcraft) | [Tranonkala](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Sarimihetsika mihetsika sy vokatra hita maso | [GitHub](https://github.com/storytold/effectcraft) | [Tranonkala](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Fametrahana pejy sy famoahana | [GitHub](https://github.com/storytold/designcraft) | [Tranonkala](https://getartcraft.com/apps/designcraft) |
| <img src="https://raw.githubusercontent.com/storytold/figcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | Famolavolana interface tsara sy prototyping | [GitHub](https://github.com/storytold/figcraft) | [Tranonkala](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/wordcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png" alt="" width="32" height="32"> | **WordCraft** | Fanodinana teny sy antontan-taratasy | [GitHub](https://github.com/storytold/wordcraft) | [Tranonkala](https://getartcraft.com/apps/wordcraft) |
| <img src="https://raw.githubusercontent.com/storytold/soundcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.soundcraft.png" alt="" width="32" height="32"> | **SoundCraft** | Fandraketam-peo sy fanitsiana | [GitHub](https://github.com/storytold/soundcraft) | [Tranonkala](https://getartcraft.com/apps/soundcraft) |
| <img src="https://raw.githubusercontent.com/storytold/deckcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.deckcraft.png" alt="" width="32" height="32"> | **DeckCraft** | Famelabelaran-kevitra sy tora-pasika | [GitHub](https://github.com/storytold/deckcraft) | [Tranonkala](https://getartcraft.com/apps/deckcraft) |
| <img src="https://raw.githubusercontent.com/storytold/cadcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.cadcraft.png" alt="" width="32" height="32"> | **CADCraft** | Famolavolana informatika | [GitHub](https://github.com/storytold/cadcraft) | [Tranonkala](https://getartcraft.com/apps/cadcraft) |
| <img src="https://raw.githubusercontent.com/storytold/gridcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.gridcraft.png" alt="" width="32" height="32"> | **GridCraft** | Spreadsheets sy angona | [GitHub](https://github.com/storytold/gridcraft) | [Tranonkala](https://getartcraft.com/apps/gridcraft) |
| <img src="https://raw.githubusercontent.com/storytold/texturecraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.texturecraft.png" alt="" width="32" height="32"> | **TextureCraft** | Hosodoko 3D texture | [GitHub](https://github.com/storytold/texturecraft) | [Tranonkala](https://getartcraft.com/apps/texturecraft) |
| <img src="https://raw.githubusercontent.com/storytold/craft-anything/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.craft-anything.png" alt="" width="32" height="32"> | **Craft na inona na inona** | Jereo ny fiasan'ny logiciel rehetra, dia manaova ny anao manokana | [GitHub](https://github.com/storytold/craft-anything) | [Tranonkala](https://getartcraft.com/apps/craft-anything) |
| <img src="https://raw.githubusercontent.com/tangency-labs/solidcraft/main/assets/icons/app/linux/exports/hicolor/64x64/apps/io.tangencylabs.solidcraft.png" alt="" width="32" height="32"> | **SolidCraft** | Parametric 3D CAD avy amin'ny Tangency Labs (fampiharana iombonana) | [GitHub](https://github.com/tangency-labs/solidcraft) | |
| <img src="https://raw.githubusercontent.com/storytold/anicraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.anicraft.png" alt="" width="32" height="32"> | **AniCraft** | Animation vector 2D | [GitHub: AniCraft](https://github.com/storytold/anicraft) | [Tranonkala](https://getartcraft.com/apps/anicraft) |
|  | **ArtCraft** | Famoronana sary sy horonan-tsary miaraka amin'ny AI | [GitHub: ArtCraft](https://github.com/storytold/artcraft) | [Tranonkala](https://getartcraft.com/) |
| <img src="https://raw.githubusercontent.com/storytold/craft-launcher/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.artcraft-launcher.png" alt="" width="32" height="32"> | **ArtCraft launcher** | Fantaro ary apetraho ny fampiharana Craft | [GitHub: ArtCraft mpandefa](https://github.com/storytold/craft-launcher) | [Famoahana](https://github.com/storytold/craft-launcher/releases) |
| <img src="https://raw.githubusercontent.com/storytold/fontcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.fontcraft.png" alt="" width="32" height="32"> | **FontCraft** | Mikaroka, mampitaha ary mitantana endritsoratra | [GitHub: FontCraft](https://github.com/storytold/fontcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/loopcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.loopcraft.png" alt="" width="32" height="32"> | **LoopCraft** | Beats, lamina ary hira | [GitHub: LoopCraft](https://github.com/storytold/loopcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/materialcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.materialcraft.png" alt="" width="32" height="32"> | **MaterialCraft** | Fitaovana fomba fiasa | [GitHub: MaterialCraft](https://github.com/storytold/materialcraft) | [Tranonkala](https://getartcraft.com/apps/materialcraft) |
| <img src="https://raw.githubusercontent.com/storytold/stencilcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.stencilcraft.png" alt="" width="32" height="32"> | **StencilCraft** | Famolavolana stencil sy fanomanana fanapahana | [GitHub: StencilCraft](https://github.com/storytold/stencilcraft) |  |

Ary [**ArtCraft**](https://getartcraft.com/) ny tenany, ny sary AI sy ny horonan-tsary studio ho an'ny mpanakanto izay te-hifehy tena.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Avia hanao zavatra miaraka aminay</h3>

<p align="center">
  Ny Discord no toerana ivorian'ny mpanakanto isan-karazany: olona mandoko, mitifitra, manao sary, manapaka sarimihetsika,
  karazana karazana, ary mbola fantatry ny olona izay tiany hatao. Zarao izay asanao,
  mangataha fanampiana, lazao aminay izay simba, na lazao aminay izay tianao hataon'ireo fitaovana ireo.
  Na inona na inona fitaovana ampiasainao ary na firy taona ianao no nanao izany, dia tonga soa eto ianao.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Ny fianakaviana Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/deckcraft">DeckCraft</a>
</p>

<a name="license-and-credits"></a>

## Fahazoan-dalana sy fankasitrahana

DeckCraft dia manana lisansa roa [MIT](LICENSE-MIT) Na [Apache-2.0](LICENSE-APACHE), araka ny safidinao.
Copyright (c) 2026 ArtCraft Team and the DeckCraft contributors. Required notices are in [FANAMARIHANA](NOTICE).

Ny endritsoratra, kisary, sary ary fananana hafa mitambatra dia mitazona ny fahazoan-dàlana misokatra; voatanisa ny tsirairay
miaraka amin'ny mpanoratra, loharano ary fahazoan-dàlana ao [ATTRIBUTION.md](ATTRIBUTION.md).

Ny lohahevitry ny DeckCraft, ny lamina, ny geometrika bika, ny kisary ary ny santionany dia asa tany am-boalohany, natao sary na sary.
novokarina amin'ny kaody; tsy misy asakanto, endritsoratra, lohahevitra na modely ampiasaina.

Ny vidiny sy ny fotoana nitarika ny ArtCraft arakaraka ny habetsahany takiana, ny fahazoana sy ny toerana fivarotana [`docs/brand/`](docs/brand/) dia marika famantarana ny
Ekipa ArtCraft ary tsy voarakotry ity lisansa ity. Izy ireo dia azo ampiasaina afa-tsy tsy voaova, ary toy ny
Ampahany amin'ny tahiry DeckCraft, eo ambany [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Ny forks sy ny dikan-teny novaina dia tsy maintsy manala azy ireo.

<p align="center">
  <a href="https://getartcraft.com/"><img alt="ArtCraft" src="docs/brand/artcraft-mark.svg" width="28"></a><br>
  <sub>Nataon'ny <a href="https://getartcraft.com/">ArtCraft</a> ekipa sy fiaraha-monina.</sub>
</p>
