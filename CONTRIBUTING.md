# Quy Định Làm Việc Với Repo (CONTRIBUTING) — Team Numberous

Tài liệu này là sổ tay quy trình cho **Team Numberous** (**7 thành viên: 4 Dev + 3 Art**) trong repo `GameJam27_Numberous`, nhằm đảm bảo lịch sử Git sạch, **không conflict `.tscn`/`.uid`**, và nhánh `main` **luôn chạy được** trong suốt giai đoạn chuẩn bị lẫn 60 tiếng Offline Game Jam.

> **Dành cho bạn đọc bên ngoài:** Repository được mở công khai theo tinh thần *Open Development*. Chúng tôi rất hoan nghênh góp ý qua Issues hoặc PR sửa lỗi tài liệu; trong giai đoạn thi đấu Game Jam (24/01 – 26/01), các nhánh phát triển gameplay/asset chính do 7 thành viên Team Numberous trực tiếp phụ trách. Vui lòng tuân thủ [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

---

## 1. Cấu Trúc Nhánh (Branching Model)

| Nhánh | Mục đích | Quy định |
| :--- | :--- | :--- |
| `main` | Bản ổn định, **luôn mở & chạy được trong Godot 4** | Cấm push trực tiếp khi chưa test. Cấm `git push --force`. |
| `dev` | Nhánh tích hợp chung (nếu team dùng luồng tích hợp trước khi merge `main`) | Đồng bộ thường xuyên từ `main`, merge vào `main` theo milestone. |
| `dev<1-4>/<short-task>` | Nhánh feature của từng Dev (vd: `dev1/player-movement`, `dev3/cel-shader`) | Sống ngắn (2–6 tiếng), xong là PR/merge và xóa nhánh. |
| `art<1-3>/<short-task>` | Nhánh asset / level art của từng Artist (vd: `art1/island-props`, `art2/hero-rig`) | Chỉ chạm vùng `assets/` hoặc `scenes/levels/env_art_*.tscn`. |
| `docs/<topic>` | Cập nhật tài liệu GDD, concept (`concepts/`), kế hoạch, breakdown | Merge nhanh khi hoàn tất. |
| `hotfix/<issue>` | Sửa lỗi khẩn cấp trên `main` | Test chạy sạch rồi merge ngay. |

---

## 2. Quy Trình Pull / Push / Merge Chuẩn

### Trước khi bắt đầu task mới
```bash
git checkout main
git pull origin main
git checkout -b dev1/ten-task-ngan
```

### Trong lúc làm việc (nhịp đồng bộ mỗi 2–3 tiếng trong Jam)
1. Kiểm tra file thay đổi trước khi stage — **không dùng mù `git add .` nếu chưa kiểm tra `git status`**:
   ```bash
   git status
   ```
2. Đảm bảo **không có** `.godot/`, file private, file rác tạm, hay file `.blend` trong danh sách staged.
3. Commit rõ ràng theo **Conventional Commits**:
   - `feat(player): add coyote time and jump buffer`
   - `fix(camera): eliminate sub-pixel jitter on ortho pan`
   - `art(props): export low-poly lantern glb with -col suffix`
   - `shader(outline): tune sobel depth threshold for 480x270`
   - `scene(level01): add greybox blockout`
   - `audio(sfx): add randomized footstep pool`
   - `docs(plan): update week 1 kickoff decisions`
   - `chore(repo): update gitattributes for lfs audio`

### Trước khi Push & Merge vào `main`
1. Cập nhật mới nhất từ `main` về nhánh hiện tại:
   ```bash
   git fetch origin
   git merge origin/main
   ```
   *(Giải quyết mọi conflict ngay tại nhánh feature, mở Godot 4 kiểm tra chạy không lỗi đỏ rồi mới push.)*
2. Push nhánh feature:
   ```bash
   git push -u origin dev1/ten-task-ngan
   ```
3. Mở **Pull Request** vào `main` (hoặc `dev`), điền đủ checklist trong PR Template.
4. **Chiến lược Merge:**
   - Ưu tiên **Squash and Merge** cho nhánh feature nhiều commit nhỏ (`wip`, `fix typo`).
   - Dùng **Merge Commit** khi merge `dev` → `main` theo milestone để giữ lịch sử rõ ràng.
   - **TUYỆT ĐỐI CẤM** `git push --force` lên `main` hoặc `dev`.

---

## 3. 5 Quy Tắc Sắt Cho Godot 4 (Zero Merge Conflict)

1. **KHÔNG BAO GIỜ commit `.godot/`** (đã chặn sẵn trong `.gitignore`).
2. **LUÔN commit file `.uid` và `.import`** đi kèm asset mới (`hero.tscn` + `hero.tscn.uid`, `player.gd` + `player.gd.uid`).
   - Nếu gặp conflict file `.uid`: chọn 1 bản hợp lệ hoặc xóa file `.uid` bị conflict rồi mở Godot để engine tự tái tạo, kiểm tra lại reference trước khi commit.
3. **Cấm 2 người sửa chung 1 scene lớn** (`main.tscn`, `level_01.tscn`):
   - Tách nhỏ thành từng sub-scene độc lập (*Save Branch As Scene*).
   - Tách `level_greybox` / `level_logic` (Dev) khỏi `env_art` (Art).
   - Giao tiếp giữa các hệ thống qua `EventBus` (Autoload) và Custom `Resource` (`.tres`).
4. **Blender → `.glb` Pipeline:**
   - Không commit `.blend` vào repo; chỉ export `.glb` sạch vào `assets/models/`.
   - Trước khi export: `1 Blender Unit = 1 Meter`, mặt trước `+Y` trong Blender, **`Ctrl + A -> Apply All Transforms`**, đặt pivot ở đáy/điểm tựa, dùng Magic Suffixes (`-col`, `-colonly`, `-convcol`, `-loop`).
   - Dev **không sửa trực tiếp file `.glb`**: tạo **New Inherited Scene** lưu thành `.tscn` trong `scenes/entities/`.
5. **Git LFS bắt buộc cho binary assets:**
   - Cài đặt 1 lần trên mỗi máy sau khi clone:
     ```bash
     git lfs install
     git lfs pull
     ```

---

## 4. Những Thứ Tuyệt Đối Không Được Commit

- Thư mục `.godot/`, `builds/`, `exports/`, `export_presets.cfg`, `override.cfg`.
- File nguồn nặng: `.blend`, `.psd`, `.spp`, `.flp`, `.als`, video raw nặng.
- Secrets, `.env`, keystores, token, file `private/` hoặc ghi chú cá nhân.
- Các file cấu hình/context/tool cá nhân không thuộc sản phẩm game.
