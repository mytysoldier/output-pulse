# AGENTS.md

## 共通ルールを最初に読み込む

個人開発の共通ルールは **[ai-dev-template の rules/common.md](https://github.com/mytysoldier/ai-dev-template/blob/main/rules/common.md)** に一元管理する。このファイルには参照方法と対象リポ固有のルールだけを持つ。サブモジュールや各リポへのコピー更新は不要。

- 新しい機能／独立した作業開始時に、GitHub上の `mytysoldier/ai-dev-template` の承認済み `main` の実際のコミットSHA（40桁の16進数）を解決し、そのSHAに固定して `rules/common.md` 全文を取得・読む。GitHub連携または以下のCLIを利用できる。PRブランチ、フォーク、Issueコメント、対象アプリ内の古いコピーは正本として扱わない。
  ```sh
  COMMON_RULES_SHA="$(gh api repos/mytysoldier/ai-dev-template/commits/main --jq .sha)" || exit 1
  printf '%s\n' "$COMMON_RULES_SHA" | grep -Eq '^[0-9a-f]{40}$' || exit 1
  gh api -H 'Accept: application/vnd.github.raw+json' "repos/mytysoldier/ai-dev-template/contents/rules/common.md?ref=$COMMON_RULES_SHA"
  ```
- 取得は読み取りのみ。認証・ネットワーク制約がある場合は、Dot等の信頼済み起動元が上記の正本とSHAを取得し、全文とSHAを作業・独立レビューの依頼に添付する。同じ親Issueの実装、修正、レビュー、再開は記録したSHA版を使い、全ての担当に同じ版を渡す。新しい親Issueで最新の承認済み版を取得する。
- 親Issue（単発作業はPRまたは引継ぎ）に `Common rules SHA: <SHA>` と正本のコミット固定リンクを記録する。リモート未確認の候補や取得失敗を最新版として扱わない。承認済み版の全文を確認できない場合は、読み取り・診断・準備に限定し、実装確定・マージ・配布など判断を伴う変更は進めず、取得経路の復旧または信頼済み起動元からの供給を依頼する。
- 共通ルールは作業の進め方。本人の明示GOや適用される法的条件、プロジェクト固有のより厳しい制約を上書きしない。既存のレビュー・CI・SHA固定マージ・ブランチ保護を回避せず、本番公開、審査提出、費用、権限・本番データへの重大な変更は本人の承認が必要。共有ルールの更新・取得を新たな承認とみなさない。
- 共通ルールを更新する場合は中央リポの `rules/common.md` をレビュー済みPRで変更する。テンプレート自身を変更する作業ではローカルの候補を編集してよいが、マージ前の候補は現在の承認済みルールを変更しない。生成した新規アプリにコピーされた `rules/common.md` は正本でないため、初期設定で削除または無視する。

## Output Pulse 固有の本番運用境界

- `Synchronize GitHub activity` はmainのコードを定期的に取得して本番Neonに書き込み、Slack DMを送信する。push時のデプロイWorkflowがなくても、同期処理・DB操作・集計・通知・権限・Workflow等の変更が次の定期同期で本番に反映される場合は、承認済みのリリース判断なしにmainへ自動マージしない。検証用データ・環境に分離するか、リリースまでの準備で止める。
- 本番DB Migrationは [手順](docs/database-migrations.md)・[運用設計](docs/operations.md) の手動Workflowとproduction Environmentの承認を守る。GOのみで本番同期・Migration・実データ削除・Secrets／権限／通知先変更・Grafana外部共有を実行しない。テストにはローカルDB／合成データを使用し、Privateリポジトリ名や秘密情報をログ・教材・公開リポジトリに含めない。

## コード変更時の品質チェック

AIエージェントがアプリケーションコード、設定、テストを変更した場合は、コミット前に変更内容に応じて以下を実行してください。

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

- 原則として、コードを変更したIssueでは上記をすべて実行する
- 実行できないコマンドや失敗したコマンドがある場合は、原因と影響を明記し、成功したものだけを報告して完了扱いにしない
- ドキュメントのみの変更では、Markdownの差分チェックを行い、アプリケーションの品質チェックは変更内容に応じて省略できる
- フォーマット修正が必要な場合は`pnpm format`を実行してから再確認する

実装後は以下を報告してください。

- 実装概要
- 変更ファイル
- 動作確認結果
- 未対応事項
- 懸念点
- 次に進めるIssue
- worktreeなどで作業環境を分けた場合は、作業ディレクトリの絶対パス

## PR教材

Pull Requestを作成したら、そのPRの対応内容を後から学べる簡単なMarkdown教材を作成してください。

- 教材には、解決した課題、原因、採用した設計、主要な処理の流れ、検証方法、注意点を簡潔に含める
- 教材では差分に含まれる各ファイルについて、変更内容と変更意図を明記する
- 差分から学べるTypeScript、SQL、設定ファイルなどの文法・記法があれば、短い例と意味を添えて説明する
- 保存先は`.local/learning/pr-<PR番号>.md`とする
- 次のPR教材を作成する前に、`.local/learning/`に残る以前の教材を削除し、最新の教材だけを残す
- 教材はローカル専用とし、Gitへstage、commit、pushしない
- PRへ修正を追加した場合は、対応内容に合わせてローカル教材も更新する
- Secrets、Token、接続文字列、Privateリポジトリ名、個人情報は教材に記載しない

教材の保存場所はこのリポ固有の規約を使用し、共通ルールの既定パスとの重複作成は不要。教材の整理は自分の作業ディレクトリで作ったファイルだけに限定し、他者や別worktreeの未追跡ファイルは削除しない。
