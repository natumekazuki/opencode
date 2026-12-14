# OpenCode 個人設定（WithMate用）

`natumekazuki/opencode` は、WithMate で使う共通作業規約・用途別ガイド・Skill と、OpenCode 固有の設定例を配布するリポジトリである。作業時の入口は [AGENTS.md](AGENTS.md)。OpenCode 単体 CLI・アプリを作業環境には使わない。

## 構成

| 探したいもの | 場所 |
| --- | --- |
| 作業中の判断・条件付き参照 | [共通入口](AGENTS.md)、[用途別ガイド](docs/guides/) |
| 専門手順・設定例 | [配布Skill](skills/)、[設定例](opencode.example.jsonc) |
| 記入例・履歴 | [記入例](templates/)、[ADR](docs/adr/)、[リリースノート](docs/releases/README.md) |

## 管理先とリリース境界

他のプロジェクトでも参照する `AGENTS.md` や用途別ガイドには、共通の作業規約だけを記載する。本リポジトリ固有の保守手順は、この README に置く。

- 課題・残件の管理先は [GitHub Issues](https://github.com/natumekazuki/opencode/issues)（外部書き込みは共通入口の承認範囲に従う）。統合先は `master`。
- `vMAJOR.MINOR.PATCH` タグが指すコミットを配布版とし、維持対象は各タグのリリースノートで明示した契約と配布 Skill 名・配置入口とする。破壊的な契約変更は major、互換な変更は minor／patch を上げ、[一覧](docs/releases/README.md) と版別ノートおよび GitHub Release を揃える。
- WithMate の変更を共通規約に反映するときは、前回の確認版から対象版まで、途中のプレビューも含めて変更点を照合する。確認した WithMate の版の範囲と反映内容を、本リポジトリの版別リリースノートに記録する。
- `.gitignore` は許可リスト方式とし、実設定（`opencode.json`／`opencode.jsonc`）・認証・DB・プラグイン・ローカル生成物は追跡しない。新規配布物を足すときは `.gitignore` で対象のみ許可し、`git check-ignore -v --no-index -- <path>` と `git ls-files -z | git check-ignore -z --no-index --stdin` で誤除外がないことを確認する。

## プロバイダー共通の規約と固有の設定

Codex・Claude・OpenCode・Gemini で共通に使う作業規約・用途別ガイド・テンプレート・共通 Skill は、`.codex` を正本とし、各プロバイダーで共通部分の内容を一致させる。入口ファイル名・ホームパス・設定形式・Skill frontmatter の自動起動制御キー・Hook・モデル指示などは、各プロバイダーの契約に合わせる。認証・実設定・WithMate が供給する一時接続情報・managed Skill は同期しない。

## WithMateでの配置と設定

配置先は OS ユーザーホーム直下の `~/.config/opencode/`。

- `AGENTS.md`、`docs/guides/`、`templates/`、`skills/` を同じ相対配置で揃える。
- `opencode.json`／`opencode.jsonc` には [opencode.example.jsonc](opencode.example.jsonc) から必要な項目を取り込み、`policies` の `subagent:*` 拒否と `permissions` の `subagent` 拒否で OpenCode 内蔵サブエージェントを無効化する。モデル・Depth の選定は WithMate の `Selection Policy` と実カタログで行い、Session／Glossary MCP も WithMate が Turn ごとに供給する。
- 配布する Skill は [design-ui-information](skills/design-ui-information/)、[relaygraph](skills/relaygraph/)、および明示起動専用の [japanese-tech-writing-review](skills/japanese-tech-writing-review/)・[natural-japanese](skills/natural-japanese/)（`metadata.opencode/autoinvoke: false` を維持、権利表示は [NOTICE](skills/natural-japanese/NOTICE)・[LICENSE](skills/natural-japanese/LICENSE)）。

## 検証と pre-commit

[`.githooks/pre-commit`](.githooks/pre-commit) と [CI](.github/workflows/ci.yml) は `python -B -X utf8 scripts/check-repo.py` で差分検査（空白・競合マーカー・`scripts/check-repo.py` で追加・変更した関数・クラスの docstring）を行う。`natural-japanese` 同梱スクリプトの構文・実行例と、`opencode.example.jsonc` の JSON 構文・`policies` のサブエージェント拒否設定も検証する。pre-commit は影響のある配布物を、CI はすべての配布物を検証する。手動確認は `python -B -X utf8 scripts/check-repo.py --staged`（または `--from master`、`--assets`）を使う。公開 CI にモデル実行や秘密情報は追加しない。
