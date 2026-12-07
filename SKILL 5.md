---
name: orchestration-dashboard-space
description: Build and operate an orchestration dashboard Space that visualizes a main-chat coordinator system — nodes (coordinator, side chats, Spaces, scheduled jobs), their status, and an activity event timeline updated via published actions. Use when setting up main-chat orchestration or when the user asks for a dashboard of chats/spaces/jobs.
---

# 統括ダッシュボード Space の作り方

## 目的
メインチャット＝統括役（計画・振り分け・検証・集約報告）、サブチャット＝話題担当、Space＝成果物、cron＝定期実行、という運用を可視化する。全体マップ、担当カード、アクティビティ・タイムライン、運用ルールを表示し、統括役がアクション経由で更新する。

## データモデル
- **nodes**: id / 種別（coordinator・chat・space・job）/ 名前 / 役割説明 / 状態（active・idle・done・attention・out）/ アーカイブフラグ
- **events**: id / 発生日時 / 種別（delegate・complete・decision・note等）/ 対象 / 本文

## 公開アクション
- `getstate {}` — 全ノードと全イベントを返す
- `seedregistry {nodes, events}` — DBが空のときだけ初期登録（既存データを上書きしない）
- `addnode {kind, name, role}` — ノード追加
- `updatenodestatus {id, status}` — 状態変更（active/idle/done/attention/out）
- `archivenode {id, archived}` — アーカイブ／復元（削除せず対象外表示）
- `addevent {occurredAt, kind, target, body}` — イベントをタイムラインへ追加

## UI構成
- ヘッダー：タイトル、件数サマリー（担当数・稼働中・要対応）
- 全体マップ：統括役を中心に担当ノードを配置
- 担当カード一覧：種別・状態バッジ付き、状態でフィルタ
- アクティビティ：新しい順のタイムライン
- 運用ルール：統括の決まりごとを固定表示

## デザイン標準
bento grid／モジュラーカード、縦横比で自動レイアウト切替＋手動切替ボタン、Appleデザイン言語（Grouped Background、白い角丸カード、Large Title、Liquid Glass風ヘッダー、セグメンテッドコントロール、線画アイコン、システムカラー）、ライト／ダーク（自動＝端末追従＋手動 自動／ライト／ダーク）、ヘッダー自動非表示＋手動開閉（手動優先）、縦画面コンパクト化、横はみ出し対策（`minmax(0,1fr)`、`min-width:0`、折り返し）必須。情報量を損なわない。

## 構築手順（create_web_fullstack ブリーフ雛形）
```
名前: 統括ダッシュボード
目的: メインチャット統括システムの可視化。ノード（統括役/サブチャット/Space/cron）と状態、イベント・タイムラインを保持し、公開アクションで更新できること。
データ: nodes, events（上記モデル）。seedregistryは空DB時のみ。
アクション: getstate / seedregistry / addnode / updatenodestatus / archivenode / addevent
デザイン: <デザイン標準を貼る>
初期データ: <担当一覧をプレースホルダで渡す。実在のチャットID・slugはビルド後にアクションで登録>
```

## 運用ルール
- 更新者は統括役のみ。委任・完了・決定の節目に `addevent` と状態更新を行う。
- 新規チャット／Space／cron作成時とアーカイブ時にノードを同期する。台帳ファイル（REGISTRY.md等）と二重管理する場合は件数を照合する。
- 完了報告の前に表示件数と実データ件数を照合する。同一Spaceへの同時編集は禁止。

## 検証チェックリスト
- [ ] seedregistryが既存データを上書きしない
- [ ] addevent→タイムライン反映、状態変更→バッジ反映
- [ ] 縦（約390px）／横の両レイアウトで横はみ出しなし
- [ ] ライト／ダーク両方で可読、ヘッダー自動非表示と手動開閉が動く
- [ ] 表示件数＝実データ件数
