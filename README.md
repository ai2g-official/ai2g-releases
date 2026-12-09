# ai2g Official Releases | ai2g 官方发行与示例包

Official binary & showcase package distribution repository for **ai2g** (爱涂骥).  
本仓库为 **ai2g** 官方客户端安装包与大型 AIGSF 示例工程包（`.a2gp`）的公开分发仓库（引擎核心源码独立私有维护，不在此仓库托管）。

- **Official Website / 官方网站**: [https://ai2g.com](https://ai2g.com)
- **China Mainland Mirror / 中国大陆高速镜像 (ModelScope)**: [https://modelscope.cn/datasets/GuanyiAI/ai2g-releases](https://modelscope.cn/datasets/GuanyiAI/ai2g-releases)
- **Support / 技术支持**: [support@ai2g.com](mailto:support@ai2g.com)

---

## Published Showcase Packages | 当前已发布示例包

| Tag | Package / 示例工程 | File / 文件名 | Size / 大小 | Global Direct (GitHub) | China Mainland Mirror (ModelScope) | Checksums / 校验 |
| --- | --- | --- | --- | --- | --- | --- |
| `showcase-v1.0` | **Starisle Ruins: The Warden (AIGSF 1.0 Finale)**<br>《星屿遗迹：守望者》（第 4–24 课旗舰终版） | `starisle-warden-beacon-trial.a2gp` | `300,205,649` bytes (~286.3 MiB) | [GitHub Release](https://github.com/ai2g-official/ai2g-releases/releases/download/showcase-v1.0/starisle-warden-beacon-trial.a2gp) | [魔搭社区镜像](https://modelscope.cn/datasets/GuanyiAI/ai2g-releases/resolve/master/releases/showcase-v1.0/starisle-warden-beacon-trial.a2gp) | [SHA256SUMS.txt](https://github.com/ai2g-official/ai2g-releases/releases/download/showcase-v1.0/SHA256SUMS.txt) |

**SHA-256 (`showcase-v1.0`)**:

```text
53B48EA6BFD25946F97A09F213E36A6E931F5A10A2A6A80961D7B55E54D098E7  starisle-warden-beacon-trial.a2gp
```

---

## Desktop & Mobile Client Releases | 桌面端与移动端客户端

Official **ai2g** desktop and mobile client builds (Windows / macOS / Linux / Android / iOS) will be published here under semantic version tags (`vX.Y.Z`) and automatically mirrored to ModelScope along with `SHA256SUMS.txt` manifests.

**ai2g** 官方桌面端与移动端安装程序将在对应版本发布后以语义化标签（`vX.Y.Z`）在此发布，并通过自动化流水线同步至魔搭社区镜像与 `SHA256SUMS.txt` 校验清单。

---

## Verify Download Integrity | 校验文件完整性

Before importing or running downloaded packages, verify the SHA-256 checksum against `SHA256SUMS.txt` attached to each release:  
在导入或运行下载的安装包 / 工程包前，请使用对应平台的命令核对 SHA-256 哈希值：

**Windows (PowerShell)**:

```powershell
Get-FileHash .\starisle-warden-beacon-trial.a2gp -Algorithm SHA256
```

**macOS**:

```bash
shasum -a 256 starisle-warden-beacon-trial.a2gp
```

**Linux**:

```bash
sha256sum -c SHA256SUMS.txt
```
