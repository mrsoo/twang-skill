---
name: twang-compose
description: Soạn file bài hát `.twang` cho app Twang (đệm guitar + giai điệu solo + lời): chép từ sheet nhạc/tab, dựng từ bài có hợp âm sẵn, hoặc sáng tác theo yêu cầu. Dùng khi người dùng gửi sheet/tab/ảnh bản nhạc, nhờ "soạn file twang", "chép bài này cho Twang", "sáng tác một bài…", hoặc cần sửa một file .twang.
---

# Soạn file `.twang` cho app Twang

File `.twang` là bài hát người dùng mở trong app Twang (tab **Bài hát → Bài mới → Dán bài** hoặc **Mở file**).
App đệm theo điệu từng đoạn, phát nốt solo, hiện băng Tab, cần đàn và lời chạy theo để người học đàn theo.
**Twang là app học đàn**: bài soạn ra phải đàn được thật trên guitar và dễ đọc.

## 0. Tra cú pháp và danh sách điệu

Đọc `reference.md` (cùng thư mục với file này; bản tiếng Anh `reference-en.md`). File đó sinh từ chính app, gồm cú pháp,
**danh sách điệu** (tên, id, nhịp, BPM) và **câu chèn có sẵn** (id, hợp âm từng ô).
Không đoán tên điệu hay id câu chèn: chỉ dùng tên/id có trong `reference.md`. Tên sai thì app chọn điệu gần nhất và báo lỗi.

## 1. Xác định kiểu yêu cầu

| Kiểu | Đầu vào | Việc chính |
|---|---|---|
| Sheet | ảnh/PDF khuông nhạc, tab | đọc khoá, dấu hoá, số chỉ nhịp, từng nốt + trường độ, hợp âm ghi trên khuông; chuyển sang dây/phím |
| Bài có sẵn | tên bài, trang hợp âm, lời | dựng đệm theo hợp âm + điệu; **giai điệu chỉ khi có nguồn** (sheet/tab), không bịa giai điệu của bài người khác |
| Sáng tác | thể loại, tâm trạng, tông, tempo, độ dài, chủ đề lời | tự soạn vòng hợp âm, điệu, giai điệu solo, dạo, kết, lời (nếu cần) |

Hỏi lại chỉ khi thiếu thứ không tự quyết được (vd bài có sẵn cần giai điệu mà không có nguồn). Điệu của bài có sẵn:
xem trang hợp âm (thường ghi "Điệu: …"); không biết thì nói rõ là đoán.

## 2. Bố cục bài

- Đầu file: `{twang: 1}` `{title}` `{artist}` `{source}` `{key}` `{tempo}`; một người đàn cả đệm lẫn giai điệu: `{one guitar: yes}`.
- Mỗi đoạn: `{section: <tên> | name: <tên hiện> | pattern: <điệu> | bass: tắt|cuối vòng|mọi chỗ}`.
  Tên "Dạo" = đoạn dạo, "Kết" = đoạn kết, thân bài là A, B, C…; biến thể A′, A″.
- Đoạn lặp y nguyên thì dùng `{form: Dạo, A x2, B, A, Kết}`; khác một chút (vd ô cuối khác) thì tách A′.
- `[hợp âm]` mở **một ô nhịp**; `[Am*2]` giữ 2 ô; `[Am E7]` hai hợp âm một ô (chia đôi ô); `[-]` ô không đánh.
- Lời: mỗi **dòng lời là một câu** (app hiện karaoke theo câu). Chữ lấy đà trước hợp âm đầu dòng thuộc cuối ô trước.
- Nhịp app có: 4/4, 3/4, 2/4, 6/8, 12/8. Nhịp khác: ghép ô (3/8 → hai ô thành một ô 6/8; 2/2 → 4/4).

## 3. Nốt solo `{lead: bước:dây:phím[h|p|s] …}`

Ghi ngay sau `[hợp âm]` của ô; bước tính từ đầu ô đó, **được tràn sang ô sau** (bước ≥ số bước một ô).

| Nhịp | Bước/ô | Phách ở bước | 1 bước = |
|---|---|---|---|
| 4/4 | 16 | 0, 4, 8, 12 | móc kép |
| 3/4 | 12 | 0, 4, 8 | móc kép |
| 2/4 | 8 | 0, 4 | móc kép |
| 6/8 | 12 | 0, 6 | móc kép (móc đơn = 2) |
| 12/8 | 12 | 0, 3, 6, 9 | móc đơn chùm ba |

Trường độ 4/4: tròn 16, trắng 8, đen 4, móc đơn 2, móc kép 1, đen chấm 6, móc đơn chấm 3.
Nốt kêu tới nốt kế **trên cùng dây**; dây cao (1-2-3) bị chặn khi sang nốt khác, **dây trầm 6-5-4 ngân** tới khi gảy lại.
`h` luyến lên, `p` luyến xuống (cùng dây nốt trước), `s` vuốt. Cùng bước nhiều dây = nốt đôi/hợp âm;
**cùng bước cùng dây chỉ một nốt**. Phím 0–15.

