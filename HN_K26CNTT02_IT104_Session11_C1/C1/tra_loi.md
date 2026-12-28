# Trả lời bài C1. Thẻ viewport và ảnh của xưởng gốm

## 1. Vì sao điện thoại thấy cả trang bị thu nhỏ?

Trang chưa có thẻ viewport. Trình duyệt trên điện thoại dựng trang ở bề rộng mặc định khoảng 980 px rồi thu nhỏ cho vừa màn hình, nên chữ li ti.

Cách sửa, thêm vào `head` của `index.html`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 2. Vì sao phải kéo ngang mới xem hết ảnh biểu ngữ?

Ảnh biểu ngữ rộng 1200 px và CSS chưa giới hạn bề rộng ảnh, nên ảnh rộng hơn hộp chứa.

Cách sửa, thêm vào `css/style.css`:

```css
img {
  max-width: 100%;
  height: auto;
}
```

- `max-width: 100%`: ảnh không rộng hơn hộp chứa; ảnh nhỏ hơn hộp vẫn giữ cỡ gốc.
- `height: auto`: chiều cao co theo bề rộng nên ảnh giữ đúng tỷ lệ.

## 3. Vì sao đoạn chữ dưới ảnh bình gốm bị nhảy xuống khi ảnh tải xong?

Thẻ `img` của ảnh bình gốm thiếu `width` và `height`, nên trước khi tải xong trình duyệt không biết cần chừa bao nhiêu chỗ.

Cách sửa:

```html
<img src="images/binh-gom.png" alt="Bình gốm men nâu dáng tròn, cổ ngắn" width="600" height="600">
```

## 4. Kết quả kiểm tra

- `python kiem_tra.py`: đạt 30/30 mục.
- Kích thước ảnh đo được:

| Bề rộng màn hình | Ảnh biểu ngữ (px) | Ảnh bình gốm (px) | Cuộn ngang |
|---|---|---|---|
| 390 | 358.8 x 119.6 | 358.8 x 358.8 | Không |
| 768 | 706.5 x 235.5 | 600 x 600 | Không |
| 1024 | 942.1 x 314 | 600 x 600 | Không |
| 1280 | 1177.6 x 392.5 | 600 x 600 | Không |
