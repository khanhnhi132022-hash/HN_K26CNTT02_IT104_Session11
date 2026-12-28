# Trả lời bài C2. Khung trang co giãn của trạm xe đạp thuê

## 1. Vì sao điện thoại phải kéo ngang?

Khung `.page` có bề rộng cố định `960px`, rộng hơn màn hình điện thoại (390 px). Khi chưa sửa, trang rộng 996 px ở màn hình 390 px.

```css
.page {
  width: 92%;
  margin: 0 auto;
}
```

`92%` tính theo bề rộng của hộp chứa nên khung co theo màn hình. `margin: 0 auto` đưa khung vào giữa.

## 2. Vì sao thẻ cung đường vượt mép phải?

`.route-card` có `width: 100%`, nhưng theo mặc định (`content-box`) vùng đệm và viền được cộng thêm ngoài 100% đó: mỗi bên đệm 16 px và viền 2 px, tổng cộng dư 36 px.

```css
.route-card {
  box-sizing: border-box;
  width: 100%;
}
```

`border-box` tính cả vùng đệm và viền vào bề rộng đã khai báo.

## 3. Vì sao khối giá thuê lệch sang phải?

`.side-note` có bề rộng cố định `480px`, lớn hơn khung trang trên điện thoại (358.8 px).

```css
.side-note {
  box-sizing: border-box;
  width: 50%;
}
```

Cần thêm `border-box`, nếu không vùng đệm 24 px và viền trái 4 px làm khối rộng hơn một nửa khung.

## 4. Kết quả kiểm tra

- `python kiem_tra.py`: đạt 30/30 mục.
- Kích thước đo được, không dùng truy vấn phương tiện:

| Màn hình (px) | `.page` (px) | `.route-card` (px) | `.side-note` (px) | Cuộn ngang |
|---|---|---|---|---|
| 390 | 358.8 | 358.8 | 179.4 | Không |
| 768 | 706.5 | 706.5 | 353.3 | Không |
| 1024 | 942.1 | 942.1 | 471 | Không |
| 1280 | 1177.6 | 1177.6 | 588.8 | Không |
