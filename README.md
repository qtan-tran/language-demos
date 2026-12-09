# language-demos

Tóm lược ngữ pháp và bài tập tương tác cho các ngôn ngữ đang học, giải thích bằng tiếng Việt. Mỗi bài là một trang HTML độc lập (self-contained), mở trực tiếp bằng trình duyệt.

**Trang chủ (mục lục):** [`index.html`](index.html)

## Cấu trúc

```
language-demos/
├── index.html    # Trang chủ – mục lục bài học theo ngôn ngữ
├── README.md
├── german/        # Tiếng Đức
├── greek/         # Tiếng Hy Lạp cổ
├── italian/       # Tiếng Ý
└── french/        # Tiếng Pháp
```

## Quy ước đặt tên file

- Thư mục con = mã ngôn ngữ (`german`, `greek`, `italian`, `french`; thêm thư mục mới khi có ngôn ngữ mới).
- Tên file: **kebab-case, không dấu, không khoảng trắng**, phần mở rộng `.html`.
- Bài gắn với giáo trình thì có tiền tố số bài: `l11-…`, `l12-…`.
- Bài theo trình độ CEFR thì ghi sau tên: `…-a2.html`, `…-c1-c2.html`.

## Cách thêm bài mới

1. Copy file HTML của bài vào thư mục ngôn ngữ tương ứng (đặt tên theo quy ước trên).
2. Mở [`index.html`](index.html), thêm một thẻ `<a class="card">` vào `<div class="grid">` của ngôn ngữ đó, cập nhật số bài ở thẻ `<span class="count">` ở đầu trang.

```html
<a class="card" href="german/ten-bai-moi.html">
  <span class="t">Tiêu đề bài học</span>
  <span class="d">Một câu mô tả ngắn nội dung.</span>
  <span class="meta"><span class="badge">Ngữ pháp</span><span class="open">Mở bài →</span></span>
</a>
```

Badge tùy chọn: `badge` (chung), `badge l` (Lektion), `badge lv` (trình độ CEFR).

## Danh sách bài hiện có

| Ngôn ngữ | Bài | File |
| --- | --- | --- |
| 🇩🇪 Đức | Đuôi tính từ – Adjektivdeklination | [`german/adjective-declination.html`](german/adjective-declination.html) |
| 🇩🇪 Đức | Adverbialsätze – mệnh đề trạng ngữ | [`german/adverbialsaetze.html`](german/adverbialsaetze.html) |
| 🇩🇪 Đức | Nominalisierung C1–C2 | [`german/nominalisierung-c1-c2.html`](german/nominalisierung-c1-c2.html) |
| 🏛️ Hy Lạp cổ | Biến cách thứ ba | [`greek/bien-cach-thu-ba.html`](greek/bien-cach-thu-ba.html) |
| 🏛️ Hy Lạp cổ | Luyện dịch danh hóa (L11) | [`greek/l11-luyen-dich-danh-hoa.html`](greek/l11-luyen-dich-danh-hoa.html) |
| 🏛️ Hy Lạp cổ | Tính từ định ngữ và vị ngữ (L12) | [`greek/l12-luyen-tap-tinh-tu-dinh-ngu-vi-ngu.html`](greek/l12-luyen-tap-tinh-tu-dinh-ngu-vi-ngu.html) |
| 🏛️ Hy Lạp cổ | Luyện dịch phân từ liên kết (L12) | [`greek/l12-luyen-dich-phan-tu-lien-ket.html`](greek/l12-luyen-dich-phan-tu-lien-ket.html) |
| 🏛️ Hy Lạp cổ | Prädikativ nghĩa là gì (L12) | [`greek/l12-giai-thich-praedikativ.html`](greek/l12-giai-thich-praedikativ.html) |
| 🇮🇹 Ý | Condizionale presente A2 | [`italian/condizionale-presente-a2.html`](italian/condizionale-presente-a2.html) |
| 🇫🇷 Pháp | Accord du participe passé | [`french/accord-participe-passe.html`](french/accord-participe-passe.html) |

## Ghi chú

- Các trang bài học là canvas HTML độc lập (không phụ thuộc nhau), có hỗ trợ dark mode.
- Nếu bật GitHub Pages cho repo (source: branch `main`, thư mục `/`), `index.html` sẽ là trang mục lục trực tuyến.
