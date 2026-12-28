# FactorTrialStudio

Verified release v0.1.0. Local workbench for synthetic two-level factorial design, exact signed alias/contrast inspection, frozen execution orders, reasoned measurement correction, complementary fraction and immutable evidence packets.

[日本語](README.ja.md) · [Source ZIP](FactorTrialStudio-v0.1.0.zip) · [SHA-256](SHA256SUMS) · [MIT](LICENSE)

## Verified release evidence — 2026-12-28

The original v0.1.0 archive remains **byte-for-byte identical**, SHA-256 `72bccb1918ef003179485c6cbf11e480dda9f11eccd2704d99c79310f090fc24`. The extracted documentation and UI retain the development-preview wording from before CI; this root evidence supersedes the earlier test-pending status. No application, test, workflow, checksum or archive contents changed.

[Exact run 52306490520 / job 161766045009](https://github.com/Masanori-Spec/factor-trial-studio/actions/runs/52306490520/job/161766045009), [commit cab00c3a3c3516b5ed8cbaf2548341c4caaab698](https://github.com/Masanori-Spec/factor-trial-studio/commit/cab00c3a3c3516b5ed8cbaf2548341c4caaab698): all steps passed on the standard Ubuntu GitHub-hosted runner. Outer SHA, 24 source manifest members and three tampered-package rejection tests passed; 23 backend/CLI/HTTP/SQLite tests, independent enumeration of 172 design profiles and 100 exact response profiles, and JS syntax all passed. Official Playwright Chromium 151.0.7922.34 executed all 21 acceptance checks: keyboard, exact signed alias preview, HOLD/exclusion/reopen, base/complement contrasts, independent fixed evidence/download, stage alias, stale tab/lost-response retry, history/restore/fork/corruption, new full design, and seven mobile views. Page errors = 0, external requests = 0.

The result is evidence for the exact archived source on this runner. No manual screenshot inspection, physical-device, cross-browser, full accessibility, real experiments or statistical-inference validation is claimed.

## Run
Download the ZIP, SHA256SUMS and verify_bundle.py to one directory. With Python 3.10+:

    python verify_bundle.py FactorTrialStudio-v0.1.0.zip SHA256SUMS --self-test --extract unpacked
    cd unpacked/FactorTrialStudio
    python tools/package.py --verify
    python -m factortrial.server --db factor-trial-studio.sqlite3 --port 8797

Open http://127.0.0.1:8797 on the same machine. Standard-library runtime. The seven Japanese screens take you from factor design, signed alias structure, planned run IDs, synthetic observations and corrections to exact descriptive effects, complementary design, portable release and non-destructive recovery. The original defining word remains structurally aliased with a phase shift when the two fractions are run in distinct phases. Missing/excluded records HOLD rather than impute. No actual experimental or causal recommendations.

Full bilingual documentation, primary-source comparison, sample and limitations are within the extracted source (README.md, README.ja.md, docs/architecture.md, examples/demo.md).