Đệm của app vẫn chơi, nhỏ lại ở đoạn có solo. `{one guitar: yes}`: đệm dùng thế bấm tay giữ được cùng giai điệu và chừa
các dây giai điệu dùng trong ô; ô dùng đủ 6 dây thì đệm tự im. Câu chèn có sẵn `{insert: id}` dùng cùng lúc được.

### Đổi cao độ → dây/phím (lên dây chuẩn)

Dây buông (MIDI): 6 = E2 (40), 5 = A2 (45), 4 = D3 (50), 3 = G3 (55), 2 = B3 (59), 1 = E4 (64). Phím = MIDI − dây buông.
- **Guitar kêu thấp hơn nốt viết một quãng tám**: chép giai điệu từ sheet piano/khoá Sol thì đọc như sheet guitar
  (nốt viết E5 = dây 1 buông). Bass khoá Fa: giữ cao độ thật nếu ≥ E2, thấp hơn thì nâng một quãng tám.
- Thế đầu cần (phím 0–4) trước; giai điệu cao hơn thì lên thế 5 (phím 5–8) hoặc thế 7.
- Một câu nằm gọn trong một thế (không nhảy quá 4–5 phím); hai nốt liền nhau ưu tiên dây kề nhau.

Bảng nhanh thế đầu cần (cao độ thật): dây 1: E F F♯ G G♯ (0–4) · dây 2: B C C♯ D D♯ · dây 3: G G♯ A A♯ B ·
dây 4: D D♯ E F F♯ · dây 5: A A♯ B C C♯ · dây 6: E F F♯ G G♯.

## 4. Sáng tác: luật thực dụng

- **Thể loại Việt** (chọn điệu trong `reference.md`):
  - Bolero: giọng thứ (Am, Em, Dm), 60–75 BPM, Bolero quạt (lời) / Bolero rải (dạo); vòng Am–Dm–E7–Am, chạy bass E7→Am.
  - Ballad/Pop: giọng trưởng (C, G), 70–90 BPM; vòng C–G–Am–F, C–Am–F–G.
  - Slow rock: 12/8, 54–66 BPM; vòng C–Am–F–G hoặc Am–Em–F–E7.
  - Valse/Boston: 3/4; Rumba/Bossa: 4/4.
- Cấu trúc thường: Dạo 2–4 ô → A (8 ô) → B/điệp khúc (8 ô) → A → Kết 2 ô.
- Giai điệu: phách mạnh rơi vào nốt của hợp âm (gốc, ba, năm); nốt lướt ở phách yếu; câu 2 hoặc 4 ô, câu hỏi – câu đáp;
  kết câu về nốt chủ. Giọng thứ dùng thứ hoà âm (G♯ trước A) ở chỗ E7→Am.
- Lời tự sáng tác: có vần, khớp số chữ với nhịp (4/4 khoảng 6–8 chữ một ô).

## 5. Tự soát trước khi giao

- Mọi tên điệu, id câu chèn có trong `reference.md`; hợp âm thuộc loại app hỗ trợ (không dùng bass đảo C/G).
- Nốt: không cùng bước cùng dây; phím ≤ 15; câu trong một thế bấm; phách mạnh là nốt hợp âm.
- Tổng trường độ mỗi ô đúng nhịp (bước cuối của ô < số bước/ô, trừ khi cố ý tràn).
- Câu chèn: hợp âm các ô câu đi qua khớp đúng hợp âm của câu.
- Hợp âm từng ô khớp nguồn (sheet/trang hợp âm).

Người dùng kiểm tra lần cuối bằng app: **Bài hát → Bài mới → Dán bài** (dán nội dung) hoặc **Mở file .twang**.
Màn xem trước liệt kê từng lỗi kèm số dòng; sửa đúng dòng đó rồi dán lại. Không nghe được tiếng thì nói rõ là bài
chưa qua tai người, nhờ người dùng phát thử trong app và góp ý.

## 6. Giao bài

- Giao nội dung trong một khối code (người dùng chép rồi Dán bài), hoặc file `.twang` nếu công cụ cho tạo file.
- Ghi `{source}` trung thực: "Tự sáng tác", "Chép từ sheet …", "Hợp âm theo …".
- **Bản quyền**: bài còn bảo hộ chỉ soạn để người dùng tự tập. Không khuyến khích đăng công khai lời hoặc giai điệu chép
  từ bài còn bảo hộ; muốn chia sẻ thì chỉ chia sẻ phần đệm (hợp âm, điệu, chia đoạn) hoặc bài đã hết bảo hộ, bài tự sáng tác.
- Thiếu tính năng (nhịp app chưa có, kỹ thuật chưa ghi được): làm gần đúng, ghi rõ chỗ đã chỉnh.

## Mẫu tham khảo

Thư mục `examples/` cùng bộ skill: `mua-pho-cu.twang` (đệm bolero + câu chèn có sẵn, tự sáng tác),
`fur-elise.twang` (chép sheet piano cho guitar, cả bass rải, 3/8 → 6/8, `{one guitar: yes}`, hết bản quyền).
