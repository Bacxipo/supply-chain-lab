# Xu ly gia tri Null tuy chinh

Dung huong dan nay khi du lieu dung cac ky hieu tuy chinh thay vi `None` hoac `NaN`.

## Cau hinh gia tri can coi la khuyet thieu

```python
import pandas as pd
from pydataclean import AutoCleaner

df = pd.read_csv("customers.csv", na_values=["", "N/A", "unknown"])
clean_df = AutoCleaner().fit_transform(df)
```

Danh sach `na_values` truyen vao `read_csv` se duoc Pandas chuyen thanh gia tri null truoc khi `AutoCleaner` xu ly.

## Dam bao ky tu khong bi xu ly nham

Neu cot lien quan den ma rieng, can loai bo tu danh sach null:

```python
df = pd.read_csv(
    "customers.csv",
    na_values=["N/A", "unknown"],
    keep_default_na=False,
)
```

Sau do ap dung quy tac rieng cho cot can xu ly:

```python
df["customer_code"] = df["customer_code"].replace("", pd.NA)
```
