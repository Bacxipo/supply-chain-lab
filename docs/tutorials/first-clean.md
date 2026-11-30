# Lam sach DataFrame dau tien

Hoc xong tutorial nay, ban se lam sach mot DataFrame Pandas bang `AutoCleaner`.

## 1. Cai dat thu vien

```bash
python -m pip install pydataclean
```

## 2. Tao du lieu mau

```python
import pandas as pd
from pydataclean import AutoCleaner

df = pd.DataFrame({
    "name": ["Alice", "Bob", None],
    "age": [25, None, 30],
})
```

## 3. Lam sach va xem ket qua

```python
clean_df = AutoCleaner().fit_transform(df)
print(clean_df)
```

Ban da hoan thanh quy trinh co ban: tao du lieu, khoi tao cleaner, xuat DataFrame da xu ly.
