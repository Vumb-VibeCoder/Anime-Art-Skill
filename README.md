# Anime & Manga Art Direction Skill (Anti-AI-Look)

Bộ **Agent Skill** chuẩn `SKILL.md` giúp AI khi viết prompt, tạo ảnh anime/manga hoặc dựng trang truyện tranh tránh các lỗi đặc trưng khiến tranh trông "giả tạo / rất AI" thay vì như họa sĩ thật vẽ.

## Giải quyết những lỗi nào?

1. **Nét vẽ & bề mặt quá sạch / bóng nhựa:** Bổ sung biến thiên độ dày–mỏng nét mực (G-pen/maru-pen), giữ nét sống tự nhiên, loại bỏ hiệu ứng da/áo bóng loáng kiểu airbrush.
2. **Lạm dụng chấm đen (screentone) & đổ bóng vô lý:** Dùng screentone có phân cấp sáng–tối rõ ràng, tránh mảng xám đục và khóa cố định 1 nguồn sáng.
3. **Mắt vô hồn & chi tiết tan chảy:** Đồng bộ điểm sáng mắt (catchlight), hướng nhìn, biểu cảm theo tình huống, giản lược phụ kiện dễ lỗi.
4. **Tranh tĩnh thay vì khung truyện:** Bắt buộc mỗi khung có hành động đang diễn ra (verb), góc máy rõ ràng, chừa khoảng trống cho thoại.
5. **Trôi nhân vật & lệch bối cảnh giữa các khung:** Áp dụng **Scene Anchor Block** (khóa nhân vật, khóa phong cách, khóa sơ đồ phòng & tầm mắt).

## Cấu trúc thư mục

```text
anime-manga-art-direction/
├── README.md
└── skills/
    └── anime-manga-art-direction/
        ├── SKILL.md
        └── references/
            ├── prompt-modifiers.md   # Bộ từ khóa positive / negative chống "chất AI"
            └── qa-checklist.md       # Checklist kiểm tra & sửa lỗi sau khi sinh ảnh
```

## Cách cài đặt & sử dụng

### 1. Cài từ GitHub (sau khi push lên repo của bạn)
```bash
npx skills add <username>/<repo-name>
```

### 2. Dùng trực tiếp trong dự án (Antigravity / Claude Code / Codex / Cursor)
Copy thư mục `skills/anime-manga-art-direction` vào thư mục skills của dự án:
- Antigravity: `.agents/skills/anime-manga-art-direction/`
- Claude Code: `.claude/skills/anime-manga-art-direction/`

### 3. Push lên GitHub
```bash
git init
git add .
git commit -m "Add anime-manga-art-direction skill"
git branch -M main
git remote add origin https://github.com/<username>/<repo-name>.git
git push -u origin main
```
