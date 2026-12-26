# 3D Physics Bounce Balls — GreenLight Dash Preset

Free, drop-in **Essential Script (`kind: "script"`)** preset for **GreenLight Dash Video Editor**.  
Simulates realistic 2D-constrained rigid-body physics balls with **fixed 3D lighting & specular gloss**, **dual contact floor shadows**, **squash & stretch**, **auto-upright logos**, **collision splash FX**, **24 built-in brand icons**, and **custom image/photo sphere uploads** — zero external dependencies, works on **Free & PRO** plans.

> **[Download Latest Release (`v1.1.0`)](https://github.com/hayulthegoat/greenlight-physics-bounce-balls/releases/latest)** — grab `3D-Physics-Bounce-Balls.zip` and import directly into *My presets*.

---

## Previews

| Pill Buttons (Matter.js Style) | Mixed (Spheres + Pills) | Global 14 (9:16 Vertical) | Collision Splash FX |
| :---: | :---: | :---: | :---: |
| ![Pill Buttons 9:16](assets/preview-pill-brands.png) | ![Mixed Vivid 9:16](assets/preview-mixed-vivid.png) | ![Global 14 9:16](assets/preview-vertical-9x16.png) | ![Collision Splash FX](assets/preview-splash.png) |

---

## Key Features

- **3 Body Shapes (`Body Shape` — New in `v1.1.0`)**:
  - `Spheres (Circles)` — Classic 3D glossy physics balls (default)
  - `Pill Buttons (Matter.js Style)` — Horizontally elongated capsule badges with rigid-body end-cap torque physics, auto-sized width (`Pill Width`), brand **icon + name** or custom text labels
  - `Mixed (Spheres + Pills)` — Tumbling mix of spheres and rounded pill buttons
- **24 Built-In Brand Logos** (Crisp inline vector SVGs, no internet required):
  - **Google (7)**: Google, Google Maps, Google Business, YouTube, Google Shopping, Google Lens, Waze
  - **AI Models (7)**: ChatGPT, Gemini, Claude, Perplexity, Copilot, Meta AI, Grok
  - **Social Media (8)**: Instagram *(5-stop radial gradient)*, TikTok *(cyan/pink duotone)*, Facebook, Threads, LinkedIn, VK, X (Twitter), Telegram
  - **Korea Local (2)**: Naver, Kakao *(official speech bubble emblem; OFF by default)*
- **Compact Tabbed Essential Panel (8 Sections)**: Uses native `showIf` conditional UI so each tab shows only 2–11 controls instead of one tall list.
- **One-Click Select All / Clear All (`Quick Brand Select`)**: Instant macro presets (`Global 14`, `Social Media Only (8)`, `Global All 22`, `Select All (24)`, `Google Only`, `AI Only`, `Korea Only`, `Clear All (0)`) synced to all 24 switches.
- **Custom Image & Photo Upload**: Upload up to **24 PNG/JPG images** in Tab 1 — `Auto-Use Uploaded Images` (ON by default) swaps them automatically with 3 styles:
  - `Logo on 3D Ball` (transparent PNG icons on glossy spheres)
  - `Full-Bleed Photo Sphere` (edge-to-edge photos wrapped with 3D gloss)
  - `Framed Circle Photo` (centered circular badge crop)
- **Collision Splash FX & Launch Modes**:
  - Splash FX: `Radial Sparks`, `Splash Droplets`, `Shockwave Ring`, `Pop Stars`, or `Off` (auto brand-colored)
  - Launch Motion: `Top Drop`, `Bottom Fountain`, `Side Toss`
  - `Mid-Air Trampoline Pop` & `Trapdoor Floor Exit`
- **4 Materials**: `White 3D Porcelain`, `Frosted Glass`, `Vivid Color`, `Dark Matte`
- **Custom Text Balls**: Print any words (1 line per ball) with 1-click Google Font selection.
- **Responsive / Aspect Ratio Tip**:
  - Default prebuilt bundle matches **9:16 (`1080×1920`)** Shorts/Reels right out of the box (no horizontal clipping, grounded at 6% floor margin).
  - For **16:9 (`1920×1080`)** or other aspect ratios, change **any single option** in the Essential panel (e.g. `Random Seed` or `Ball Count`) once after dropping — with no hardcoded `recipe.frame` lock, it automatically re-simulates for your current canvas size.

---

## 1-Minute Installation

1. Download **`3D-Physics-Bounce-Balls.zip`** from **[Releases](https://github.com/hayulthegoat/greenlight-physics-bounce-balls/releases/latest)**.
2. Open **GreenLight Dash** → **Video Editor** → **Presets** tab → **My presets**.
3. Click **Import** and select **`3D-Physics-Bounce-Balls.zip`**.
4. Drag **`3D Physics Bounce Balls`** onto your **root timeline** *(do not drag inside Edit sequence)*.

See **[How-To-Install.md](How-To-Install.md)** for full options, custom upload guide, and tips.

---

## Repository Contents

- `dist/3D-Physics-Bounce-Balls.zip` — Ready-to-import preset bundle (`preset.json` + `thumbnail.png` + `How-To-Install.md`)
- `src/PhysicsBalls_GLEA_Script.en.mjs` — Standalone Essential Script ES module source
- `src/PhysicsBalls_MyPreset.en.json` — Raw `ve-sequence-preset` JSON
- `How-To-Install.md` — Detailed installation & usage guide (EN + KO)
- `assets/` — Rendered preview stills

---

## Changelog

- **`v1.1.0`** — Added **Matter.js-style Pill Buttons (`Pill`) & `Mixed` mode** (`Body Shape` + `Pill Width`), featuring capsule-to-capsule / capsule-to-sphere rigid-body physics with end-cap rotational torque, projected shadow width, brand **icon + label** pills, auto-sized text pills, and 3D capsule shading. Verified with 9:16 real renders and zero warnings.
- **`v1.0.1`** — Rebuilt default prebuilt bundle for **9:16 (`1080×1920`)** (`tx=[-522, 522]`, `shadowY=844.8`), fixing horizontal overflow and floating floor height caused by the previous `1920×816` prebuild. Removed hardcoded `recipe.frame` / `recipe.duration` locks so other aspect ratios auto re-simulate on any option change. Added 9:16 preview still and updated `How-To-Install.md`.
- **`v1.0.0`** — Initial release: 24 built-in brand logos, 8-tab compact Essential UI (`showIf`), Quick Brand Select macros, custom image upload (3 fit styles), 4 collision splash FX, 3 launch motions, and 4 3D materials.

---

## License

Released under the [MIT License](LICENSE). Third-party brand logos and trademarks belong to their respective owners.

---

## 한국어 요약

**GreenLight Dash 비디오 에디터용 무료 `3D 물리 공 튀기기` 프리셋** (무료/PRO 전 플랜 지원, 외부 에셋·네트워크 의존 0).

- **24종 내장 브랜드 로고**: Google 7 · AI 7(Meta 포함) · Social Media 8(Instagram 그라데이션, TikTok 듀오톤, Facebook, Threads, LinkedIn, VK, X, Telegram) · Korea 2(Naver, Kakao 말풍선 — 기본 OFF)
- **압축 가상 탭 UI (`Panel Section`)**: 8개 탭으로 필요한 옵션만 깔끔하게 표시
- **원클릭 전체선택 / 전체해제 (`Quick Brand Select`)**: `Global 14` / `Social 8` / `Global All 22` / `Select All (24)` / `Clear All (0)`
- **커스텀 이미지 자동 업로드**: 최대 24장 업로드 시 자동 교체 (`Logo` / `Full-Bleed Photo Sphere` / `Framed Circle Photo`)
- **충돌 튀김 FX & 발사 모드**: `Radial Sparks` / `Droplets` / `Shockwave Ring` / `Pop Stars` + `Top Drop` / `Bottom Fountain` / `Side Toss` + `Mid-Air Pop`
- **알약 버튼 / 혼합 모드 (`v1.1.0` 신규)**: `Body Shape` 옵션으로 **기본 공(`Spheres`) / Matter.js 스타일 알약 버튼(`Pill Buttons`) / 혼합(`Mixed`)** 즉시 전환 + `Pill Width` 가로 길이 조절
- **버전 변경 (`v1.1.0`)**: 캡슐↔캡슐/구 강체 충돌(토크 회전) + 브랜드 아이콘+텍스트 알약 + 3D 캡슐 쉐이딩 + 그림자 폭 실시간 연동 추가.
- **설치**: [Releases](https://github.com/hayulthegoat/greenlight-physics-bounce-balls/releases/latest)에서 `3D-Physics-Bounce-Balls.zip` 다운로드 → `Presets → My presets → Import` → **루트 타임라인**에 드래그 (`Edit sequence` 내부 중첩 금지). 상세 안내는 [How-To-Install.md](How-To-Install.md) 참고.
