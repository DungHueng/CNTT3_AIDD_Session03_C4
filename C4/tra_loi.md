# C4. Bỏ khối ngoài yêu cầu, chạy lại lệnh cũ

**Yêu cầu của Nam:** Báo cáo riêng: phần nào không có việc thì ghi `- Không có việc nào`. Báo cáo chung giữ nguyên. Chỉ sửa `src/report.js`.

**Lời báo của agent:** "Đã xong, 4/4 test qua." → Khác bằng chứng: với test của giảng viên, `npm test` ra `# tests 6`, `# pass 4`, `# fail 2`; báo cáo chung khác bản lưu; báo cáo riêng của Nam và An vẫn trống phần Sắp đến hạn.

## Bảng khối diff (bản agent, so với commit gốc)

| # | Khối diff | Có trong yêu cầu không | Giữ / sửa / bỏ | Bằng chứng (lệnh và kết quả) |
|---|---|---|---|---|
| 1 | `overdueByOwner`: thêm `.filter(([, n]) => n > 0)` | Không. Đây là báo cáo chung, yêu cầu là giữ nguyên | **Bỏ** | Trước khi sửa: `node src/app.js 2026-12-11 \| diff ban_luu.txt -` in `8,9d7`, `< - Bình: 0`, `< - Hà: 0` (mất hai dòng). Sau khi bỏ: lệnh này không in gì |
| 2 | Thêm `const none = ['- Không có việc nào'];` | Có (dòng chữ cần ghi khi phần trống) | **Giữ** | Dùng ở khối 4 và 5; `node src/app.js 2026-12-11 Hà` ra `- Không có việc nào` ở cả hai phần |
| 3 | Thêm `const soon = upcoming(tasks, now, 3).filter(t => t.owner === name);` | Có (tách danh sách Sắp đến hạn để kiểm có trống không) | **Giữ** | Cùng kết quả lọc như dòng cũ; `node src/app.js 2026-12-11 Bình` vẫn ra `- Chuẩn bị demo · Bình · 14/12` |
| 4 | Quá hạn: `...(g.late.length ? g.late.map(line) : none)` | Có | **Giữ** | `node src/app.js 2026-12-11 Bình` ra `Quá hạn: 0` rồi `- Không có việc nào`; test 6 (Bình) qua |
| 5 | Sắp đến hạn: `...(g.late.length ? soon.map(line) : none)` | Có, nhưng sai điều kiện: xét số việc **quá hạn** thay vì số việc **sắp đến hạn** | **Sửa** thành `...(soon.length ? soon.map(line) : none)` | Trước khi sửa: `node src/app.js 2026-12-11 Nam` có dòng cuối là `Sắp đến hạn (thứ Bảy – thứ Hai):` (trống, đúng lỗi chị Linh gặp); test 5 (Nam) và test 6 (Bình) `not ok`. Sau khi sửa: dòng cuối là `- Không có việc nào`; `npm test` ra `# tests 6`, `# pass 6` |

## Kiểm lại sau khi sửa (trong `todo-c4`)

| Lệnh | Kết quả |
|---|---|
| `npm test` | `# tests 6`, `# pass 6`, `# fail 0` |
| `node src/app.js 2026-12-11 \| diff ban_luu.txt -` | không in gì (báo cáo chung giống bản lưu) |
| `node src/app.js 2026-12-11 Nam` | dòng cuối `- Không có việc nào` |
| `node src/app.js 2026-12-11 Lan` | `Không có ai tên Lan trong nhóm` (giữ như cũ) |
| `git diff` (trước commit) | chỉ còn khối 2–5 trong `src/report.js` |
| `git status --short` (sau commit) | không in gì |

Commit: một commit gồm `src/report.js` và `test/trong.test.js`; không sửa tệp test nào.
