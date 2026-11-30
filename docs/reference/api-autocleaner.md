# AutoCleaner API Reference

## Lop `AutoCleaner`

```python
class AutoCleaner:
    def fit_transform(self, df):
        ...
```

### `fit_transform`

Lam sach mot DataFrame Pandas va tra ve DataFrame moi.

| Ten tham so | Kieu | Bat buoc | Mo ta |
| --- | --- | :---: | --- |
| `df` | `pandas.DataFrame` | Co | Du lieu dau vao can lam sach |

| Gia tri tra ve | Kieu | Mo ta |
| --- | --- | --- |
| Ket qua | `pandas.DataFrame` | Ban sao da xu ly gia tri khuyet thieu va chuan hoa du lieu |

### Ngoai le

| Ngoai le | Khi nao xay ra |
| --- | --- |
| `TypeError` | Dau vao khong phai DataFrame hoac tham so khong hop le |
| `ValueError` | Du lieu khong co cot hoac khong the ap dung thao tac lam sach |
