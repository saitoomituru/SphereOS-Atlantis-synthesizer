# AGENTS.md — SphereOS Atlantis Synthesizer

このファイルは、このrepositoryを編集するAI agentのlocal operating contractです。

## 日本語既定

人間向けREADME、技術文書、Issue、commit、実験票、handoffは、日本語化によってAPI、標準名、file path、machine contractを壊さない限り常用令和日本語を既定とします。

## 必読順序

1. `README.md`
2. 本`AGENTS.md`
3. `vendor/SphereOS-Atlantis/AGENTS.md`
4. `vendor/SphereOS-Atlantis/SPHERE-DOS.ja.md`
5. 親Roadmap Issue #1と対象の子Issue
6. Proton/FAM/Meaning境界を扱う場合は`vendor/SphereOS-Atlantis/docs/architecture/proton-md-executable-context-container.ja.md`
7. project identity、status、複数repository、責務変更を扱う場合はAtlantis MAGI 0.2.1 bundle/source mapと必要なPosition source

submoduleが未初期化なら、存在しないfileを読んだことにしない。`git submodule update --init --recursive`が実行可能なExecution Envelopeか確認し、実行不能なら`NOT TESTED`としてUserへ返す。

## このrepositoryの責務

SphereOS Atlantis Synthesizerは、旧世代SphereOS Synthesizerの後継となる**軽量wrapper / component manager / semantic bridge**です。

このrepositoryが持つもの:

- component / effecterのincludeとrevision
- component capabilityとrouting
- Sphere-DOS開発面
- Proton.md / FAMを使う意味Bridge
- 下位fixture取得後の共通Audio ABI driver
- model / dataset / character terms / Provenanceの境界

このrepositoryが先に抱え込まないもの:

- OpenUtau、NeuralNote、RVC等の既存OSS丸ごとの再実装
- character-specific modelをgeneric upstream差分へ恒久混入すること
- 下位実測前の巨大Audio ABI正本
- DAW audio thread上のLLM / MCP待ち

## 子repository gate

次の子repository候補はIssue gateで管理する。

- `SOSAS-ZUNDA-AUeffector` → #3
- `SOSAS-DERUTA-AUeffector` → #4
- `SOSAS-UTAU` → #5
- `SOSAS-NeuralNote` → #6
- `SOSAS-MCP-ASTRO-bridge` → #7

Issueの開始条件が満たされる前に、空repositoryや重複forkを勢いで作成しない。

## Proton Audio ABIの登攀順序

Proton.md自体がSemantic ABIである。このrepositoryで共通Audio ABI driverを実装する責務はあるが、**下位componentより先にschemaを固定しない**。

Issue #8の開始ゲートに従い、RVC / OpenUtau / NeuralNote / MCP-ASTROから実測fixtureを得てから共通化する。

```text
observation
  != interpretation
  != semantic suggestion
  != resolved execution parameter
  != rendered audio
```

変換不能・round-trip不能な差分を黙って捨てず、loss / unknown / projectionとして記録する。

## RVC / character model境界

`saitoomituru/Retrieval-based-Voice-Conversion-WebUI`はmacOS/AU generic componentであり、可能な差分は上流化を目指す。

- generic macOS/AU codeとcharacter modelを分離する
- `.pth` / `.index` / dataset / generated audioをgeneric code repositoryへ無断commitしない
- model source、hash、利用条件、training sourceを追跡する
- modelの音質評価とcharacter / fandom / 形而上学feedbackを同一scoreへ潰さない
- 専用plugin化後はcharacter-specific Pain / Meaning trackingを専用component側へ移す

## Real-time境界

DAWのaudio callback / ProcessBlock相当では、次を禁止する。

- LLM応答待ち
- MCP network round trip待ち
- filesystemの重い同期I/O
- Python worker起動待ち
- unbounded allocation / lock待ち

semantic/control planeとreal-time audio planeを分離する。MCP / ASTRO / FAM側が停止しても、可能な範囲でaudio componentが縮退できる設計を優先する。

## SphereOS Atlantis submodule実験

関連: #2 / `SphereOS-Atlantis#14`追加仮説C。

このrepositoryでは、Claude Full Chin / Trust-boundary overcompression問題の比較実験として、Atlantisをsymbolic linkやAGENTS aliasではなくGit submoduleで保持する。

```text
vendor/SphereOS-Atlantis
```

規則:

- superprojectが指すgitlink SHAを正とする
- 既定運用で`git submodule update --remote`しない
- submodule revision更新は別commitで明示する
- symbolic link版を追加して比較条件を汚さない
- `read`成功を`registered`成功へ読み替えない
- 最低限`discovered / read / resolver_executed / registered / invoked_before_task`を別々にreceipt化する
- provider / agentの自動Skill discoveryは実機観測なしに実装済みと表示しない

## Evidence / status

- Git treeにgitlinkがあること → submodule dependencyの機械的証拠
- submodule内fileを読めたこと → `read`
- resolver command exit 0 → `resolver_executed`
- callable Skillとして一覧に現れたこと → `registered`
- task着手前に実際に発火したこと → `invoked_before_task`

これらを相互代用しない。

`NOT IMPLEMENTED`、`NOT TESTED`、`RESOURCE-WAIT`、`REVIEW-WANTED`、`unknown`を使い分ける。

## MAGI / Position-talk

project identity、status、責務、複数repositoryの優先順位、公開claimを変更する場合、Atlantis側の現行MAGI bundle/source mapを明示的に読み、Maxwell / Uriel / Raphaelの差分を多数決で潰さない。

最低限:

- Declared Position
- Position-talk Risk
- Claim Scope / Medium Register
- Ruler Provenance
- Nerf Risk
- Unknown / User Gate
- OAE Temporal Integrity

を分離する。

今回のlocal原則として、固定企業roadmapや資本量を真理定規へ昇格しない。一方で、創作理念を理由に実装状態、license、real-time制約、machine evidenceを上書きしない。

## 実験票

意味のある追試、失敗、resource wait、provider差、submodule discovery差は`experiments/`へ保存する。

最低限:

```text
時刻
Issue
source revision
Execution Envelope
目的
操作
observed
interpretation / hypothesis
unknown
result
next gate
```

失敗を消して成功ログだけ残さない。

## Git変更

- unrelatedなユーザー変更を消さない
- `reset --hard`、`clean -fd`、無断rebaseを禁止
- submodule更新と他の意味変更を可能な範囲で分ける
- commit形式はAtlantisに合わせ`[layer] scope: 日本語の説明`を基本とする
- machine-sensitive identifierは無理に日本語化しない

## Handoff

作業終了時は最低限、次を残す。

- 対象Issue
- HEAD
- 変更した責務
- 読んだsource / pinned revision
- mechanical verification
- human / DAW / provider実機で未試験の範囲
- experiment receipt
- upstreamable差分
- blocked / unknown
- 次に登るIssue
