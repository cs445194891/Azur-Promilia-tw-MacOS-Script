# macOS / PlayCover 资源适配包

这是一个用于 macOS 环境下 PlayCover 运行版本的资源替换包。内容仅包含经过参数调整的同名资源文件，不包含安装脚本、还原脚本、配置清单或任何自动执行程序。使用者需要自行备份，并按相对目录手动替换。

## 适用版本

| 项目 | 说明 |
| --- | --- |
| 运行环境 | macOS + PlayCover |
| 客户端版本 | 港台服 iOS 客户端 `1.0.0.22` |
| App 短版本 | `1.0.0` |
| App build | `24` |
| 运行时资源版本 | `3283920` |
| 当前发布版本 | `v1.0.0.22-r3283920-mac-playcover` |

本包只面向上述版本组合。不同客户端版本、不同资源版本或目录结构不一致时，请勿混用。

## 包内容

Release 资产为一个 ZIP 文件：

```text
azur-deblur-resources-3283920-macos.zip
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

注：`w38qc4177fnt2ip6yhla.r` 在资源版本 `3283920` 的游戏目录中已不存在，替换时可跳过；保留在包内仅为兼容旧版本，不影响其余文件生效。

本包不修改清单文件，不新增启动项，不包含自动安装或自动还原逻辑。

## 已验证范围

已验证生效的场景：

- 大世界场景
- 拍照界面
- 家园宿舍
- 资源版本更新至 `3283920` 后再次确认仍有效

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
