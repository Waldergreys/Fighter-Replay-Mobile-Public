# Installation, updates, and migration

[Português](instalacao.md)

## Install

1. From [Releases](https://github.com/Waldergreys/Fighter-Replay-Mobile-Public/releases), choose a stable version and download `fighter-replay-community.apk`. If there is no stable release yet, no official APK is available. Avoid APK mirrors.
2. To verify the download, compare its SHA-256 with the release. On Windows: `Get-FileHash .\fighter-replay-community.apk -Algorithm SHA256`.
3. Open the APK. If Android asks, allow installation from the app you used to open the file. You can revoke that permission afterwards. Do not disable Play Protect.
4. Open Fighter Replay Mobile. Requires **Android 10 (API 29) or newer and ARM64**. Allow storage for imports and exported videos.

## Import ROM and BIOS files

In **ROMs e BIOS → Importar pasta de ZIPs** (Import ZIP folder), select the folder containing your compatible ZIP files. You can also import files individually under **Importar ROM** and **Importar BIOS**. Do not unzip them or rename an incompatible set. Standard KOF 2002 looks for `kof2002.zip` and `neogeo.zip`. Variants need the set that matches the replay. Games and BIOS files are not distributed with the APK.

Open a compatible public replay link to play it back. Open **Ao Vivo** (Live) to watch a public match in progress. The live list depends on FightSet and Fightcade.

## Update

Use **Configurações → Verificar atualizações** (Settings → Check for updates). The app checks the stable GitHub Release and validates the source, size, SHA-256, Android package, version, and signing certificate before offering Android's installer. An official update with the same package and certificate and a higher version code retains your data. Do not uninstall to update.

## Migrate from a personal or test edition

Personal/test and community editions may have different packages or certificates. Install the community edition separately and keep the old one until you confirm the migration.

1. In the old version, choose **Configurações → Exportar dados locais** (Export local data), if available. Save the JSON to a location you choose.
2. In the community edition, choose **Configurações → Importar dados locais** (Import local data) and select that JSON.
3. Check favorites, history, and preferences before removing the old edition. Supported data is merged; existing destination preferences take precedence.
4. Import your ROM and BIOS files again. Keep or transfer your exported MP4s separately. The JSON does not include ROMs, BIOS files, cache, credentials, or exported videos.

If the old edition has no export option, keep it installed. Migration first requires a compatible bridge update signed with the old certificate and using the old package.
