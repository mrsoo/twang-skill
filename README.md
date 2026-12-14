# Twang song-writing skill · Skill soạn bài cho Twang

[English](#english) · [Tiếng Việt](#tiếng-việt)

---

## English

An AI skill that writes `.twang` song files for **Twang**, a guitar accompaniment learning app. Your AI assistant
(Claude, ChatGPT, Gemini…) can transcribe sheet music or tabs, build a song from a chord sheet, or compose a new song
with backing, a melody and lyrics. Open the result in Twang to hear the whole song backed, with a fretboard, a scrolling
tab and lyrics that follow along.

### Contents

| Folder / file | What it is |
|---|---|
| `twang-compose-en/` | **English skill** |
| `twang-compose/` | Vietnamese skill (same content) |
| `*/SKILL.md` | How to write a song: layout, solo notes, pitch to string/fret, composing rules, self-check |
| `*/reference.md` | `.twang` syntax, the full strum list and built-in phrases, generated from the app itself |
| `*/examples/` | `mua-pho-cu.twang` (original song), `fur-elise.twang` (public domain) |
| `songs/` | 130 public-domain and folk songs ready to open in Twang: `app/` (the app's sample songs), `suu-tam/` (more Vietnamese and world songs). Each file names its source in `{source}` |

Install one skill: `twang-compose-en` for English, `twang-compose` for Vietnamese.

### Install

- **Claude Code**: copy the `twang-compose-en` folder into `~/.claude/skills/`. Ask "write a twang file for …" and the skill runs.
- **Claude (claude.ai)**: zip the `twang-compose-en` folder, then upload it under Settings › Capabilities › Skills.
- **ChatGPT, Gemini and other assistants**: create a GPT / Gem / project, paste `SKILL.md` into its instructions and
  attach `reference.md` and the `examples/` files.

### Use

Give your AI any of these, together with "Write a twang file for …":

| You have | Send it as | The AI does |
|---|---|---|
| Sheet music (score) | phone photo, screenshot, scan or **PDF** (several pages are fine) | reads key, time signature, every note and chord symbol; writes backing + melody solo |
| Guitar tab | photo, PDF or copied text | converts string/fret straight to solo notes |
| Chord page (lyrics with chords) | copied text or a screenshot of the page | builds the backing by section, picks a strum; lyrics line up with the chords |
| Lyrics only | text | adds chords and backing; a melody only if you also give a sheet or tab |
| An idea | a sentence: "a slow rock song in C about rain, 2 verses + chorus" | composes chords, melody and lyrics |
| A `.twang` file with errors | the file + the error list from Twang | fixes it |

Then:

1. Copy the result, open Twang: **Songs → New song → Paste a song** (or **Open file**).
2. The preview lists any issues with line numbers. Give them back to the AI to fix, then paste again.

Tips: one clear photo per page, shot straight on, beats a blurry one. Long scores: send all pages in one message and say
which parts repeat. Tell the AI the key you want if you sing it lower or higher.

### Copyright

- The skill and the examples are free to use (MIT). The examples are an original song and a public-domain piece.
- Songs still under copyright are for your own practice only. **Do not publish their lyrics or transcribed melodies.**
  To share, share only the backing (chords, strums, sections), public-domain songs or your own songs.

### Get Twang

App Store: (link coming after release)

---

## Tiếng Việt

Bộ skill giúp trợ lý AI (Claude, ChatGPT, Gemini…) soạn file bài hát `.twang` cho **Twang**, app học đệm hát guitar:
chép từ sheet nhạc hoặc tab, dựng bài từ hợp âm có sẵn, hoặc sáng tác bài mới có đệm, giai điệu solo và lời.
Soạn xong, mở bài trong Twang để nghe app đệm cả bài, có cần đàn, băng Tab và lời chạy theo.

### Có gì trong bộ

| Thư mục / file | Nội dung |
|---|---|
| `twang-compose/` | **Skill tiếng Việt** |
| `twang-compose-en/` | Skill tiếng Anh (cùng nội dung) |
| `*/SKILL.md` | Cách soạn: bố cục bài, nốt solo, đổi cao độ sang dây/phím, luật sáng tác, tự soát |
| `*/reference.md` | Cú pháp `.twang`, đủ danh sách điệu và câu chèn có sẵn, sinh từ chính app |
| `*/examples/` | `mua-pho-cu.twang` (tự sáng tác), `fur-elise.twang` (hết bản quyền) |
| `songs/` | 130 bài dân ca và bài hết bản quyền, mở được ngay trong Twang: `app/` (các bài mẫu có trong app), `suu-tam/` (thêm bài Việt Nam và thế giới). Mỗi file ghi nguồn ở `{source}` |

Cài một skill: `twang-compose` cho tiếng Việt, `twang-compose-en` cho tiếng Anh.

### Cài đặt

- **Claude Code**: chép thư mục `twang-compose` vào `~/.claude/skills/`. Nói "soạn file twang cho bài …" là skill tự chạy.
- **Claude (claude.ai)**: nén thư mục `twang-compose` thành file `.zip`, vào Settings › Capabilities › Skills, tải lên.
- **ChatGPT, Gemini và trợ lý khác**: tạo một GPT / Gem / dự án, dán nội dung `SKILL.md` vào phần hướng dẫn, đính kèm
  `reference.md` và các file trong `examples/`.

### Dùng

Đưa cho AI một trong các thứ sau, kèm câu "Soạn file twang cho bài …":

| Bạn có | Gửi dạng | AI làm |
|---|---|---|
| Sheet nhạc (khuông nhạc) | ảnh chụp điện thoại, ảnh màn hình, bản scan hoặc **PDF** (nhiều trang cũng được) | đọc khoá, số chỉ nhịp, từng nốt và hợp âm; soạn đệm + giai điệu solo |
| Tab guitar | ảnh, PDF hoặc chữ chép | đổi dây/phím thẳng thành nốt solo |
| Trang hợp âm (lời có hợp âm) | chữ chép từ trang, hoặc ảnh chụp màn hình | dựng đệm theo từng đoạn, chọn điệu; lời khớp hợp âm |
| Chỉ có lời | chữ | đặt hợp âm và đệm; giai điệu chỉ có khi đưa thêm sheet hoặc tab |
| Một ý tưởng | một câu: "bài slow rock giọng Đô về mưa, 2 đoạn + điệp khúc" | sáng tác hợp âm, giai điệu, lời |
| File `.twang` bị lỗi | file + danh sách lỗi Twang báo | sửa lỗi |

Rồi:

1. Chép kết quả, mở Twang: **Bài hát → Bài mới → Dán bài** (hoặc **Mở file .twang**).
2. Màn xem trước báo lỗi nếu có, kèm số dòng. Đưa lỗi lại cho AI sửa, rồi dán lại.

Mẹo: mỗi trang một ảnh rõ, chụp thẳng, hơn ảnh mờ. Sheet dài thì gửi đủ các trang trong một tin, nói rõ đoạn nào lặp.
Muốn hát thấp/cao hơn thì nói luôn giọng muốn soạn.

### Bản quyền

- Skill và bài mẫu: dùng tự do (giấy phép MIT). Bài mẫu là bài tự sáng tác và bài đã hết bảo hộ.
- Bài còn bảo hộ: chỉ soạn để tự tập. **Không đăng công khai lời hoặc giai điệu chép từ bài còn bảo hộ.**
  Muốn chia sẻ thì chỉ chia sẻ phần đệm (hợp âm, điệu, chia đoạn), hoặc bài đã hết bảo hộ, bài tự sáng tác.

### Tải Twang

App Store: (link sau khi phát hành)
