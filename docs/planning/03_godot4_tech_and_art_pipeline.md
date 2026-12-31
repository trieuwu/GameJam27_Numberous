# 03. Nghiên Cứu Kỹ Thuật Godot 4 & Pipeline 7 Người (4 Dev + 3 Art)

## 1. Chọn Phiên Bản Godot 4 & Tận Dụng Tính Năng Mới (Tính đến cuối 2026)

Tính đến tháng 12/2026, Godot 4 đã trải qua các bản nâng cấp rất mạnh cho 3D và team workflow:
- **Godot 4.4 (03/2025):** Tích hợp sẵn **Jolt Physics** (3D physics nhanh và ổn định vượt trội GodotPhysics cũ), **3D Physics Interpolation** (chống giật hình mượt ở mọi refresh rate), Embedded Game Window, Typed Dictionaries trong GDScript, hệ thống `.uid` mở rộng cho mọi resource.
- **Godot 4.5 (09/2025):** **Shader Baker** (pre-compile shader khi export, hết giật khựng lúc chơi lần đầu), **Stencil Buffer Support** (mở khóa portal, cắt không gian, outline chọn lọc cực dễ).
- **Godot 4.6 (01/2026):** **Hệ thống Inverse Kinematics (IK) viết lại hoàn toàn**, UI Modern Theme gọn gàng, Floatable Docks, nâng cấp SSR & Compositor.
- **Godot 4.7 (06/2026) & Godot 4.8 (12/2026):** Các bản ổn định mới nhất cuối năm 2026.

> **Khuyến nghị chốt Version cho Jam:**
> - **Đừng chạy bản mới ra lò 2 tuần nếu plugin chưa cập nhật!** Hãy kiểm tra trong Tuần 1 xem các addon team cần (như *Phantom Camera*, *LimboAI*) tương thích hoàn hảo nhất với bản nào (**Godot 4.6.x / 4.7.2 / 4.8**), rồi **khóa cứng ĐÚNG 1 bộ cài cho cả 7 máy** (nén thành 1 file `.zip` portable dùng chung trên Google Drive/USB!).
> - Bật ngay **Jolt Physics** trong `Project Settings > Physics > 3D > Physics Engine` (nếu làm 3D) và bật **Physics Interpolation**.

### Chọn Renderer: Forward+ vs Compatibility
| Tiêu chí | **Forward+** (Vulkan / D3D12) | **Compatibility** (OpenGL ES 3 / WebGL 2) |
| :--- | :--- | :--- |
| **Đồ họa & Tech Flex** | Đầy đủ **Compositor Effects**, Volumetric Fog, SDFGI/VoxelGI, Depth/Normal chất lượng cao, Stencil, SSR. | Hạn chế một số tính năng Compositor nâng cao & GI, nhưng vẫn chạy tốt SubViewport 3D-Pixel, Cel Shader, Lighting cơ bản. |
| **Nền tảng xuất** | **Windows / Linux / macOS** mượt, đẹp tối đa. | **Bắt buộc nếu muốn chơi trực tiếp trên trình duyệt (WebGL / itch.io)** không lỗi. |
| **Khuyến nghị cho Offline Jam** | **Ưu tiên chọn Forward+ nếu nộp & demo trực tiếp trên PC (Windows)** — chất lượng hình ảnh & CV Tech Art lên một tầm khác hẳn! | Chỉ chọn **Compatibility** nếu BTC bắt buộc nộp bản WebGL chơi trên browser. *(Nếu dùng Web Export, luôn dùng chế độ **Single-Threaded** để khỏi dính lỗi COOP/COEP trên itch.io).* |

---

## 2. Kiến Trúc Rendering: 3D Low-Poly, 3D-Pixel (Megabonk / A Short Hike) & Cel-Outline

### A. Cấu trúc `SubViewport` cho 3D Pixel Art (Giữ UI sắc nét)
Không bao giờ giảm độ phân giải toàn cửa sổ (sẽ làm nhòe/vỡ font chữ UI). Dùng cấu trúc phân lớp:

```text
Main (Control / CanvasLayer)
├── SubViewportContainer  [Stretch = ON, Texture Filter = Nearest]
│   └── SubViewport       [Size = 480x270 hoặc 320x180, MSAA = Disabled]
│       └── World3D       [Camera3D + Lights + Low-Poly Meshes]
└── HUD_Layer (CanvasLayer) [UI độ phân giải chuẩn hoặc Pixel UI riêng sắc nét]
```

