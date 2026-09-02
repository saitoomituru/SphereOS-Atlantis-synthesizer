# Roadmap — SphereOS Atlantis Synthesizer

状態: `[ACTIVE-ROADMAP]` `[RESOURCE-GATED]`  
公開Roadmap正本: [Issue #1](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/1)  
運用projection: [GitHub Project #2](https://github.com/users/saitoomituru/projects/2)

このRoadmapは固定納期の線形queueではありません。各Milestoneは登攀棚であり、開始条件が成立したbranchから実装します。

## M0 — Atlantis bootstrap / trust-boundary追試

Issue: [#2](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/2)

目的:

- SphereOS Atlantis / Sphere-DOSをGit submoduleとして明示dependency化する
- symbolic link / alias方式とClaude Code等のCapability Discovery差を比較できる状態にする
- `discovered / read / resolver_executed / registered / invoked_before_task`を分離してreceipt化する

現在:

- Git submodule搭載を実装中
- provider実機でのSkill auto-registration比較は別途追試

## M1 — Voice Transformer

### ZUNDA

Issue: [#3](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/3)

開始ゲート:

- generic RVC macOS/AUのend-to-end歌唱変換
- model source / terms / quality確認
- generic codeとcharacter-specific assetの分離

現在: `MODEL-WAIT`

### DERUTA

Issue: [#4](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/4)

開始ゲート:

- generic RVC macOS/AUのend-to-end歌唱変換
- model / terms / asset shelf確定
- fandom / character Meaning feedbackの受け皿維持

現在: `FEEDBACK-WINDOW`

開発者報告上の耳評価と、repository内の機械receiptは別証拠として扱う。

## M2 — Score / Singer adapter

### OpenUtau

Issue: [#5](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/5)

- upstream extension surfaceを先に調べる
- forkよりadapterを優先する
- score / phoneme / pitch / expression fixtureを得る

### NeuralNote

Issue: [#6](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/6)

- Audio→note / timing / pitch bendをraw observationとして扱う
- RMVPE等との比較で失われる歌唱表情を測る
- vibrato / scoop / fall等の意味分類を観測器本体へ混ぜない

## M3 — MCP / ASTRO semantic bus

Issue: [#7](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/7)

- FAM / Proton.md metadataをMCPへbridgeする
- Role / Instance Ghost / ASTRO slotをauthorityと分離する
- real-time audio planeとsemantic/control planeを分離する
- AI切断時の縮退経路を残す

## M4 — Proton.md共通Audio ABI driver

Issue: [#8](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/8)

これは下位component試験後の上位登攀。

開始条件:

- RVC fixture
- OpenUtau fixture
- NeuralNote fixture
- MCP-ASTRO semantic fixture

が最低限揃うこと。

親repositoryは、そこから共通化可能なAudio / Note / Pitch / Expression / FAM / Provenance bridgeを定義する。

`Proton.md`がSemantic ABIの正本であり、Audio ABI driverはその上に別の意味支配層を作らない。

## 横断不変条件

```text
workspace membership != implementation dependency
coexistence != merge
observation != interpretation
semantic suggestion != execution authority
model quality != character meaning approval
local green != system green
```

- 子repositoryはIssue gate前に作成しない
- generic upstream codeとcharacter-specific assetを分離する
- code license、model terms、dataset terms、character termsを一枚へ潰さない
- real-time audio threadでLLM / MCP / heavy I/O待ちをしない
- 未試験branchを失敗として焼却しない
- 実装されていないbranchを完成済みとして表示しない

## Project #2へのprojection

Project #2は棚・優先順位・進捗のprojectionとして使う。公開Issueと本Roadmapが目的・開始条件・受入条件の正本である。

Project fieldやMilestone表示とIssue本文が食い違った場合、silent rewriteせず差分をIssueへ返す。
