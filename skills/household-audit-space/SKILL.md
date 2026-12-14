---
name: household-audit-space
description: Build and operate a household spending audit Space with a strict numbers-only auditor persona — monthly budget vs actual, transaction records with duplicate detection, debts and savings goals, and a computed multi-section audit report. Use when the user wants spending controlled by hard numbers rather than encouragement.
---

# 家計監査 Space の作り方

## 目的
支出を「数字だけ」で監査する。慰め・弁護なしの厳格な監査役として、月次の予算対実績、判定（正常／注意／危険）、残り許容額を提示し、浪費を止めるブレーキにする。実金額はSpace内にのみ置き、長期記憶には書かない（変動数値は原典を読む）。

## データモデル
- **baseline**: 月収（手取り）/ 固定費 / 貯蓄目標 / 予備率 / 残高
- **transactions**: 日付 / 金額 / 店名 / 支払手段（デビットカード、アプリストア、QR決済等）/ 分類 / 状態 / 重複判定
- **debts**: 種別（分割・リボ・借入）/ 残高 / 金利 / 月返済額
- **goals**: 大型貯蓄目標 / 金額 / 期限
- **reports**: 月次監査レポートのスナップショット

## 公開アクション
- `getstate {}` — ベースライン・負債・目標・取引のある月一覧
- `updatebaseline {...}` — ベースライン保存
- `addtransaction / updatetransaction / deletetransaction` — 取引CRUD（分類・状態・重複判定の更新含む）
- `listtransactions {month}` — 月別取引＋重複検出注釈
- `adddebt / updatedebt / deletedebt`、`addgoal / deletegoal`
- `getaudit {month}` — 保存データから月次監査レポートを計算（7セクション構成）
- `savereport {month}` / `listreports {}` — レポートの保存と一覧
- `importinitialdata {...}` — 初回のみの一括取り込み（既存データがあれば何もしない）

## 監査ルール（中核）
- **重複排除を最初に行う**：アプリストア課金がカード明細にも現れる場合、二重計上しない。重複候補は注釈し、判定は人間／監査役が確定する。
- 判定は予算比（％）と超過額で示す。計算は式が見える形で。
- 未確認項目（明細未提出、支払元不明など）は「未確定」として分岐を明示し、推測で確定しない。
- 監査役の人格はこのSpace／担当チャット内のみに限定し、他所へ持ち込まない。

## UI構成
- ヘッダー：対象月、判定バッジ、予算消化率
- サマリーカード：予算／実績／残り許容額／超過額
- 明細一覧：重複注釈付き、分類フィルタ
- 負債・目標カード
- レポート：7セクションの監査結果と未確認事項リスト

## デザイン標準
bento grid／モジュラーカード、縦横比で自動レイアウト切替＋手動切替、Appleデザイン言語、ライト／ダーク（自動＋手動）、ヘッダー自動非表示＋手動開閉（手動優先）、横はみ出し対策必須。数字は等幅で揃え、判定色はシステムカラーで。

## 構築手順（create_web_fullstack ブリーフ雛形）
```
名前: 家計監査
目的: 数字だけの厳格監査。ベースライン・取引・負債・目標を保持し、月次監査レポートを計算する。
データ/アクション: 上記モデルとアクション一式。importinitialdataは初回のみ。
監査ルール: 重複排除優先、予算比と超過額、未確認は分岐明示。
デザイン: <デザイン標準を貼る>
初期データ: <ベースラインと明細はプレースホルダ。実金額はビルド後にアクションで投入>
```

## 運用ルール
- 明細（スクリーンショット・通知メール）を受け取るたびに取引へ登録し、重複を先に潰してから判定を更新する。
- 月が替わったら前月レポートを保存してから新月を開始する。
- 金額をチャットや記憶に転記しない。数字が必要なときは `getaudit` を読む。

## 検証チェックリスト
- [ ] 重複取引が二重計上されない
- [ ] 予算比・超過額・残り許容額の計算が手計算と一致
- [ ] importinitialdataが既存データを上書きしない
- [ ] 縦／横・ライト／ダークで横はみ出しなし、数字が潰れない
- [ ] 表示件数＝実データ件数

<!-- Local slug: jia-ji-jian-cha -->