**Thiết lập bắt buộc:**
1. `Project Settings > Rendering > Textures > Canvas Textures > Default Texture Filter = Nearest`.
2. Tắt **MSAA / FXAA / TAA** trên `SubViewport` (anti-aliasing sẽ làm bệt pixel).
3. Giữ tỉ lệ scale là **bội số nguyên** (vd: `320×180 × 4 = 1280×720`, `480×270 × 4 = 1920×1080`, `640×360 × 3 = 1920×1080`).

### B. Khắc phục "Pixel Swimming" (Sub-Pixel Camera Snapping)
Khi `Camera3D` di chuyển mượt theo nhân vật trong viewport độ phân giải thấp, các cạnh pixel sẽ "bò" và nhấp nháy. Giải pháp chuẩn Senior (áp dụng tốt nhất cho Camera Orthographic / Isometric):
1. Quy đổi vị trí camera về không gian cục bộ của camera (Camera Basis), **làm tròn (snap)** tọa độ X/Y theo đúng kích thước 1 texel thế giới (`texel_size = camera.size / viewport_height`).
2. Phần sai số dư (sub-pixel error) truyền ra `SubViewportContainer` (dịch nhẹ container bằng `material` shader offset hoặc position offset) để chuyển động vẫn mượt 60fps nhưng **lưới pixel hoàn toàn đứng yên không nhảy**!

```gdscript
# Khái niệm cốt lõi cho Orthographic Pixel-Snapped Camera (GDScript)
extends Camera3D

@export var target: Node3D
@export var subviewport_height: int = 270
var subpixel_offset: Vector2 = Vector2.ZERO

func _process(_delta: float) -> void:
    if not target:
        return
    var texel_size: float = size / float(subviewport_height)
    var cam_space_pos: Vector3 = global_transform.basis.inverse() * target.global_position
    var snapped_x: float = round(cam_space_pos.x / texel_size) * texel_size
    var snapped_y: float = round(cam_space_pos.y / texel_size) * texel_size
    # Sai số sub-pixel dùng để bù mượt cho SubViewportContainer nếu muốn
    subpixel_offset = Vector2(cam_space_pos.x - snapped_x, cam_space_pos.y - snapped_y) / texel_size
    var snapped_world: Vector3 = global_transform.basis * Vector3(snapped_x, snapped_y, cam_space_pos.z)
    global_position = snapped_world
```

### C. Bộ 4 Shader Cốt Lõi (Dev #3 Tech Art dựng sẵn trong Tuần 1)

#### 1. Cel-Shading / Quantized Lighting + Bayer Dither (`spatial`)
```glsl
shader_type spatial;
render_mode blend_mix, depth_draw_opaque, cull_back, diffuse_lambert, specular_disabled;

uniform vec4 albedo_tint : source_color = vec4(1.0);
uniform sampler2D albedo_tex : source_color, filter_nearest, repeat_enable;
uniform float light_bands : hint_range(2.0, 6.0, 1.0) = 3.0;
uniform float dither_strength : hint_range(0.0, 1.0) = 0.25;
uniform vec3 shadow_tint : source_color = vec3(0.18, 0.16, 0.28); // Bóng mát chống đục màu

float bayer4x4(vec2 p) {
    int x = int(mod(p.x, 4.0));
    int y = int(mod(p.y, 4.0));
    const float m[16] = float[](
        0.0625, 0.5625, 0.1875, 0.6875,
        0.8125, 0.3125, 0.9375, 0.4375,
        0.2500, 0.7500, 0.1250, 0.6250,
        1.0000, 0.5000, 0.8750, 0.3750
    );
    return m[y * 4 + x];
}

void fragment() {
    ALBEDO = texture(albedo_tex, UV).rgb * albedo_tint.rgb;
}

void light() {
    float ndotl = clamp(dot(NORMAL, LIGHT) * ATTENUATION, 0.0, 1.0);
    float dither = (bayer4x4(FRAGCOORD.xy) - 0.5) * dither_strength / light_bands;
    float stepped = floor(clamp(ndotl + dither, 0.0, 0.999) * light_bands) / (light_bands - 1.0);
    vec3 lit = mix(ALBEDO * shadow_tint, ALBEDO * LIGHT_COLOR, stepped);
    DIFFUSE_LIGHT += lit;
}
```

#### 2. PSX Vertex Snapping (Tùy chọn, bật/tắt bằng `snap_strength`)
```glsl
uniform float snap_resolution = 160.0;
uniform float snap_strength : hint_range(0.0, 1.0) = 0.0; // 0 = tắt, 1 = full PS1 wobble

void vertex() {
    if (snap_strength > 0.001) {
        vec4 clip = PROJECTION_MATRIX * MODELVIEW_MATRIX * vec4(VERTEX, 1.0);
        vec2 grid = vec2(snap_resolution * VIEWPORT_SIZE.x / VIEWPORT_SIZE.y, snap_resolution);
        vec2 snapped = round(clip.xy / clip.w * grid) / grid * clip.w;
        clip.xy = mix(clip.xy, snapped, snap_strength);
        POSITION = clip;
    }
}
```
> **Mẹo cho 3D Artist:** Khi bật vertex snapping trên sàn/tường lớn, nhớ **subdivide mặt phẳng** ra lưới vừa phải trong Blender để tránh biến dạng polygon quá gắt.

