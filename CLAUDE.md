# GMI Project: AI & Marketing Automation

## 1. Environment & Build Commands
- **Primary Tech:** Google Apps Script (clasp), Node.js, Web Components
- **Deploy:** `clasp push` (GAS), `npm run deploy`
- **Lint/Check:** `npm run lint` / `clasp status`
- **Testing:** `npm test` (Must run before any PR/Commit)
- **Test-First Rule:** `npm test` は新規セッション開始時に必ず実行し、全テストがパスすることを確認してから作業を開始すること。

## 2. Core Principles (GMI Standard)
- **AIO/GEO Priority:** 常に生成AI検索（Perplexity/Genspark等）に最適化された出力を意識すること。
- **No Babysitting:** 修正案を出すのではなく、直接コードを修正し、テストが通るまで完遂せよ。
- **Modular Logic:** マーケティングロジック（MEO計算等）とインフラ（GAS/DB）を分離すること。
- **Data Integrity:** 店名（焼肉マウム等）や個室の有無といったマスターデータは、必ず最新のソースを参照し、推測で書かないこと。

<important if="MEO計算やスコアリングロジックを実装する場合">
- MEO計算ロジックは純粋関数として実装し、GAS固有API（SpreadsheetApp等）を直接呼ばないこと。
- データ取得は Repository パターンで抽象化し、テスト時は Mock に差し替え可能にすること。
- マスターデータの参照優先順位: GBP API → DB → スプレッドシート。
</important>

## 3. Code Style & Patterns
- **Naming:** キャメルケース必須。GASの場合は `functionName_` でプライベート関数を明示。
- **Documentation:** JSDocを必須とし、特に「なぜそのマーケティング戦略をとるか」の意図をコメントに残す。
- **Error Handling:** サイレントな失敗を許さない。必ずログ（Logger.log / Sentry）を仕込むこと。
- **Clean Codebase:** フレームワーク移行は完遂すること。中途半端な移行状態はClaude含むAIモデルを混乱させる。

## 4. Planning & Workflow
- **Plan First:** 実装前に必ずプランモードで設計を行うこと。
- **Small PRs:** PRは小さく保つ（目安: 118行以下）。1PR = 1機能。
- **Commit Often:** タスク完了ごとに即コミット。最低1時間に1回。
- **Squash Merge:** PRはスカッシュマージでクリーンな履歴を維持。

## 5. Debugging & Context Management
- **Context Hygiene:** タスク切替時は `/clear` でコンテキストをリセット。最大50%でコンパクト化。
- **Thinking Mode:** 常にthinkingモードを有効にし、意思決定の根拠を明示すること。
- **Agentic Search:** ベクターDBよりも glob + grep を優先。コードの最新状態との乖離を防ぐ。

## 6. Subagent Orchestration
- **Research Agent:** 最新のMEOトレンドや競合調査を `.claude/agents/researcher.md` で実行。
- **Implementation Agent:** 実装を担当。
- **QA Agent:** 実装されたコードが「京都の焼肉店」等のローカルSEOコンテキストに適合しているか厳格に審査する。
- **Subagent活用:** 重い処理や並行作業は subagent に委譲し、メインコンテキストをクリーンに保つこと。

## 7. Commands & Skills
- **Slash Commands:** 日に2回以上繰り返す作業は `.claude/commands/` にスラッシュコマンドとして定義。
- **Skill Design:** Skillの description はモデル向けトリガー条件として記述（「いつ発火すべきか」）。自明なことは書かない。
- **Gotchas:** 各Skillにはクロードの過去の失敗パターンを記録する Gotchas セクションを設ける。

## 8. Hooks
- **Auto-format:** PostToolUse フックでコード自動整形し、CI失敗を事前防止。
- **Skill計測:** PreToolUse フックでSkillの利用頻度を計測し、トリガー不足を検知。
- **Stop検証:** Stop フックで作業完了時にテスト実行・検証を自動化。
