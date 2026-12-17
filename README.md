# language-demos

Tóm lược ngữ pháp và bài tập tương tác cho các ngôn ngữ đang học, giải thích bằng tiếng Việt. Mỗi bài là một trang HTML độc lập (self-contained), mở trực tiếp bằng trình duyệt.

**Trang chủ (mục lục):** [`index.html`](index.html)

## Cấu trúc

```
language-demos/
├── index.html       # Trang chủ – mục lục bài học theo ngôn ngữ
├── README.md
├── german/           # Tiếng Đức
├── ancient-greek/    # Tiếng Hy Lạp cổ
├── italian/         # Tiếng Ý
└── french/          # Tiếng Pháp
```

## Quy ước đặt tên file

- Thư mục con = mã ngôn ngữ (`german`, `ancient-greek`, `italian`, `french`; thêm thư mục mới khi có ngôn ngữ mới).
- Tên file: **kebab-case, không dấu, không khoảng trắng**, phần mở rộng `.html`.
- Tên gọi **thuật ngữ ngữ pháp bằng ngôn ngữ đích**, ngắn gọn (ví dụ: `adjektivdeklination`, `articles-partitifs`).
- Bài gắn với giáo trình có tiền tố số bài: `l11-substantivierung.html`, `l13a-oratio-recta.html`.
- Bài theo trình độ CEFR ghi sau tên: `condizionale-presente-a2.html`, `nominalisierung-c1-c2.html`.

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
| 🇩🇪 Đức | Đuôi tính từ – Adjektivdeklination | [`german/adjektivdeklination.html`](german/adjektivdeklination.html) |
| 🇩🇪 Đức | Adverbialsätze – mệnh đề trạng ngữ | [`german/adverbialsaetze.html`](german/adverbialsaetze.html) |
| 🇩🇪 Đức | Nominalisierung C1–C2 | [`german/nominalisierung-c1-c2.html`](german/nominalisierung-c1-c2.html) |
| 🇩🇪 Đức | Präteritum và Aorist | [`german/praeteritum-aorist.html`](german/praeteritum-aorist.html) |
| 🏛️ Hy Lạp cổ | Biến cách thứ ba | [`ancient-greek/deklination-3.html`](ancient-greek/deklination-3.html) |
| 🏛️ Hy Lạp cổ | Luyện dịch danh hóa (L11) | [`ancient-greek/l11-substantivierung.html`](ancient-greek/l11-substantivierung.html) |
| 🏛️ Hy Lạp cổ | Tính từ định ngữ và vị ngữ (L12) | [`ancient-greek/l12-adjektive.html`](ancient-greek/l12-adjektive.html) |
| 🏛️ Hy Lạp cổ | Luyện dịch phân từ liên kết (L12) | [`ancient-greek/l12-participium-coniunctum.html`](ancient-greek/l12-participium-coniunctum.html) |
| 🏛️ Hy Lạp cổ | Prädikativ nghĩa là gì (L12) | [`ancient-greek/l12-praedikativ.html`](ancient-greek/l12-praedikativ.html) |
| 🏛️ Hy Lạp cổ | Đối cách chỉ phương diện (L12) | [`ancient-greek/l12-akkusativ-der-beziehung.html`](ancient-greek/l12-akkusativ-der-beziehung.html) |
| 🏛️ Hy Lạp cổ | Dấu câu lời thoại (13a) | [`ancient-greek/l13a-oratio-recta.html`](ancient-greek/l13a-oratio-recta.html) |
| 🇮🇹 Ý | Condizionale presente A2 | [`italian/condizionale-presente-a2.html`](italian/condizionale-presente-a2.html) |
| 🇮🇹 Ý | La forma progressiva A2 | [`italian/forma-progressiva-a2.html`](italian/forma-progressiva-a2.html) |
| 🇫🇷 Pháp | Accord du participe passé | [`french/accord-participe-passe.html`](french/accord-participe-passe.html) |
| 🇫🇷 Pháp | Si, conditionnel et imparfait | [`french/si-conditionnel-imparfait.html`](french/si-conditionnel-imparfait.html) |
| 🇫🇷 Pháp | Du, de la, de l', des et de | [`french/articles-partitifs.html`](french/articles-partitifs.html) |

## Ghi chú

- Các trang bài học là canvas HTML độc lập (không phụ thuộc nhau), có hỗ trợ dark mode.
- Nếu bật GitHub Pages cho repo (source: branch `main`, thư mục `/`), `index.html` sẽ là trang mục lục trực tuyến.
