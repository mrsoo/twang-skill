# Skill soạn bài cho Twang · Twang song-writing skill

Bộ skill giúp trợ lý AI (Claude, ChatGPT, Gemini…) soạn file bài hát `.twang` cho app **Twang**, app học đệm hát guitar:
chép từ sheet nhạc hoặc tab, dựng bài từ hợp âm có sẵn, hoặc sáng tác bài mới có đệm, giai điệu solo và lời.
Soạn xong, mở bài trong Twang để nghe app đệm cả bài, có cần đàn, băng Tab và lời chạy theo.

*An AI skill that writes `.twang` song files for Twang, a guitar accompaniment learning app: transcribe sheet music or
tabs, build a song from a chord sheet, or compose a new one with backing, a melody and lyrics. Open the result in Twang
to hear it backed, with a fretboard, a scrolling tab and lyrics.*

## Có gì trong bộ · Contents

| File | Nội dung |
|---|---|
| `twang-compose/SKILL.md` | Cách soạn: bố cục bài, nốt solo, đổi cao độ sang dây/phím, luật sáng tác, tự soát |
| `twang-compose/reference.md` | Cú pháp `.twang`, danh sách điệu và câu chèn có sẵn (tiếng Việt), sinh từ chính app |
| `twang-compose/reference-en.md` | Bản tiếng Anh của `reference.md` |
| `twang-compose/examples/` | Bài mẫu: `mua-pho-cu.twang` (tự sáng tác), `fur-elise.twang` (hết bản quyền) |

## Cài đặt · Install

- **Claude Code**: chép thư mục `twang-compose` vào `~/.claude/skills/`. Nói "soạn file twang cho bài …" là skill tự chạy.
- **Claude (claude.ai)**: nén thư mục `twang-compose` thành file `.zip`, vào Settings › Capabilities › Skills, tải lên.
- **ChatGPT, Gemini và trợ lý khác**: tạo một GPT / Gem / dự án, dán nội dung `SKILL.md` vào phần hướng dẫn và đính kèm
  `reference.md` (hoặc `reference-en.md`) cùng thư mục `examples/`.

## Dùng · Use

1. Nhờ AI: "Soạn file twang cho bài …", kèm ảnh sheet, tab hoặc trang hợp âm; hoặc "Sáng tác một bài bolero giọng Am…".
2. Chép kết quả, mở Twang: **Bài hát → Bài mới → Dán bài** (hoặc **Mở file .twang**).
3. Màn xem trước báo lỗi nếu có, kèm số dòng. Đưa lỗi lại cho AI sửa, rồi dán lại.

## Bản quyền · Copyright

- Skill và bài mẫu: dùng tự do. Bài mẫu là bài tự sáng tác và bài đã hết bảo hộ.
- Bài còn bảo hộ: chỉ soạn để tự tập. **Không đăng công khai lời hoặc giai điệu chép từ bài còn bảo hộ.**
  Muốn chia sẻ thì chỉ chia sẻ phần đệm (hợp âm, điệu, chia đoạn), hoặc bài đã hết bảo hộ, bài tự sáng tác.

*Songs still under copyright are for your own practice only. Do not publish their lyrics or melodies.*

## Tải Twang · Get Twang

App Store: (link sau khi phát hành)