#### 3. Screen-Space Depth & Normal Edge-Detection Outline
- Triển khai bằng **Full-screen Quad** gắn vào `Camera3D` (nhanh, chạy được cả Compatibility lẫn Forward+) hoặc **CompositorEffect** trên `WorldEnvironment` (sạch, hiệu năng cao trên Forward+).
- Đọc `DEPTH_TEXTURE` (viền ngoài silhouette) + `NORMAL_ROUGHNESS_TEXTURE` (nét gấp bên trong vật thể) qua bộ lọc Sobel 3×3 → cho phép đổi màu viền (không dùng đen tuyền `#000000`, nên dùng **tím than / nâu đậm / xanh rêu đậm** để nhìn như tranh vẽ tay!).

#### 4. Palette Quantization / Color Grading LUT (Post-Process)
- Chuẩn bị sẵn **4 LUT / Color Script** (Ấm – Lạnh – Bí ẩn – Rực arcade) trong `WorldEnvironment > Adjustment` để đổi mood toàn bộ game trong 10 giây.

---

## 3. Team Workflow Cho 7 Người Trên Godot 4 (Zero Merge Conflict)

Sai lầm chết người nhất của team đông dùng Godot 4 là **sửa chung 1 file `.tscn`** và **dẫm lên nhau ở file `.uid`**. Áp dụng 5 quy tắc sắt sau:

### Quy tắc 1: `.gitignore` & Kỷ luật `.uid`
- **TUYỆT ĐỐI KHÔNG commit thư mục `.godot/`** (chứa cache nhị phân `uid_cache.bin`, import cache).
- **LUÔN commit file `.uid` đi kèm asset** (vd: `player.gd` + `player.gd.uid`, `hero.tscn` + `hero.tscn.uid`).
- Nếu bị conflict 1 file `.uid` khi merge Git: chọn 1 bản hợp lệ hoặc xóa file `.uid` đó và mở Godot để engine tự sinh lại, sau đó kiểm tra tham chiếu.

### Quy tắc 2: Kiến trúc "Save Branch As Scene" — Cấm Đụng Chung Scene Chính
- **Không bao giờ** để 2 người cùng chỉnh `main.tscn` hay `level_01.tscn`.
- Chia nhỏ mọi thứ thành scene độc lập (Composition):
  - Dev #1 giữ `scenes/entities/player/`
  - Dev #2 giữ `scenes/core/` & `scenes/systems/`
  - Dev #3 giữ `shaders/` & `scenes/vfx/` & `scenes/environment/lighting_rig.tscn`
  - Dev #4 giữ `scenes/ui/` & `scenes/entities/enemies/`
  - Art #1 giữ `scenes/levels/env_art_*.tscn` (chỉ chứa mỹ thuật môi trường, tách rời khỏi `level_logic_*.tscn` của Dev!)
- Dùng **Signal / EventBus Autoload** và **Custom `Resource` (`.tres`)** để giao tiếp giữa các module mà không hardcode đường dẫn Node!

### Quy tắc 3: Cấu Trúc Thư Mục Chuẩn (Tách biệt Raw Art & Logic)
```text
project/
├── addons/               # Plugins (Phantom Camera, LimboAI, ...)
├── assets/               # CHỈ 3 ART + TECH ART ĐỘNG VÀO
│   ├── models/           # .glb đã export sạch từ Blender
│   ├── textures/         # Pixel textures, trim sheets, LUTs
│   ├── audio/            # sfx/, music/, foley/
│   └── fonts/            # Typography đã kiểm tra license
├── core/                 # Jam Core Kit (Autoloads: GameManager, Audio, Juice, Events)
├── shaders/              # Toàn bộ .gdshader & compositor effects
├── resources/            # Data-driven .tres (WeaponData, EnemyData, PaletteData)
├── scenes/
│   ├── entities/         # Inherited scenes từ .glb + scripts
│   ├── levels/           # Tách level_greybox / level_art / level_main
│   ├── ui/               # HUD, Title, Diegetic UI
│   └── vfx/              # Particles, decals, hit impacts
└── tools/                # Editor scripts / screenshot capture / build helpers
```

