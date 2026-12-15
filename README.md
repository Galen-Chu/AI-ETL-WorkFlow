# 🔄 AI-ETL-WorkFlow

![CI](https://github.com/Galen-Chu/AI-ETL-WorkFlow/actions/workflows/ci.yml/badge.svg)
![ETL run](https://github.com/Galen-Chu/AI-ETL-WorkFlow/actions/workflows/etl-run.yml/badge.svg)

> Data / ETL pipeline scaffold.

---

## 🏗️ Pipeline · 管線

```
[Raw data] → Extract → Transform → Load → [Clean data / DB]
```

---

## 📁 Structure · 結構

| Path | Purpose |
|------|---------|
| `src/extract.py` | Reads raw data (CSV) into a DataFrame |
| `src/transform.py` | Cleans and normalizes the data |
| `src/load.py` | Writes the result to its destination |
| `src/pipeline.py` | Orchestrates E→T→L, CLI entrypoint |
| `data/raw/` | Input data (git-ignored, `.gitkeep` placeholder) |
| `data/processed/` | Output data (git-ignored, `.gitkeep` placeholder) |
| `tests/` | pytest test suite |
| `examples/sample_input.csv` | 範例資料（供排程執行與本地試跑） |
| `.github/workflows/ci.yml` | Lint + test pipeline（3.11/3.13/3.14 矩陣、覆蓋率與 pip-audit 閘門） |
| `.github/workflows/etl-run.yml` | 每週排程執行 ETL 本體並上傳產出 artifact |
| `.github/dependabot.yml` | Weekly dependency updates (pip / actions) |
| `ruff.toml` | Lint + format configuration |

---

## 🚀 Local Development · 本地開發

Requires Python 3.11+ (CI tests 3.11 / 3.13 / 3.14).

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows — use `source .venv/bin/activate` on macOS/Linux
pip install -r requirements-dev.txt
ruff check src tests            # lint
ruff format --check src tests   # format check（ruff format 可自動修正）
mypy src                        # 型別檢查
pytest -v --cov=src --cov-fail-under=80   # 測試 + 覆蓋率門檻
pip-audit -r requirements.txt  # 依賴漏洞掃描（OSV，含傳遞依賴）
python -m src.pipeline --source examples/sample_input.csv --dest data/processed/output.csv
```

Add `--verbose` (`-v`) to the pipeline command for debug-level logging; by default
each stage logs its row counts (extract → transform → load).

CI 門檻：覆蓋率 ≥ 80%、`pip-audit`（OSV）零漏洞；`etl-run.yml` 每週一
02:41 UTC 對 `examples/sample_input.csv` 跑完整管線並上傳產出 artifact
（也可從 Actions 手動執行）。

---

## 💾 Data Storage · 資料儲存

Raw and processed data files are intentionally excluded from git (see
`.gitignore`). Large or sensitive datasets (e.g. genomic data) should live in
external storage (S3/GCS/a database) or be version-controlled with a tool like
DVC — not committed directly to this repository.

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Galen Chu**

- GitHub: [@Galen-Chu](https://github.com/Galen-Chu)
- LinkedIn: [Galen Chu](https://www.linkedin.com/in/galen-chu-203590b5/)
