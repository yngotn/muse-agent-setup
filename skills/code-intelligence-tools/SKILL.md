---
name: code-intelligence-tools
description: 大規模コードベースを扱うときに、SSD保管のコード理解ツール群（Repomix / Serena / ast-grep / codebase-memory-mcp）を必要時だけ取り出して使う。常駐させない。
---

# Code Intelligence Tools（SSD保管・必要時使用）

ユーザー決定（2026-12-14）：このツール群はマストなスキルとして、PC（Mac）に接続されたSSDに保管し、必要な時に使う。

## 保管場所
- 外部SSDの `素材庫/tools/code-intelligence/` に各リポジトリのzipとREADMEを置く。
- ローカル側の原本は取得時点のスナップショット。使う前に上流の更新・ライセンスを再確認する。

## ツールと使い分け
1. **Repomix**（yamadashy/repomix）: リポジトリ全体を圧縮して構造把握。導入済みスキルあり、まずこれ。
2. **Serena**（oraios/serena）: LSP経由でシンボル単位の参照・編集。大規模コードの正確な追跡用。
3. **ast-grep MCP**（ast-grep/ast-grep-mcp）: AST構造検索・一括書き換え。同型修正が多数あるとき。
4. **codebase-memory-mcp**（DeusData/codebase-memory-mcp）: コード知識グラフ索引。呼び出し関係の追跡用。

## 使い方の原則
- 小規模コードでは使わない（通常検索で十分、文脈を圧迫しない）。
- 使うときはSSDから取り出すか上流から再取得し、作業用ディレクトリに展開して実行。終わったら常駐させない。
- 実行前に中身とライセンスを確認する。秘密情報を索引・送信しない。
