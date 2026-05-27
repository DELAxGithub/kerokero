# kerokero — current state (snapshot 2026-05-27)

自動スピーキング練習 CLI (Python)。Profile → Topic 生成 → 録音 → Whisper 文字起こし →
LLM (Anthropic / OpenAI) 採点 → ShadowMaster ドリル export。OSS / MIT.

## Phase
- **active** (declared at da2d54c, 2026-04 中旬)
- CLI 単体では beta 昇格しない (ADR-0002 参照、wrapper = cron + iPhone inbox + Daily Note
  が beta 昇格の必要条件)

## 最終アクティビティ
- 最終 commit: `c39316a Merge PR #3 Phase declaration` (4 週間前、2026-04-29 頃)
- 直近 PR: #3 (Phase: active 宣言), #2 (spec-best-practices-2026 + ADR-0001), #1 (agent-harness python variant)
- 未コミット変更: なし

## 直近 1 ヶ月のテーマ
1. **agent-harness 統合** (#1, #2, #3): `delax-shared-packages/templates/agent-harness/` から
   python variant を取り込み、conflict-report / test-first / finops-tiering / agent-callable
   / spec-best-practices-2026 ルール導入、ADR-0001 (Record architecture decisions)
2. **v0.3 coach mode prep** (652b348): profile-based rubrics + uv lockfile

## 構成
```
kerokero/
├── src/kerokero/        # CLI 本体 (Python)
├── topics/              # ielts / toefl / business / shadow / free モード topic 定義
├── profiles/            # ユーザープロファイル (採点ルーブリックに反映)
├── docs/
│   ├── adr/             # ADR-0001 のみ (Record architecture decisions)
│   ├── kerokero_day2_spec.md
│   └── kerokero_day3_spec.md  # TLR + ShadowMaster 連携
├── tests/
└── scripts/
```

## モード
- `ielts-part2` / `toefl-integrated` / `business` / `shadow` / `free`
- IELTS 20 + TLR 4 = 24 topics (Day 3 追加)
- TLR (Tandem Language Reunion) シナリオ: 初対面会話 4 種類

## テクニカルスタック
- Python 3.11+, hatchling 配布, PyPI 公開済 (kerokero)
- 依存: sounddevice / numpy / scipy / openai-whisper / rich / anthropic
- 開発依存: pytest / uv lockfile (2026-04 追加)

## 既知の課題 (Day 2 から Day 3 で残置)
- 発話量・タスク要件・時制が採点で課題 (Day 2 で Band 4.5×2)
- 採点フィードバックからの ShadowMaster ドリル自動生成 (Day 3 実装済とのこと、
  実走バリデーション未確認)

## 次セッション候補
1. **v0.3 Coach Mode 実装本体**: profile-based rubrics は 4 週間前に prep のみ、本体未着手
2. **wrapper 構想着手** (beta 昇格条件): cron + iPhone inbox + Daily Note の 3 要素を ADR-0002
   とリンクして設計、`~/.claude/projects/-Users-delaxpro-src/memory/kerokero.md` に書かれている v0.3 Coach Mode の続き
3. **PyPI 配布バージョン確認**: 最終リリースタグなのか、`pyproject.toml` を見て次バージョン候補
4. **ShadowMaster との連携実走**: shadow_master 側で `kerokero` の export を取り込む口の確認

## 関連メモリ
- [[kerokero]] — Python CLI スピーキング採点、v0.3 Coach Mode prep 段階
- [[shadow_master 将来検討機能]] — kerokero ドリル取込が候補に入っている
- [[reference_devlog_consolidation]] — devlog 中央集約済 (`~/src/devlog/`)
- [[agent-harness]] — python variant 採用済の最初のリポ

## 関連リポ / 連携先
- ShadowMaster (`~/src/10_apps/shadow_master/`) — kerokero export の最終受け先
- delax-shared-packages (`templates/agent-harness/`) — Phase 宣言 / Tier 規律のソース

## ノート
- README 先頭の Agent Usage セクション、OpenAPI 不要 (CLI ツール) だが `--help` で
  サブコマンド一覧 + 例 3 個が望ましい (`.claude/rules/agent-callable.md` 準拠)
- CLI なのでテストは `pytest tests/` で完結。failing test 先行ルールは Tier 1〜2 のみ。
