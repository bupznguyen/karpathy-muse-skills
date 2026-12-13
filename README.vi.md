# Bộ Nguyên Tắc Lập Trình Phong Cách Karpathy cho Muse

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Muse Skill](https://img.shields.io/badge/Muse-Skill_Ready-10b981.svg)](./skills/karpathy-muse/SKILL.md)
[![Muse Rules](https://img.shields.io/badge/Muse-MUSE.md-4285f4.svg)](./MUSE.md)

Kỷ luật kỹ thuật phong cách Karpathy cho **Muse**, trợ lý AI cá nhân: bộ quy tắc `MUSE.md` thả thẳng vào dự án và **Agent Skill** cho Muse (`skills/karpathy-muse/SKILL.md`), dùng khi viết code, review code, gỡ lỗi, refactor, dựng tự động hoá, điều phối subagent và chạy việc theo lịch. Chuyển thể từ [nhận định của Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876) về các lỗi kinh điển khi LLM viết code, repo gốc [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) và bản cho Gemini/Antigravity [bupznguyen/karpathy-gemini-skills](https://github.com/bupznguyen/karpathy-gemini-skills).

[English](./README.md) | **Tiếng Việt**

---

## Vì sao cần bản riêng cho Muse?

Repo gốc có cấu hình cho Claude Code (`CLAUDE.md`) và Cursor (`.cursor/rules/`), bản Gemini dành cho Gemini CLI và Antigravity IDE. Muse là một kiểu agent khác: có bộ nhớ dài hạn, custom skill, subagent, trình duyệt thật, connector và việc chạy theo lịch khi người dùng không có mặt. Ngoài 4 lỗi kinh điển của LLM (ngầm suy đoán, viết thừa phức tạp, sửa lan ngoài phạm vi, báo xong khi chưa kiểm chứng), Muse còn có các lỗi riêng cần kỷ luật:

1. **Nhớ mà không kiểm chứng:** hành động dựa trên bản tóm tắt hoặc trí nhớ mơ hồ thay vì tìm trong bộ nhớ và đọc file, skill, tài liệu connector thật trước.
2. **Báo xong chưa kiểm chứng:** nói "đã deploy", "đã đăng", "đã sửa" chỉ từ phản hồi thành công mà chưa kiểm tra kết quả thật trên live.
3. **Phình ngữ cảnh và giao việc mỏng:** đổ nguyên file và log thô vào phiên chính, hoặc giao subagent một bản brief quá mỏng để làm đúng.
4. **Trôi trạng thái bền:** sửa việc theo lịch, bộ nhớ hay nội dung đã đăng vượt quá phần người dùng duyệt, không đọc lại để xác nhận.

Repo này chuyển thể các nguyên tắc Karpathy thành **5 quy tắc đặc chế cho Muse**:

| # | Nguyên tắc | Khắc phục lỗi gì |
|---|---|---|
| **1** | **Grounded Reasoning Before Coding** | Suy đoán nội dung chưa đọc, giấu điểm mơ hồ, làm theo tóm tắt thay vì nguồn gốc |
| **2** | **Simplicity First** | Viết trừu tượng cồng kềnh, thêm cờ/tính năng/tự động hoá không được hỏi |
| **3** | **Surgical Changes** | Sửa lan sang mã xung quanh, tự ý sửa việc theo lịch và bộ nhớ ngoài phạm vi duyệt |
| **4** | **Evidence-First Goal-Driven Execution** | Báo "đã sửa" hay "đã deploy" khi chưa tái hiện lỗi, chưa test, chưa kiểm tra live |
| **5** | **Context & Tool Hygiene** | Đổ nguyên file lớn vào context, brief subagent mỏng, rò rỉ bí mật, vòng chạy theo lịch gây ồn |

Xem ví dụ Trước / Sau chi tiết tại **[EXAMPLES.md](./EXAMPLES.md)**.

---

## Cài đặt nhanh

### Cách 1: Cài làm Muse Skill (Khuyên dùng)

Cài skill vào thư mục custom skills của Muse để Muse tự tìm thấy khi làm việc viết code, review, gỡ lỗi và tự động hoá:

```bash
mkdir -p ~/workspace/custom-skills/karpathy-muse
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-muse-skills/main/skills/karpathy-muse/SKILL.md \
  -o ~/workspace/custom-skills/karpathy-muse/SKILL.md
```

Sau đó nhờ Muse xác nhận skill đã tìm thấy được, ví dụ: *"Tìm trong skill của em karpathy rồi áp dụng cho lần refactor này."*

### Cách 2: Dùng `MUSE.md` theo từng dự án

Thả bộ quy tắc vào dự án, hoặc gộp vào chỉ dẫn thường trực của Muse (`AGENTS.md`):

```bash
curl -fsSL https://raw.githubusercontent.com/bupznguyen/karpathy-muse-skills/main/MUSE.md -o MUSE.md
```

### Cách 3: Nhúng nhanh (~160 token) vào API cho chế độ Review Code

Copy đoạn rút gọn ở mục **Option C** trong [README.md](./README.md) và nối vào `system` prompt khi gọi API review code/kiến trúc (không cần bật khi chấm ảnh Vision để tiết kiệm token).

---

## Cấu trúc repo

```text
karpathy-muse-skills/
├── MUSE.md                          # Quy tắc thả vào dự án hoặc chỉ dẫn thường trực của Muse
├── skills/
│   └── karpathy-muse/
│       └── SKILL.md                   # Gói Agent Skill cho Muse
├── EXAMPLES.md                        # Ví dụ Trước/Sau cho cả 5 nguyên tắc
├── README.md                          # Tài liệu tiếng Anh
├── README.vi.md                       # Tài liệu tiếng Việt
└── LICENSE                            # Giấy phép MIT
```

---

## Dấu hiệu cho thấy bộ quy tắc đang phát huy tác dụng

- **Diff nhỏ và sạch hơn:** mỗi dòng thay đổi đều truy được về yêu cầu, không sửa định dạng lan man.
- **Kiểm chứng nguồn trước khi viết code:** bộ nhớ, file thật và skill sẵn có được kiểm tra trước khi dựng mới.
- **Không còn "tin em, xong rồi":** mỗi lần sửa, deploy hay đăng bài đều kèm lệnh hoặc kiểm tra live chứng minh.
- **Phiên dài vẫn sắc:** đọc có mục tiêu, brief subagent tự chứa đủ thông tin, vòng chạy theo lịch lặng khi không có gì mới.

---

## Đánh đổi

Bộ quy tắc ưu tiên **chính xác và kiểm chứng được hơn tốc độ thô**. Với sửa một dòng hay lỗi chính tả hiển nhiên, cứ dùng phán đoán: không phải thay đổi nào cũng cần vòng kiểm chứng trang trọng.

---

## Ghi công & Giấy phép

- Lấy cảm hứng từ [Andrej Karpathy](https://x.com/karpathy/status/2015883857489522876).
- Chuyển thể từ [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) theo giấy phép **MIT**.
- Bản cho Gemini CLI và Antigravity: [bupznguyen/karpathy-gemini-skills](https://github.com/bupznguyen/karpathy-gemini-skills).
- Bản cho Muse bảo trì tại [bupznguyen/karpathy-muse-skills](https://github.com/bupznguyen/karpathy-muse-skills).

Phát hành theo [Giấy phép MIT](./LICENSE).

**Từ khoá:** Muse, Muse skill, agent skills, Karpathy, Andrej Karpathy, AI coding, LLM coding guidelines, coding agent, prompt engineering, code review.
