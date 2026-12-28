# FactorTrialStudio

開発プレビュー v0.1.0。合成2水準要因実験の設計、符号付き交絡群の事前確認、試行順固定、測定/訂正、相補fraction追加、厳密記述対比、検証可能な試験票・履歴復元を一貫する無料ローカルアプリです。

[English](README.md) · [ソースZIP](FactorTrialStudio-v0.1.0.zip) · [SHA-256](SHA256SUMS) · [MIT](LICENSE)

## 現状
ローカル23テスト合格。独立172計画プロファイルの全列関係・符号付きalias、100合成応答プロファイルの厳密対比/純誤差、実ループバックHTTP・SQLite・CLI・JS構文を検証。公式Playwright Chromium実行ファイル不在のため実ブラウザ試験は未実施。標準無料GitHub-hosted runnerの実受入CIを候補ZIPに対して実行します。正式版ではありません。実端末・総合アクセシビリティ・実験/統計推論・需要/商用実証なし。

## 起動
ZIP・SHA256SUMS・verify_bundle.pyを同じフォルダへダウンロードし、Python3.10以上で:

    python verify_bundle.py FactorTrialStudio-v0.1.0.zip SHA256SUMS --self-test --extract unpacked
    cd unpacked/FactorTrialStudio
    python tools/package.py --verify
    python -m factortrial.server --db factor-trial-studio.sqlite3 --port 8797

同一端末で http://127.0.0.1:8797 を開くと日本語7画面を利用できます。ランタイムは標準ライブラリのみ。実データや外部アカウント不要。半分計画の交絡と相補追加後の変化を可視化し、段階効果と元定義語が交絡し続けることを明示。未測定・除外は0扱いせずHOLD。実際の因果、製品性能、安全性、統計的有意性を主張しません。

詳細の日英README、公式資料比較、設計と合成例はZIP展開内のREADME.md、README.ja.md、docs/architecture.md、examples/demo.mdに収録。
