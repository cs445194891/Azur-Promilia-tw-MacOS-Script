# macOS / PlayCover Resource Pack

English | [中文](README_CN.md)

<!-- PUBLIC-SCOPE:START -->
## Public compatibility scope

This block is mirrored to the public compatibility section. Keep it factual and free of implementation details.

- Official site: [NoFade](https://nocharacterfade.top/azur-promilia-character-fade-mac/) — full compatibility scope and the free fix are on the official site.

- Platform: macOS on Apple Silicon (M-series) Macs, running the iOS client through a compatibility layer such as PlayCover.
- Client: TW/HK iOS client version 1.0.0.22; app short version 1.0.0, build 24; runtime resource version 3384961.
- Current release: v1.0.0.22-3384961-r1-mac-playcover.
- Verified: the open world, the photo mode, and the home / dormitory scenes; reconfirmed after the resource version was updated to 3384961.
- Not verified or not covered: other scenes, other regions, other client versions or resource versions.
- Version dependency: the fix is tied to a specific client and resource version. Game updates, hotfixes or asset changes invalidate it and it must be rebuilt for the new version.
- Scope of change: local visual presentation only. No game files, no artwork, no cheats, no competitive advantage. Single-player use only, and only where permitted by the game's terms of service.
<!-- PUBLIC-SCOPE:END -->


![In-game preview](assets/preview.jpg)

This is a resource replacement pack for the iOS client running under PlayCover on macOS. It contains only same-named resource files with adjusted parameters. It includes no installers, restore scripts, configuration manifests, or any auto-executing program. Users must back up the original files themselves and replace them manually by following the relative paths below.

## Compatibility

| Item | Value |
| --- | --- |
| Environment | macOS + PlayCover |
| Client version | TW/HK iOS client `1.0.0.22` |
| App short version | `1.0.0` |
| App build | `24` |
| Runtime resource version | `3384961` |
| Current release | `v1.0.0.22-3384961-r1-mac-playcover` |

This pack is intended only for the version combination above. Do not mix it with a different client version, a different resource version, or a different directory layout.

## Package contents

The release asset is a single ZIP file:

```text
azur-deblur-resources-3384961-macos.zip
```

Directory layout after extraction:

```text
files/
  6frmlrjlbxj1gbyhxxjtiw.r
  hkw10izxq0yqwlqhdzw33a.r
  mcdq0wzgp9sh0twbc1xvng.r
  pyvozlswuotbdiwo9bfeq.r

files_app/
  3b6opoyvknko0lgjflltaq.r
```

| Directory | Files | Purpose |
| --- | ---: | --- |
| `files/` | 4 | Same-named files in the hot-update resource package |
| `files_app/` | 1 | Same-named file in the App built-in resource package |

This pack does not modify manifest files, add startup items, or contain any automatic install or restore logic.

## Verified scope

Scenes verified to work:

- Open world
- Photo mode
- Home / dormitory
- Reconfirmed still effective after the resource version was updated to `3384961`

If you only care about the scenes above, you can replace the files as described. For broader coverage, re-check file names and contents against the actual resource version.

## Path notes

`/Users/<Username>/` below means the home directory of the current macOS login user; `<Username>` is a placeholder and must be replaced with your own actual user name. No specific account name or machine name is recorded in this document.

The two target directories are:

```text
Hot-update resources: /Users/<Username>/Library/Containers/com.jimi.azurpromilia/Data/Documents/.res/default_package/BundleFiles/
App built-in resources: /Users/<Username>/Library/Containers/io.playcover.PlayCover/Applications/com.jimi.azurpromilia.app/Data/Raw/.res/default_package/
```

## Usage

1. Fully quit the client.
2. Download and extract the ZIP from the Release.
3. Back up the same-named files you are about to replace.
4. Copy the 4 files in `files/` to the "Hot-update resources" directory above, overwriting the same-named files.
5. Copy the 1 file in `files_app/` to the "App built-in resources" directory above, overwriting the same-named file.
6. Confirm that same-named files exist at the target locations, then start the client.

If a target directory does not contain a file with the exact same name, or the directory layout does not match the paths above, stop the operation.

## Restoring

Restore the backup you made in step 3 to its original path, overwriting the same-named file, then restart the client.

## Integrity check

SHA-256 of the current Release asset:

```text
90d1368ccff399d7597e9d85b84c7a91c93c177f6d6c8fb4d26a99cfa518f4d5
```

It is recommended to verify the ZIP integrity before backing up and replacing files.

## Notes

- Future resource updates may alter file names, hashes, or directory layout; this pack is not intended for newer resource versions.
- If the client re-downloads resources, the replaced files may be overwritten. In that case, restore your backup first, then re-check against the new version.
- The user directory in the paths above uses the `<Username>` placeholder; no specific account name or machine name is included, and no auto-executing script is provided.
- Users should verify file purposes, backup status, and operation results on their own.

## License

The original `LICENSE` file is retained in this repository. This page is a newly written usage document.
