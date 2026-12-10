# OpenCode 個人設定（WithMate用）

`natumekazuki/opencode` は、WithMate から利用する OpenCode 向けの共通作業規約・用途別ガイド・Skill・設定例の配布元である。すべての作業は WithMate 上で行う前提とし、OpenCode 単体 CLI・アプリや内蔵のサブエージェント・スケジュール機能は使用しない。作業時の常時入口は [AGENTS.md](AGENTS.md)。

## 構成

| 探したいもの | 場所 |
| --- | --- |
| 作業中の判断・条件付き参照 | [共通入口](AGENTS.md)、[用途別ガイド](docs/guides/) |
| 専門手順・設定例 | [配布Skill](skills/)、[設定例](opencode.example.jsonc) |
| 記入例・履歴 | [記入例](templates/)、[ADR](docs/adr/)、[リリースノート](docs/releases/README.md) |

## 管理先とリリース境界

- 課題・残件の管理先は [GitHub Issues](https://github.com/natumekazuki/opencode/issues)（外部書き込みは共通入口の承認範囲に従う）。統合先は `master`。
- `vMAJOR.MINOR.PATCH` タグが指すコミットを配布版とし、維持対象は各タグのリリースノートで明示した契約と配布 Skill 名・配置入口とする。破壊的な契約変更は major、互換な変更は minor／patch を上げ、[一覧](docs/releases/README.md) と版別ノートおよび GitHub Release を揃える。
- `.gitignore` は許可リスト方式とし、実設定（`opencode.json`／`opencode.jsonc`）・認証・DB・プラグイン・ローカル生成物は追跡しない。新規配布物を足すときは `.gitignore` で対象のみ許可し、`git check-ignore -v --no-index -- <path>` と `git ls-files -z | git check-ignore -z --no-index --stdin` で誤除外がないことを確認する。

## 4プロバイダーリポジトリの一致原則

共通ルール・用途別ガイド・テンプレート・共通 Skill は `.codex` を正本とし、`.codex`・`.claude`・`opencode`・`.antigravity` の4リポジトリで**プロバイダー固有の差異（入口ファイル名・ホームパス・設定ファイル形式・Skill frontmatter の自動起動制御キー・hook 仕様）以外の全ドキュメントを完全一致**に保つ。認証・実設定・WithMate 供給の一時接続情報や managed Skill は同期しない。

## WithMateでの配置と設定

配置先は OS ユーザーホーム直下の `~/.config/opencode/`。

- `AGENTS.md`、`docs/guides/`、`templates/`、`skills/` を同じ相対配置で揃える。
- `opencode.json`／`opencode.jsonc` には [opencode.example.jsonc](opencode.example.jsonc) から必要な項目を取り込み、`policies` の `subagent:*` 拒否と `permissions` の `subagent` 拒否で OpenCode 内蔵サブエージェントを無効化する。モデル・Depth の選定は WithMate の `Selection Policy` と実カタログで行い、Session／Glossary MCP も WithMate が Turn ごとに供給する。
- 配布する Skill は [design-ui-information](skills/design-ui-information/)、[relaygraph](skills/relaygraph/)、および明示起動専用の [japanese-tech-writing-review](skills/japanese-tech-writing-review/)・[natural-japanese](skills/natural-japanese/)（`metadata.opencode/autoinvoke: false` を維持、権利表示は [NOTICE](skills/natural-japanese/NOTICE)・[LICENSE](skills/natural-japanese/LICENSE)）。

## 検証と pre-commit

[`.githooks/pre-commit`](.githooks/pre-commit) と [CI](.github/workflows/ci.yml) は `python -B -X utf8 scripts/check-repo.py` で差分検査（空白・競合マーカー・管理対象 Python 宣言の docstring）、`natural-japanese` 同梱スクリプトの構文・実行例、`opencode.example.jsonc` の JSON 構文とサブエージェント拒否設定を検証する。手動確認は `python -B -X utf8 scripts/check-repo.py --staged`（または `--from master`、`--assets`）を使う。公開 CI にモデル実行や秘密情報は追加しない。
