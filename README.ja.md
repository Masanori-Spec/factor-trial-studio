# FactorTrialStudio

実ブラウザ検証済リリース v0.1.0。合成2水準要因実験の設計、符号付き交絡群の事前確認、試行順固定、測定/訂正、相補fraction追加、厳密記述対比、検証可能な試験票・履歴復元を一貫する無料ローカルアプリです。

[English](README.md) · [ソースZIP](FactorTrialStudio-v0.1.0.zip) · [SHA-256](SHA256SUMS) · [MIT](LICENSE)

## 検証証跡（2026-12-28）

元v0.1.0 ZIPを**1バイトも変更せず**維持します。SHA-256: `72bccb1918ef003179485c6cbf11e480dda9f11eccd2704d99c79310f090fc24`。ZIP内部の日英README/UIの開発候補・ブラウザ未実施表記は試験前のものです。ルートREADMEに今回の後続検証結果を記載しました。アプリ・テスト・ワークフロー・チェックサム・ZIPは変更していません。

[実CI run 52306490520 / job 161766045009](https://github.com/Masanori-Spec/factor-trial-studio/actions/runs/52306490520/job/161766045009)、[commit cab00c3a3c3516b5ed8cbaf2548341c4caaab698](https://github.com/Masanori-Spec/factor-trial-studio/commit/cab00c3a3c3516b5ed8cbaf2548341c4caaab698) の標準Ubuntu GitHub-hosted runner全ステップ合格。外部SHA・内側24ソースマニフェスト・改変3件の拒否、23試験、独立172設計/段階プロファイル・100合成応答の正確な対比/対差SSE、JS構文が通過。公式Playwright Chromium 151.0.7922.34で実21チェック（キーボード、交絡の事前確認、欠測HOLD/除外/訂正、基礎と相補追加後の対比・段階交絡、出力の実ダウンロード・旧版不変、競合・応答喪失・復元/分岐・破損、新規完全計画、モバイル7画面）を全て合格。ページ例外0、外部通信0。

現実の実験・推論・商用優位性、実端末・手動画面目視・他ブラウザ・総合アクセシビリティは未実証です。

## 起動
ZIP・SHA256SUMS・verify_bundle.pyを同じフォルダへダウンロードし、Python3.10以上で:

    python verify_bundle.py FactorTrialStudio-v0.1.0.zip SHA256SUMS --self-test --extract unpacked
    cd unpacked/FactorTrialStudio
    python tools/package.py --verify
    python -m factortrial.server --db factor-trial-studio.sqlite3 --port 8797

同一端末で http://127.0.0.1:8797 を開くと日本語7画面を利用できます。ランタイムは標準ライブラリのみ。実データや外部アカウント不要。半分計画の交絡と相補追加後の変化を可視化し、段階効果と元定義語が交絡し続けることを明示。未測定・除外は0扱いせずHOLD。実際の因果、製品性能、安全性、統計的有意性を主張しません。

詳細の日英README、公式資料比較、設計と合成例はZIP展開内のREADME.md、README.ja.md、docs/architecture.md、examples/demo.mdに収録。
