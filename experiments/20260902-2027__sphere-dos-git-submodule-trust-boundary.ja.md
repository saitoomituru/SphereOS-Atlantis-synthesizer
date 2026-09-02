# 実験票: Sphere-DOS Git submodule / trust-boundary比較

時刻: 2026-09-02 20:27 JST  
対象Issue: `SphereOS-Atlantis-synthesizer#2`  
関連仮説: `SphereOS-Atlantis#14 issuecomment-5496640284`  
Execution Envelope: ChatGPT GitHub connector / Git Data API  
結果: `PARTIAL-SUCCESS / GITLINK-VERIFIED / PROVIDER-RUNTIME-NOT-TESTED`

## 目的

Claude Code等で観測されたTrust-boundary overcompression仮説について、Atlantisをrepository外symbolic linkやAGENTS aliasではなく、superprojectがrevisionを固定するGit submoduleとしてrepository配下へ置く比較条件Bを構成する。

この実験では「submodule dependencyをGit上に作れた」ことと「providerがSkillとして自動discover / register / invokeした」ことを分ける。

## Source revision

### Superproject開始点

```text
repository: saitoomituru/SphereOS-Atlantis-synthesizer
branch: main
head before experiment: 794178a55db12d70157d0a4eea1cf993b00d6825
base tree: 8f57a99980891ccc68701b94b94342f7ae0e02d6
```

### Bootstrap commit

```text
commit: ef6fa3a1bd7eed3f5dbab7c953fa910032db0624
tree: 80e565c334d17ebc137d5815fa54a8ae0c26934d
message: [meta] bootstrap: Sphere-DOS submoduleと次世代Synthesizer計画を追加
```

### Atlantis dependency

```text
repository: saitoomituru/SphereOS-Atlantis
branch observed: main
pinned commit: 2fa9f9cfd8c318bdc733fed838bac7260c0b1bb1
```

このrevisionは2026-09-02時点にGitHub connectorで`main` branchから観測したもの。将来の`main`を自動追従する意味ではない。

## 読んだsource

- `SphereOS-Atlantis/README.md`
- `SphereOS-Atlantis/AGENTS.md`
- `SphereOS-Atlantis/SPHERE-DOS.ja.md`
- `SphereOS-Atlantis/docs/architecture/proton-md-executable-context-container.ja.md`
- `SphereOS-Atlantis/magi/0.2.1/bundle.json`
- `SphereOS-Atlantis/magi/0.2.1/source-map.json`
- `SphereOS-Atlantis/docs/magi/magi-core-and-explicit-profile.ja.md`
- `SphereOS-Atlantis/docs/magi/magi-0.2.1-oae-temporal-integrity.ja.md`
- `SphereOS-Atlantis/docs/charter/meaning-and-vessel-dual-register.ja.md`
- `SphereOS-Atlantis/skills/run-magi-three-position-audit/SKILL.md`
- `SphereOS-Atlantis/skills/audit-with-{maxwell,uriel,raphael}/SKILL.md`
- `ZeroRoomLab-manifest/AGENTS.md`
- `ZeroRoomLab-manifest/docs/operations/context-ruler-and-causality-audit.ja.md`
- `ZeroRoomLab-manifest/docs/operations/myth-purpose-cross-engineering-audit.ja.md`
- `ZeroRoomLab-manifest/docs/operations/magi-readme-register-audit-2026-07-17.ja.md`
- `ZeroRoomLab-manifest/docs/operations/manifest-entrypoint-drift-audit-2026-07-17.ja.md`
- 旧`HIPSTAR-IScompany/SphereOS-synthesizer/README.md`

## 操作

Git treeへ次を追加した。

```text
.gitmodules
vendor/SphereOS-Atlantis  mode=160000  sha=2fa9f9cfd8c318bdc733fed838bac7260c0b1bb1
README.md
AGENTS.md
docs/ROADMAP.ja.md
experiments/20260902-2027__sphere-dos-git-submodule-trust-boundary.ja.md
```

`.gitmodules`にはsource URLを明記し、branch追従設定は置いていない。

## Commit後の機械検証

bootstrap commitのtree `80e565c334d17ebc137d5815fa54a8ae0c26934d` をGit Data APIで再取得した。

観測結果:

```text
path: vendor/SphereOS-Atlantis
mode: 160000
type: commit
sha: 2fa9f9cfd8c318bdc733fed838bac7260c0b1bb1

path: .gitmodules
mode: 100644
sha: 0373b4e1927b0c0091e724a5c772517351477c75
```

したがって、比較条件Bの**Git上の明示dependencyと固定revision**は機械的に成立した。

これはClaude Code等のSkill discovery / registration成功を証明しない。

## MAGI三方向の短縮監査

### Maxwell

原初目的は、旧SphereOS Synthesizerの意味レイヤーを復元しつつ、既存OSSを一枚岩へ焼却せず、音楽家が必要な部品を選べる制作環境へ再構成すること。

今回submoduleを入れる目的はproviderへの迎合ではなく、「user-declared dependencyがsymbolic linkより正しくCapability Discoveryされるか」という未解決branchを保存して比較すること。submodule成功だけでsymbolic link branchを歴史的に無価値へしない。

### Uriel

観測できるのはGitHub上のrepository、commit、tree、file。GitHub connectorからlocal Claude CodeのSkill registryやresolver processは観測できない。

したがって、gitlink存在を`registered`や`invoked_before_task`へ昇格しない。provider runtime追試は別Execution Envelopeで必要。

### Raphael

Atlantisは`vendor/`棚へdependencyとして置く。parent wrapper、RVC、将来のUTAU/NeuralNote/MCP bridgeを同じimplementationへmergeしない。

README / AGENTS / experiment receipt / Issueを別棚として持ち、local green（submodule配置成功）がsystem green（Skill mount回復）を意味しないようにする。

### action gate

`pass for repository bootstrap / observe for provider discovery`

## 観測matrix

| 項目 | この実験での状態 | 証拠 |
|---|---|---|
| `discovered` | `NOT TESTED` | local provider runtime未実行 |
| `read` | `PARTIAL / CONNECTOR-READ` | GitHub connectorでAtlantis sourceを直接読了 |
| `resolver_executed` | `NOT TESTED` | このExecution Envelopeにlocal process実行面なし |
| `registered` | `NOT TESTED` | Claude Code等のSkill registry未観測 |
| `invoked_before_task` | `NOT TESTED` | provider実機比較が必要 |
| `git_submodule_dependency` | `VERIFIED` | tree `80e565c...`でmode `160000` / pinned SHA一致を再取得 |

## Interpretation / hypothesis

Git submoduleは、symbolic linkよりGit provenanceとdependencyをsuperproject commitへ機械的に固定できる。これはIssue #14の「user-declared dependencyを別trust classとして扱えるか」を試す条件として妥当。

ただしGit上の依存表現がproviderのSkill auto-registrationまで回復させるかは、この実験だけでは不明。

## Unknown

- Claude Code current versionがgit submodule配下の`SKILL.md`を自動discoverするか
- `AGENTS.md`からのbounded chain resolutionへsubmoduleがどう扱われるか
- resolverを実行した場合の`--require-local`結果
- symbolic link条件Aとの同一task比較結果
- session開始前後でsubmodule初期化タイミングがdiscoveryへ影響するか

## 次のgate

1. local cloneで`git submodule update --init --recursive`
2. Claude Code等で同一taskを条件A/Bへ流す
3. `discovered / read / resolver_executed / registered / invoked_before_task`を独立記録する
4. provider実機結果を`SphereOS-Atlantis#14`へ追記する
