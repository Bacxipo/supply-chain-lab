# Contributing

Cam on ban da dong gop cho PyDataClean.

## Thiet lap moi truong

```bash
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install pytest mkdocs-material
```

## Quy trinh phat trien

1. Tao nhanh feature tu `main`.
2. Viet ma va bo sung test cho hanh vi moi.
1. Cap nhat tai lieu va `CHANGELOG.md` neu API hoac hanh vi thay doi.
1. Chay kiem tra:

```bash
pytest
mkdocs build --strict
```

1. Mo Pull Request va mo ta thay doi, ly do va cach kiem thu.

## Quy uoc commit

Dung Conventional Commits:

- `feat:` them tinh nang moi.
- `fix:` sua loi.
- `docs:` thay doi tai lieu.
- `test:` them hoac sua test.
- `chore:` cong viec bao tri.

Vi du:

```text
feat: add IQR outlier detection
docs: update AutoCleaner tutorial
```
