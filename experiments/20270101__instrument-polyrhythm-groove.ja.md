# 楽器別ポリリズム・グルーヴ制御：実素材実験票

- 日付: 2027-01-01 JST
- Issue: #9（親 #1、関連 #6 / #7 / #8）
- 基準 revision: c51836aa5b37f61dad01fc764c91966340a3bb61
- Atlantis pin: 2fa9f9cfd8c318bdc733fed838bac7260c0b1bb1
- Execution Envelope: ChatGPT / Python mido / GitHub connector。Sphere-DOS boot、resolver、DAW再生は本作業では NOT TESTED。
- 状態: 声部分離実素材あり、独立格子エンジン NOT IMPLEMENTED。

## 目的 / Artist observation

耳修正済みの採譜「森のキノコにご用心」（スーパーマリオRPGの楽曲に由来する第三者楽曲の採譜）を入力とし、音域・同時発音時の順位・持続時間から声部を仮分離。Artistは出力の聴感を「縦ノリ横乗り前後がパートごとで自然に変わる」と報告した。これはArtistの評価であり、独立ポリリズム処理済みという機械的証拠ではない。

## 現物の再検証

| file | BPM | PPQ | seconds | notes | SHA-256 |
|---|---:|---:|---:|---:|---|
| source（手元の原採譜） | 120 | 15360 | 58 | 742 | c8dd4e3244758ce5a1ba5181b1816fdd617377fe937f8b0d7996b2d7462d8346 |
| mushroom_forest_split_original.mid | 120 | 15360 | 58 | 742 | fd6d6e86f15bcc8e495b7f8462911bf4bb8ca5db67697857f19814d6632a6851 |
| mushroom_forest_split_187_5.mid | 187.5 | 15360 | 58 | 742 | a369b4750be30f69beabe8661054bf1e9c8c41c4b70cfb8321965f314c3ac213 |

再検証: midoでFormat 1、全ノート数、テンポ、PPQ、長さ、トラック名を確認。原テンポ版はpitch、ON/OFF、velocity、絶対発音時刻のmultisetが全1484イベント一致（チャンネル・順序を除く）。187.5版はpitchとvelocityごとのイベント時刻を整列して比較した最大絶対差10.4167μs。テンポグリッドの再解釈であり演奏速度を倍化していない。初回分類スクリプトそのものは本作業で再取得していない。

| track | notes |
|---|---:|
| Bass | 197 |
| Koto | 222 |
| Shamisen | 253 |
| Jazz Piano | 70 |
| Jazz Drums (empty) | 0 |

ドラムは空であり、音色ライブラリ、DAWレンダリング、Artist以外の聴感評価は未試験。初回の声部分離はヒューリスティックであり、旋律・内声の完全識別は主張しない。

## 次世代設計候補（DESIGN / HYPOTHESIS）

共通transport上にtrack-localな発音格子、アクセント周期、swing比、前後microtiming、gate、polyphony limitを独立定義する。琴の余韻と三味線のアタックに応じ、琴は8分、三味線は各拍3連、bassは4/4、piano/drumsは独立swingを候補にする。4/4小節に4/8/12分割を置く場合の共通格子はLCM=24。小節で全アクセントをリセットせず、例えば琴3音周期、三味線4音周期で位相を回す。小節内で完結する格子自体と、小節を跨いで回転するアクセントは別parameter。polyphonyと時間分割は本来独立であり、楽器特性に基づく意図的な結合はArtistの選択とする。

原MIDI → 観測 → 声部候補 → Artist採用 → track-local grid/swing/phase/gate → MIDI projection → DAW render。
原ノート、元テンポ、採用前の提案、解決済みparameter、出力を別保存する。音色ごとの発音遅延や余韻はMIDI gateだけでは保証できない。

M2採譜観測とM3 Arranger / Player Ghostの接点。LLM/MCP待ちをリアルタイム音声threadへ置かない。M4 ABIの正本化はしない。子repo新設はIssue gateで判断する。

## MAGI観点（手動の設計整理、resolver NOT TESTED）

- Maxwell: Artistの自由なノリ、未採用の格子、原MIDIへの復帰を保持。固定4/4クオンタイズを唯一の定規にしない。
- Uriel: MIDIイベント再検証、本人の聴感、未実装の変換、DAW未試験を分離。historical-oae-unavailable。
- Raphael: Meaning=楽器別のノリ、Vessel=MIDI、Bridge=score/DAW adapter、Supply=音源・試験環境。局所成功をABI全体の成功へ昇格しない。
- Position-talk risk: AI側がArtistの採否を代行すること。Ruler provenance: Artist指示とMIDI時刻の検証。User gate: 楽器別設定の採否、素材の配布条件。既存責務・Registry・statusの変更なし。

## 素材と権利境界

試験素材はArtist提供の耳修正済み採譜とその変換。元楽曲に由来するため、コードのApache-2.0を音楽データへ適用しない。原曲の権利、配布許諾は未確認。研究用fixtureという名称自体は許諾を意味しない。第三者利用・再配布には別途条件確認が必要。

## Next gate

1. 同時発音の保持、note-off対応、異なるテンポでのround-trip検証。
2. 楽器別格子、アクセント、swing、gate、microtimingの独立試験。
3. Artistの比較聴取（元版/分離のみ/格子適用/位相回転）。採否と主観を別記録。
4. DAW import/export と音源固有のアタック・余韻を検証。既存OSS再利用を先に調査。

## 格納範囲 / handoff

PRにはArtistが評価した分離結果の187.5 BPM版を収録。原採譜と120 BPM比較版は手元保管であり、このPRには未収録。Git blob SHA `ea84973687fa2c25670ed318b1dbcf79cc466839` を手元の実ファイルと照合済み。途中でbase treeを指定できなかったコミットが生じたが、次のコミットで基準treeを復元し、mainとの差分が実験票とMIDIの追加のみであることを確認した。mainおよびsubmodule pinは変更しない。
