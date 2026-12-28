# FactorTrialStudio

Development preview v0.1.0. Local workbench for synthetic two-level factorial design, exact signed alias/contrast inspection, frozen execution orders, reasoned measurement correction, complementary fraction and immutable evidence packets.

[日本語](README.ja.md) · [Source ZIP](FactorTrialStudio-v0.1.0.zip) · [SHA-256](SHA256SUMS) · [MIT](LICENSE)

## Preview status
Local 23 tests passed, including independent enumeration of 172 complete/fractional design profiles and 100 independently calculated exact response profiles, real loopback HTTP, SQLite, CLI and syntax. Actual official Chromium is pending: the cloud has Playwright but no executable. The standard public GitHub-hosted CI verifies the exact source ZIP and executes the real acceptance script. No formal release, physical-device, full accessibility, statistical inference, real experiment or market validation is claimed.

## Run
Download the ZIP, SHA256SUMS and verify_bundle.py to one directory. With Python 3.10+:

    python verify_bundle.py FactorTrialStudio-v0.1.0.zip SHA256SUMS --self-test --extract unpacked
    cd unpacked/FactorTrialStudio
    python tools/package.py --verify
    python -m factortrial.server --db factor-trial-studio.sqlite3 --port 8797

Open http://127.0.0.1:8797 on the same machine. Standard-library runtime. The seven Japanese screens take you from factor design, signed alias structure, planned run IDs, synthetic observations and corrections to exact descriptive effects, complementary design, portable release and non-destructive recovery. The original defining word remains structurally aliased with a phase shift when the two fractions are run in distinct phases. Missing/excluded records HOLD rather than impute. No actual experimental or causal recommendations.

Full bilingual documentation, primary-source comparison, sample and limitations are within the extracted source (README.md, README.ja.md, docs/architecture.md, examples/demo.md).
