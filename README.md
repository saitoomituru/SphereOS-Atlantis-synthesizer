# SphereOS Atlantis Synthesizer

**音楽家の意味を削らず、既存OSSを巨大な一枚岩へ溶かさず、必要な部品だけ卓へ呼び出す。**

SphereOS Atlantis Synthesizer は、旧世代 [`HIPSTAR-IScompany/SphereOS-synthesizer`](https://github.com/HIPSTAR-IScompany/SphereOS-synthesizer) のサービス終了後を継ぐ次世代系です。

旧版は、抽象的・形而上学的な制作指示をMIDIや音響制御へ写像する実験環境でした。Atlantis世代では、特定のブラウザー、単一AI、単一vendor、単一synthesizerへ全責務を押し込まず、**Audio Unit、歌唱変換、歌声合成、歌唱解析、MCP、FAM、Proton.mdを疎結合なcomponentとして束ねる軽量ラッパー**へ再構成します。

このrepositoryの主役は、万能AIではありません。最終的な主役はミュージシャンと制作現場です。

- 歌いたければ歌う
- MIDIで打ちたければ打つ
- OpenUtauを使いたければ使う
- RVCで声色だけ変えたければ変える
- AIへ意味付けを頼みたければ頼む
- AIを切っても、可能な範囲で音楽制作は続く

GUIはarchitectureの展示場ではなく、演奏と制作を邪魔しない道具を目指します。

---

## 現在の状態

| 対象 | 状態 | 正本 / Issue |
|---|---|---|
| 親ラッパー / component管理 | `BOOTSTRAPPING` | [Roadmap #1](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/1) |
| SphereOS Atlantis / Sphere-DOS | `GIT SUBMODULE PINNED` | `vendor/SphereOS-Atlantis` / [#2](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/2) |
| RVC macOS / Audio Unit | `IN DEVELOPMENT` | [`Retrieval-based-Voice-Conversion-WebUI`](https://github.com/saitoomituru/Retrieval-based-Voice-Conversion-WebUI) |
| SOSAS-ZUNDA-AUeffector | `MODEL-WAIT / REPO NOT CREATED` | [#3](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/3) |
| SOSAS-DERUTA-AUeffector | `FEEDBACK-WINDOW / REPO NOT CREATED` | [#4](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/4) |
| SOSAS-UTAU | `DESIGN-GATE / REPO NOT CREATED` | [#5](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/5) |
| SOSAS-NeuralNote | `DESIGN-GATE / REPO NOT CREATED` | [#6](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/6) |
| SOSAS-MCP ASTRO bridge | `DESIGN-GATE / REPO NOT CREATED` | [#7](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/7) |
| Proton.md共通Audio ABI driver | `UPPER-CLIMB / WAITING FOR FIXTURES` | [#8](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/8) |

`REPO NOT CREATED`は失敗ではありません。子repositoryは空箱を先に量産せず、部品試験と責務境界が成立した時点でIssue gateから作成します。

## Architecture

```text
                         SphereOS Atlantis Synthesizer
                     component / effecter / semantic wrapper
                                      │
                    Proton.md / FAM / routing / provenance
                                      │
          ┌───────────────┬───────────┴───────────┬───────────────┐
          │               │                       │               │
   Voice Transformer   Singer / Score          Analyzer      Semantic Bus
          │               │                       │               │
      RVC macOS/AU     OpenUtau adapter       NeuralNote      MCP / ASTRO
          │                                       │               │
   ┌──────┴──────┐                         raw observation    FAM / Instance
   │             │                               │            Ghost / Role
 ZUNDA        DERUTA                        interpretation
 effecter     effecter                           │
   │             │                               └─────┐
   └──── audio / preset / character-specific ──────────┘
                                      │
                                  DAW / AU
```

### 親がやること

- component / effecterのincludeとrevision固定
- component capabilityとroutingの管理
- Sphere-DOS開発面の供給
- Proton.mdをSemantic ABIとして使うBridge
- 下位componentの実測後に共通Audio ABI driverを実装する
- model、dataset、character terms、Provenanceの境界管理

### 親が先にやらないこと

- OpenUtauやNeuralNoteを丸ごと再実装する
- 下位componentの実測前に理想Audio ABIを固定する
- キャラクター固有modelを汎用RVC upstream差分へ恒久混入する
- MCP / LLM応答待ちをreal-time audio threadへ直結する
- Roleや人格modelをDAW操作authorityへ自動昇格する

## Component climb

### M0 — Atlantis bootstrap / trust-boundary追試

SphereOS Atlantisをsymbolic linkやAGENTS aliasではなく、Git submoduleとしてrepository配下へ固定します。

これは [`SphereOS-Atlantis#14` のTrust-boundary overcompression仮説](https://github.com/saitoomituru/SphereOS-Atlantis/issues/14#issuecomment-5496640284) に対する実運用比較でもあります。

```bash
git clone --recurse-submodules https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer.git
```

既存cloneでは:

```bash
git submodule update --init --recursive
```

submoduleはsuperprojectが指すcommitを正とします。既定運用で`git submodule update --remote`は行いません。

### M1 — Voice Transformer

汎用RVC macOS/AUを先に成立させます。その後、ずんだもん／デルタもん固有のmodel、preset、GUI、意味feedbackを専用effecterへ切り離します。

汎用RVC forkは、character-specific assetを抜いたpureなmacOS/AU差分へ戻し、可能ならupstreamへ返します。

### M2 — Score / Singer

OpenUtauは歌唱engine / score editor、NeuralNoteはAudio→note / pitch観測器として扱います。

観測、解釈、歌唱生成を一つのAI判断へ潰しません。

### M3 — MCP / ASTRO semantic bus

FAMやProton.mdのMeaning / ProvenanceをMCPへpipeします。将来、レコーディングエンジニア、ミュージシャン、P、AD等のInstance GhostやASTRO人格modelをslotへ置ける構成を目指します。

ただしsemantic/control planeはreal-time audio planeと分離します。

### M4 — Proton.md共通Audio ABI driver

ここは**下位部品のテスト後に登る上位工程**です。

RVC、OpenUtau、NeuralNote、MCP-ASTROから実際のfixtureを取り、共通化できるものとlossy projectionになるものを測った上で、Proton.md上のAudio / Note / Pitch / Expression / FAM / Provenance bridgeを定義します。

先にschemaを神託して部品へ押し付けません。

## Model / character boundary

code、model、dataset、character termsは同じ権利・同じ意味レイヤーではありません。

- generic codeはgeneric codeとして管理する
- model / indexはsource、hash、利用条件を追跡する
- training dataはmodel配布可否と別に扱う
- character固有の意味・形而上学・fandom feedbackを技術benchmarkだけへ縮約しない
- 逆に、意味feedbackをmodel性能の機械検証済み証拠へ変換しない

専用plugin成立後、各modelの形而上学feedback loopはPain / Meaningの情報子工学trackingへ移します。

## Sphere-DOS / Atlantis dependency

このrepositoryはSphereOS Atlantisを次へ固定します。

```text
path: vendor/SphereOS-Atlantis
source: https://github.com/saitoomituru/SphereOS-Atlantis.git
pinned revision: 2fa9f9cfd8c318bdc733fed838bac7260c0b1bb1
```

入口:

- `vendor/SphereOS-Atlantis/AGENTS.md`
- `vendor/SphereOS-Atlantis/SPHERE-DOS.ja.md`
- `vendor/SphereOS-Atlantis/docs/architecture/proton-md-executable-context-container.ja.md`

submoduleが読めることと、coding agentへSkillとして自動registerされたことは同義ではありません。追試では`discovered / read / resolver_executed / registered / invoked_before_task`を別々に記録します。

実験票: [`experiments/20260902-2027__sphere-dos-git-submodule-trust-boundary.ja.md`](experiments/20260902-2027__sphere-dos-git-submodule-trust-boundary.ja.md)

## Roadmap / Project

公開Roadmapの正本は [Issue #1](https://github.com/saitoomituru/SphereOS-Atlantis-synthesizer/issues/1) と各子Issueです。

運用projectionとして [`プロジェクトスフィア：サルベージエッジスフィア #2`](https://github.com/users/saitoomituru/projects/2) を使います。

フェーズ詳細は [`docs/ROADMAP.ja.md`](docs/ROADMAP.ja.md) を参照してください。

## License

repositoryのcodeはルート`LICENSE`に従います。third-party component、model、dataset、voice / character assetは、それぞれのsource license / terms / lineageを別に保持します。

submoduleを含めたことは、submodule側assetの権利移転、公式認定、人格、authorityを意味しません。
