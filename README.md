# macOS / PlayCover 资源适配包

<!-- PUBLIC-SCOPE:START -->

- Official site: [NoFade](https://nocharacterfade.top/azur-promilia-character-fade-mac/) — full compatibility scope and the free fix are on the official site.
## Public compatibility scope

This block is mirrored to the public compatibility section. Keep it factual and free of implementation details.

- Platform: macOS on Apple Silicon (M-series) Macs, running the iOS client through a compatibility layer such as PlayCover.
- Client: TW/HK iOS client version 1.0.0.22; app short version 1.0.0, build 24; runtime resource version 3293977.
- Current release: v1.0.0.22-r3293977-mac-playcover.
- Verified: the open world, the photo mode, and the home / dormitory scenes; reconfirmed after the resource version was updated to 3293977.
- Not verified or not covered: other scenes, other regions, other client versions or resource versions.
- Version dependency: the fix is tied to a specific client and resource version. Game updates, hotfixes or asset changes invalidate it and it must be rebuilt for the new version.
- Scope of change: local visual presentation only. No game files, no artwork, no cheats, no competitive advantage. Single-player use only, and only where permitted by the game's terms of service.
<!-- PUBLIC-SCOPE:END -->


![游戏内效果预览](assets/preview.jpg)

这是一个用于 macOS 环境下 PlayCover 运行版本的资源替换包。内容仅包含经过参数调整的同名资源文件，不包含安装脚本、还原脚本、配置清单或任何自动执行程序。使用者需要自行备份，并按相对目录手动替换。

## 适用版本

| 项目 | 说明 |
| --- | --- |
| 运行环境 | macOS + PlayCover |
| 客户端版本 | 港台服 iOS 客户端 `1.0.0.22` |
| App 短版本 | `1.0.0` |
| App build | `24` |
| 运行时资源版本 | `3293977` |
| 当前发布版本 | `v1.0.0.22-r3293977-mac-playcover` |

本包只面向上述版本组合。不同客户端版本、不同资源版本或目录结构不一致时，请勿混用。

## 包内容

Release 资产为一个 ZIP 文件：

```text
azur-deblur-resources-3293977-macos.zip
```

解压后的目录结构：

```text
files/
  6frmlrjlbxj1gbyhxxjtiw.r
  hkw10izxq0yqwlqhdzw33a.r
  mcdq0wzgp9sh0twbc1xvng.r
  pyvozlswuotbdiwo9bfeq.r
  w38qc4177fnt2ip6yhla.r

files_app/
  3b6opoyvknko0lgjflltaq.r
```

| 目录 | 文件数 | 用途 |
| --- | ---: | --- |
| `files/` | 5 | 对应热更资源中的同名文件 |
| `files_app/` | 1 | 对应 App 内置资源中的同名文件 |

注：`w38qc4177fnt2ip6yhla.r` 在资源版本 `3293977` 的游戏目录中已不存在，替换时可跳过；保留在包内仅为兼容旧版本，不影响其余文件生效。

本包不修改清单文件，不新增启动项，不包含自动安装或自动还原逻辑。

## 已验证范围

已验证生效的场景：

- 大世界场景
- 拍照界面
- 家园宿舍
- 资源版本更新至 `3293977` 后再次确认仍有效

如只关注上述已验证场景，可按本说明替换；如需覆盖更多场景，需要按实际资源版本重新核对文件名与内容。

## 路径说明

下文中的 `/Users/<用户名>/` 表示当前 macOS 登录用户的主目录；`<用户名>` 是占位符，请按你本机实际用户名替换。本文不记录任何具体账号名或机器名。

两个目标目录分别是：

```text
热更资源目录：/Users/<用户名>/Library/Containers/com.jimi.azurpromilia/Data/Documents/.res/default_package/BundleFiles/
App 内置资源目录：/Users/<用户名>/Library/Containers/io.playcover.PlayCover/Applications/com.jimi.azurpromilia.app/Data/Raw/.res/default_package/
```

## 使用方式

1. 完整退出客户端。
2. 下载 Release 中的 ZIP 并解压。
3. 对将被替换的同名文件自行备份。
4. 将 `files/` 目录内的 5 个文件复制到上述“热更资源目录”，同名覆盖。
5. 将 `files_app/` 目录内的 1 个文件复制到上述“App 内置资源目录”，同名覆盖。
6. 确认目标位置存在与包内完全同名的文件后，再启动客户端。

如果目标目录中不存在同名文件，或目录层级与上述路径不一致，请停止操作。

## 还原方式

使用你在第 3 步保存的备份，按原路径覆盖回同名文件，然后重新启动客户端。

## 完整性校验

当前 Release 资产的 SHA-256：

```text
1faa401484616377793a1a5874ecabe711a28c3fa5658dc2c0d7510948055c38
```

下载后建议先校验 ZIP 完整性，再进行备份和替换。

## 注意事项

- 后续资源再次更新可能改变文件名、哈希或目录结构；本包不适用于新的资源版本。
- 客户端触发资源重新下载后，替换结果可能被同名资源覆盖；此时请先还原备份，再按新版本重新核对。
- 本文路径中的用户目录以 `<用户名>` 占位，不包含具体账号名或机器名；不提供自动执行脚本。
- 使用者应自行确认文件用途、备份状态与操作结果。

## 许可

仓库保留原有 `LICENSE` 文件。本页说明为重新编写的使用文档。

---

# English

# macOS / PlayCover Resource Pack

![In-game preview](assets/preview.jpg)

This is a resource replacement pack for the iOS client running under PlayCover on macOS. It contains only same-named resource files with adjusted parameters. It includes no installers, restore scripts, configuration manifests, or any auto-executing program. Users must back up the original files themselves and replace them manually by following the relative paths below.

## Compatibility

| Item | Value |
| --- | --- |
| Environment | macOS + PlayCover |
| Client version | TW/HK iOS client `1.0.0.22` |
| App short version | `1.0.0` |
| App build | `24` |
| Runtime resource version | `3293977` |
| Current release | `v1.0.0.22-r3293977-mac-playcover` |

This pack is intended only for the version combination above. Do not mix it with a different client version, a different resource version, or a different directory layout.

## Package contents

The release asset is a single ZIP file:

```text
azur-deblur-resources-3293977-macos.zip
```

Directory layout after extraction:

```text
files/
  6frmlrjlbxj1gbyhxxjtiw.r
  hkw10izxq0yqwlqhdzw33a.r
  mcdq0wzgp9sh0twbc1xvng.r
  pyvozlswuotbdiwo9bfeq.r
  w38qc4177fnt2ip6yhla.r

files_app/
  3b6opoyvknko0lgjflltaq.r
```

| Directory | Files | Purpose |
| --- | ---: | --- |
| `files/` | 5 | Same-named files in the hot-update resource package |
| `files_app/` | 1 | Same-named file in the App built-in resource package |

Note: `w38qc4177fnt2ip6yhla.r` is no longer present in the game directory at resource version `3293977`; you may skip it. It is kept in the pack only for compatibility with older versions and does not affect the other files.

This pack does not modify manifest files, add startup items, or contain any automatic install or restore logic.

## Verified scope

Scenes verified to work:

- Open world
- Photo mode
- Home / dormitory
- Reconfirmed still effective after the resource version was updated to `3293977`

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
4. Copy the 5 files in `files/` to the "Hot-update resources" directory above, overwriting the same-named files.
5. Copy the 1 file in `files_app/` to the "App built-in resources" directory above, overwriting the same-named file.
6. Confirm that same-named files exist at the target locations, then start the client.

If a target directory does not contain a file with the exact same name, or the directory layout does not match the paths above, stop the operation.

## Restoring

Restore the backup you made in step 3 to its original path, overwriting the same-named file, then restart the client.

## Integrity check

SHA-256 of the current Release asset:

```text
1faa401484616377793a1a5874ecabe711a28c3fa5658dc2c0d7510948055c38
```

It is recommended to verify the ZIP integrity before backing up and replacing files.

## Notes

- Future resource updates may alter file names, hashes, or directory layout; this pack is not intended for newer resource versions.
- If the client re-downloads resources, the replaced files may be overwritten. In that case, restore your backup first, then re-check against the new version.
- The user directory in the paths above uses the `<Username>` placeholder; no specific account name or machine name is included, and no auto-executing script is provided.
- Users should verify file purposes, backup status, and operation results on their own.

## License

The original `LICENSE` file is retained in this repository. This page is a newly written usage document.
