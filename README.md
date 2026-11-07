# skills

个人 agent skill 仓库：同一份 skill 目录，同时给 Codex、Claude Code、DeepSeek Harness (DSH) 用。

## 目录结构

```
skills/
└── thesis-plot-style/
    ├── SKILL.md              # 通用正文，所有工具都读
    └── agents/openai.yaml    # 仅 Codex 使用的界面元数据，其他工具忽略
```

仓库根的 `README.md` / `LICENSE` **不要**放进 `skills/`：DSH 会把扫描根下一层的 `.md` 当成 skill 解析。

## 安装 = 挂载，不是复制

skill 不是安装包，是目录约定：每个工具只扫自己固定的根目录。

| 工具 | 用户级根 | 项目级根 |
| --- | --- | --- |
| Codex | `~/.codex/skills` | `<项目>/.codex/skills` |
| Claude Code | `~/.claude/skills` | `<项目>/.claude/skills` |
| DSH | `~/.dsh/skills`、`~/.agents/skills` | `<项目>/.dsh/skills`、`<项目>/.agents/skills` |

硬约束（DSH 侧已核实）：

- 只识别一层：`<root>/<name>/SKILL.md` 或 `<root>/<name>.md`，不支持嵌套。
- 目录名必须等于 frontmatter 的 `name`，且为 kebab-case。

用链接而不是复制，`git pull` 一次三端同时更新。

### Windows（junction，不需要管理员权限）

```powershell
$Repo   = "C:\Users\91373\repos\skills"
$Skills = @("thesis-plot-style")
$roots  = @(
  "$env:USERPROFILE\.agents\skills",
  "$env:USERPROFILE\.codex\skills",
  "$env:USERPROFILE\.claude\skills"
)
foreach ($root in $roots) {
  New-Item -ItemType Directory -Force -Path $root | Out-Null
  foreach ($s in $Skills) {
    $link = Join-Path $root $s
    if (Test-Path -LiteralPath $link) { Write-Warning "已存在，跳过: $link"; continue }
    New-Item -ItemType Junction -Path $link -Target (Join-Path $Repo "skills\$s") | Out-Null
  }
}
```

若该路径下已有同名真实目录，先改名或删除再建链接。

### macOS / Linux

```bash
Repo="$HOME/repos/skills"
for s in thesis-plot-style; do
  for root in "$HOME/.agents/skills" "$HOME/.codex/skills" "$HOME/.claude/skills"; do
    mkdir -p "$root"
    [ -e "$root/$s" ] || ln -s "$Repo/skills/$s" "$root/$s"
  done
done
```

### 拆除链接

Windows 上**必须**用 `cmd /c rmdir`，不要对 junction 用 `Remove-Item -Recurse`（旧版 PowerShell 会顺着链接删掉源仓库内容）：

```powershell
cmd /c rmdir "$env:USERPROFILE\.codex\skills\thesis-plot-style"
```

macOS / Linux：`rm` 链接本身即可，注意末尾不要带 `/`。

## 更新

```
git pull
```

- 正文（`SKILL.md` 内容）改动：DSH 下一步就会生效，无需重启。
- frontmatter（`name` / `description`）改动：目录缓存可能滞后，新开一次会话即可。

## 换机

```
git clone <repo> ~/repos/skills
```

然后跑一遍上面的挂载命令。

## 待改造（v2）

当前 `SKILL.md` 是原样搬入的版本，已知问题：

- 轴范围规则用 `math.floor/ceil`，当数据跨度远小于 1（如 0.012–0.087）或量级为 1e-6 时会退化成 0–1，应改为按跨度取 nice step 再向外对齐。
- 缺 `axes.axisbelow=True`，网格会压在数据线上面。
- 字体只有 `font.family`，没有 fallback，也没配 `mathtext.fontset='stix'`、`pdf.fonttype=42`。
- `spines.set_visible(True)` 是空操作（默认即可见）。
- `loc="best"` 不可复现，同一批图例位置会跳。
- `frameon=False` 叠在网格上图例可读性差。
- figsize 未绑定最终版心宽度，大图按比例缩放会把字号缩掉一半。
- 下方图例 + `bbox_to_anchor` 会被 `savefig` 裁掉。
- 缺配色/灰度可读性、面板标签实现、bar/log 轴说明。
- description 只有英文，中文需求可能匹配不上。
- 建议抽出 `assets/thesis.mplstyle` + `scripts/thesis_style.py`，避免每个脚本只抄一半规则。

## 许可

MIT，见 `LICENSE`。
