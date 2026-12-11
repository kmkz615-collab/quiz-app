# Skills の出典

各フォルダに元のライセンスファイルを同梱しています。

| Skill | 出典（コミット） | ライセンス | 呼び出し |
|---|---|---|---|
| impeccable | pbakaus/impeccable (bc91dce) | Apache-2.0 | 自動 / `/impeccable` |
| prototype, mobile-native, animate, gestures, break-ui, fix-layout-shift, emil-design-eng, find-animation-opportunities, review-animations, apple-design, choreograph, animation-performance, learn-taste | emilkowalski/skill (8191efe) | MIT | prototype・review-animations・learn-taste は手動、他は自動 |
| frontend-design, webapp-testing, skill-creator, theme-factory, algorithmic-art | anthropics/skills (c82f95b) | Apache-2.0 | skill-creator のみ手動 |
| systematic-debugging, verification-before-completion, writing-plans | obra/superpowers (22f0b46) | MIT | 自動 |
| grill-me, grilling, handoff, improve-codebase-architecture, codebase-design, domain-modeling, chief-of-staff, retro, writing-for-agents | mattpocock/skills (26fa27a) | MIT | grill-me・handoff・improve-codebase-architecture・chief-of-staff・retro は手動 |
| council, frontend-a11y | affaan-m/everything-claude-code (4adeee6) | MIT | council は手動 |
| archify | tt-a1i/archify (528adc4) | Apache-2.0 | 手動 |
| （CLAUDE.md の作業ルール） | multica-ai/andrej-karpathy-skills (2c60614) | MIT | 常時 |

## 軽量化のために変えた点

- 手動で使う Skill（archify, council, skill-creator）に `disable-model-invocation: true` を追加し、説明文が毎回読み込まれないようにした。
- archify から `modules/code-analysis`（17MB、大規模コードベース解析用）と `examples` を削除。図の作成には不要。
- mattpocock の Skill から他ツール用の `agents/openai.yaml` を削除。
- Karpathy Guidelines は Skill ではなく CLAUDE.md に要約して常時適用。

## 依存関係で一緒に入れたもの

- choreograph, animation-performance: Emil の Skill が `../choreograph/SKILL.md` などを参照するため。
- codebase-design, domain-modeling: improve-codebase-architecture が Skill ツールで呼び出すため。
- 未導入の参照: `pick-ui-library`（React 用ライブラリ選び。animate / gestures から「迷ったら読む」と参照されるだけで、無くても動作に支障なし）。
- writing-for-agents: retro が Skill ツールで呼び出すため。
- 未導入の参照: chief-of-staff の「大きな作業」手順が使う `to-spec` / `to-tickets` / `implement-spec`（Issue でのチケット管理向け）。中心機能（サブエージェントへの委任・日付付き wiki）と retro は動作する。
