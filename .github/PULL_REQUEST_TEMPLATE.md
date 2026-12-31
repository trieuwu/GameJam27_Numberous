## Mô tả thay đổi (Team Numberous — What & Why)
- 

## Loại thay đổi
- [ ] `feat` — Tính năng gameplay / hệ thống mới
- [ ] `fix` — Sửa lỗi
- [ ] `art` — Model `.glb`, texture, animation, UI art
- [ ] `shader` — Shader, VFX, lighting, compositor
- [ ] `scene` — Level / entity / UI scene
- [ ] `audio` — SFX, nhạc nền, audio rig
- [ ] `docs` / `chore` — Tài liệu / cấu hình repo

## Checklist trước khi Merge (Bắt buộc)
- [ ] Đã `git fetch origin` và sync mới nhất với nhánh đích (`main` / `dev`).
- [ ] Đã mở project trong **Godot 4** (đúng phiên bản khóa của team) và chạy thử **không có lỗi đỏ (Errors)**.
- [ ] Không commit thư mục `.godot/`, `export_presets.cfg`, file `.blend`/`.psd`, hay file nhạy cảm/cá nhân.
- [ ] Các asset/script/scene mới đã đi kèm đầy đủ file `.uid` / `.import`.
- [ ] Không chỉnh sửa chồng chéo lên scene chính của người khác (đã tách sub-scene).
- [ ] *(Nếu là Art `.glb`)* Đã `Apply All Transforms`, đúng tỉ lệ 1m, đúng hướng `+Y` Blender → `-Z` Godot, đúng suffix `-col` / `-loop`.

## Ảnh / Video minh họa (Nếu thay đổi Visual / Gameplay)
<!-- Dán screenshot từ phím F9 hoặc clip ngắn nếu có -->