### Quy tắc 4: Quy Trình Git Nhanh Cho Jam 60h
- Nhánh `main` **luôn luôn phải chạy được** (không push code lỗi cú pháp lên `main`).
- Mỗi người làm trên nhánh ngắn theo feature (`dev1/player-move`, `art1/island-props`), **pull & merge thường xuyên mỗi 2–3 tiếng** (đừng tích 12 tiếng mới merge!).
- Bật **Git LFS** cho `.glb`, `.png`, `.wav`, `.ogg` để repo nhẹ và pull/push nhanh trên mạng offline.

---

## 4. Blender → Godot 4 `.glb` Pipeline (Cho 3 Artist)

1. **Dùng `.glb` (glTF 2.0 Binary), KHÔNG commit `.blend` vào project Godot:**
   - Tránh lỗi vỡ import do 7 máy cài lệch phiên bản Blender.
   - File `.blend` gốc lưu riêng trong 1 folder ngoài repo Godot (hoặc Google Drive/NAS nội bộ của team Art).
2. **Checklist trước khi bấm Export `.glb` trong Blender:**
   - Tỉ lệ chuẩn **1 Blender Unit = 1 Meter** trong Godot.
   - Hướng mặt trước nhân vật: quay về trục **+Y trong Blender** (khi export glTF với mặc định `+Y Up`, nhân vật sẽ hướng chuẩn `-Z` forward của Godot!).
   - Bấm **`Ctrl + A → Apply All Transforms`** (Location/Rotation/Scale về `0 / 0 / 1` — tránh lỗi vỡ collider & animation).
   - Đặt pivot hợp lý (nhân vật đặt pivot ở **chân chạm đất `Z=0`**, prop đặt ở điểm tựa).
3. **Dùng Godot Magic Suffixes ngay trong tên object Blender** (tự sinh collider & loop animation, Dev không phải click tay!):
   - `-col`: Tự tạo StaticBody + Trimesh Collider từ mesh.
   - `-colonly`: Tạo collider vô hình (ẩn mesh, chỉ giữ va chạm).
   - `-convcol` / `-convcolonly`: Tạo Convex Collider (cho vật lý động RigidBody).
   - `-loop`: Tự động bật lặp lại cho NLA Animation (vd: `Idle-loop`, `Run-loop`).
4. **Quy tắc vàng cho Dev: KHÔNG sửa trực tiếp file `.glb`!**
   - Click phải file `.glb` trong Godot → **New Inherited Scene** → Lưu thành `.tscn` trong `scenes/entities/`.
   - Gắn script, hitbox, âm thanh, VFX lên bản `.tscn` kế thừa đó. Khi Art sửa model và ghi đè lại file `.glb`, bản `.tscn` tự cập nhật mesh/animation mà **không mất bất kỳ dòng code hay node nào**!

---

## 5. Danh Sách Addon & Core Kit Nên Chuẩn Bị Sẵn (Tuần 1)

### Addons chọn lọc (Ít nhưng chất — không cài rác)
1. **Phantom Camera:** Tương đương Cinemachine cho Godot 4 (follow damping, look-at, blend góc máy mượt, chuyển camera theo vùng cực nhanh).
2. **LimboAI** *(tùy chọn nếu có AI/Boss phức tạp)*: State Machine & Behavior Tree trực quan.
3. **Dialogue Manager (Nathan Hoad)** *(tùy chọn nếu có thoại)*: Kịch bản dạng text thuần, cực dễ review & merge Git.
4. **ProtonScatter** *(tùy chọn nếu làm đảo/môi trường ngoài trời)*: Rải cây/đá/cỏ theo đường cong & mặt đất trong 1 phút.

### Tự build "Godot Jam Core Kit" (4 Dev hoàn thiện trong Tuần 1)
- `EventBus.gd` (Autoload): Kênh signal toàn cục cho các sự kiện lớn (`hit_landed`, `shake_requested`, `phase_changed`, `game_ended`).
- `SceneFlow.gd` (Autoload): Chuyển scene mượt bằng shader transition (wipe / iris / dither fade).
- `AudioRig.gd` (Autoload): Pool phát SFX có **random pitch (`0.92–1.08`) & volume**, crossfade 2 track nhạc, bus `Master / Music / SFX / UI`.
- `Juice.gd` (Autoload): Hàm gọi 1 dòng cho **Hitstop (freeze frame 40–80ms)**, Camera Trauma Shake, Flash trắng khi trúng đòn, Squash & Stretch tween.
- `DevCapture.gd` (Tool Autoload): **Phím tắt `F9` chụp ảnh Clean Screenshot (ẩn HUD)** và **`F10` ghi chú mốc giờ** vào thư mục `captures/` — gom sẵn tư liệu *"Hour 4 → Hour 60 Evolution"* cho CV Senior ngay trong lúc làm!
