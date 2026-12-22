# Hera Brain

Explore your Markdown notes and directed links in a rotating 3D functional brain. Map notes across seven neuroanatomical lobes, bridge human and AI-agent notes with recall queues, diagnose knowledge balance with customizable goal profiles, trace shortest paths, replay 7- or 30-day link growth, organize custom regions, rediscover dormant notes, and compare activity across time periods.

![Hera Brain 3D Functional Brain View](assets/hero.png)

The interface supports English, Korean, Japanese, Simplified Chinese, and Russian. Growth recording is off by default. The source repository is private. Release files contain readable JavaScript, CSS, and the plugin manifest that run locally on your device.

## Preview & Screenshots

### Interactive 3D Functional Brain & Neural Sparkle
![Hera Brain 3-Column Functional Brain Preview](assets/preview.gif)

### 3-Column Brain Diagnostics & Document Drawer
![3-Column Brain Diagnostics and Document Drawer](assets/superbrain-3col.png)

### Human–Agent Memory Recall Queue
![Human-Agent Memory Recall Queue](assets/memory-recall.png)

### Shortest Directed Path Across Lobes
![Shortest Directed Path Across Lobes](assets/path-finding.png)

## Features

### 1. 3D Structure View & Functional Brain Map (v2.0)
- Renders your vault's Markdown notes and directed links inside a 3D brain topology (left/right hemispheres, cerebellum, and brainstem).
- **Superintelligence Brain (`Brain` panel)**: Classifies notes into seven functional neuroanatomical regions (**Prefrontal**, **Parietal**, **Occipital**, **Temporal**, **Limbic**, **Cerebellum**, and **Brainstem**) using optional frontmatter hints (`lobe`/`brain_lobe`), customizable profile rules, and universal bilingual keywords.
- **Human–Agent Memory Sync & Recall**: Configure any agent-managed folders (or optional `source`/`origin` frontmatter) to highlight agent notes with a cyan ring, track the **Human–Agent Sync Rate**, and review unconsolidated agent notes in the **Memory Recall** queue.
- **Diagnostics, Coaching & Pluggable Goal Profiles (`brainV1`)**: Inspect your **Balance Score**, **Cross-Lobe Integration Rate**, and concrete coaching advice for under-represented lobes. Switch between 4 built-in universal presets (**Balanced**, **Builder**, **Researcher**, **Strategist**) or import/export custom JSON goal profiles (`brainV1`) with your own weights, rules, agent folders, and advice.
- **3-Column Brain Explorer & Lobe Neural Sparkle**: Docked on the left with a dedicated right-hand document drawer (filterable by **All / Human / Agent** in compact single-row slots). Selecting a lobe illuminates its 3D anatomical envelope with organic neural currents and starlight sparkles (respects `prefers-reduced-motion`).
- Deterministic 3D anatomical placement with live preview, apply, and single-step session undo.
- Ambient cyan currents travel across the brain surface as a decorative background effect; they do not create notes or represent usage counts.
- Adaptive quality (`Auto`, `Fine`, `Eco`) scales rendering automatically for large vaults while keeping search, selection, and shortest-path calculations exact across the full graph.

### 2. Optional Growth Recording
- Off by default; starts only after explicit consent via **Growth → Start recording**.
- Captures your existing notes and links as a clean baseline (`0` initial changes), then observes newly added notes, newly added directed links, explicit link traversals (**Follow this link**), and active editor edits.
- Regular note opening, search, hover, and autosave do not inflate usage counts.
- Usage counts increment at most once per calendar day per note/link in the recording time zone, saturating visually at 5 distinct days.
- Revisiting a directed link after 30+ days triggers a **Rediscovered** highlight.
- Activity glow fades with a 7-day half-life while preserving cumulative distinct-day counts and stable node coordinates across renames and moves.
- Supports pausing, excluding specific folders (and their subfolders), and deleting all recorded history while leaving your Markdown notes completely untouched.

### 3. Growth Timelapse & Shortest Path
- **Timelapse**: Replay first-observation dates of surviving links over the last 7 or 30 days with play/pause, scrubbing, 0.5x/1x/2x speed, and per-day link lists. Removed notes and past layouts are never fabricated.
- **Find Path**: Compute the shortest directed path (BFS) between any two notes in the current vault, with an optional toggle to allow reversed edges (clearly marked with orange arrows and actual link direction).

### 4. Regions & Dormant Rediscovery
- Define custom regions using folder rules, exact or hierarchical tag rules (`tech/*`), and manual overrides.
- Preview region classifications without moving notes, or optionally apply deterministic region-based 3D layout moves with single-step session undo.
- **Rediscover**: Surface dormant notes (30+ days since last use and signal) reachable within 2 directed hops from the selected note.

### 5. Statistics & Date Comparison
- Inspect 7-, 30-, and 90-day activity summaries, closed-period comparisons (excluding today), cross-region link ratios, and clickable evidence lists.
- **Compare Dates**: Compare surviving notes and links as of a chosen reference date (known by date, observed later, or unknown).
- Optional **Daily History** (`statsV1`) requires separate consent, stores distinct successful directed UID pairs once per calendar day for up to 90 days, and can be deleted independently of cumulative growth history.

## Installation & Quick Start

Requires **Obsidian 1.15.1** or later.

1. Install **Hera Brain** from Obsidian's Community Plugins directory (or place `main.js`, `manifest.json`, and `styles.css` in `.obsidian/plugins/hera-brain/`).
2. Enable **Hera Brain** in **Settings → Community plugins**.
3. Open the graph via the ribbon brain icon or the command palette (**Open 3D brain graph**).
4. Open **Brain** to inspect functional lobe balance, unconsolidated agent memories, and goal profiles, or open **View settings** to choose language (`Auto`, `English`, `한국어`, `日本語`, `简体中文`, `Русский`) and rendering quality (`Auto`, `Fine`, `Eco`). In narrow split views, open **More** to access Timelapse, Regions, Stats, and Find path.

| Action | Control |
| --- | --- |
| Search notes | `/`, then Arrow keys and `Enter` |
| Rotate view | Drag, or Arrow keys with canvas focus |
| Pan and zoom | `Shift`-drag, scroll wheel, or two-finger drag/pinch |
| Reset, zoom, auto-rotate | `0`, `+`/`-`, `Space` with canvas focus |
| Close drawer / panel / return | `Esc` |

### Automatic Exclusions
Hera Brain automatically skips generated dependency directories (`node_modules`, `Library/PackageCache`, and `Library_old/PackageCache`, case-insensitive at any depth) so package caches never pollute your graph or growth history. Personal folders such as `Library/Books.md` or `Docs/TableOfContents.md` remain visible.

## Privacy & Local Data

- Reads only local Markdown file paths, tags, optional `lobe`/`brain_lobe`/`source`/`origin` metadata from Obsidian's cached frontmatter, and resolved link metadata.
- Never reads note body text and never modifies or rewrites notes, frontmatter, or links.
- Requires **no network access, accounts, payments, ads, analytics, or client-side telemetry**, and never accesses files outside your vault.
- Does not self-install or self-update.
- Plugin settings (including custom regions and `brainV1` goal profiles) and, when growth recording is enabled, vault-local metadata (paths, stable coordinates, directed relationships, activity dates, distinct-day counts, and up to 90 days of changes) are saved to the plugin's `data.json`. Because vault sync tools may copy `data.json`, record from a single device at a time; external sync conflicts automatically pause writes rather than overwriting data.
- Includes a small offline WebAssembly module compiled from C++ (`src/splat.cpp`) solely for 3D brain surface point projection. It receives procedural points and camera parameters only and falls back automatically to identical JavaScript rendering if WebAssembly is unavailable.

## Platform Notes

Tested on Windows with Obsidian 1.15.1 and across desktop/mobile responsive viewports. Physical Android and iOS device testing is still in progress. Back up your plugin `data.json` before upgrading.

## Support & Licensing

- **Author**: NotNull92
- **Support**: Report issues at [GitHub Issues](https://github.com/NotNull92/hera-brain/issues) using synthetic reproduction steps (omit private vault paths, note screenshots, and `data.json`).
- **License**: Licensed by NotNull92 for free personal, non-commercial use only. Commercial use, modification, and derivative works are prohibited without prior written permission. See `LICENSE` for full terms.

---

## 한국어 요약

**Hera Brain**은 옵시디언 보관함의 마크다운 노트와 방향 링크를 3D 기능적 뇌 형태로 탐색하고, 7대 뇌엽 진단·코칭, 인간–에이전트 기억 동기화·인출, JSON 목표 프로필 커스터마이징, 선택형 성장 기록·7/30일 타임랩스·최단 경로 찾기·폴더/태그 영역 분류·휴면 노트 재발견·기간별 통계 비교를 제공하는 로컬 전용 플러그인입니다.

- **개인정보 보호**: 노트 본문을 읽거나 원본 노트·프런트매터를 수정하지 않으며(옵시디언 메타데이터 캐시의 경로·태그·선택적 `lobe`/`source` 키와 링크 정보만 참조), 네트워크 통신·계정·텔레메트리가 전혀 없습니다. 성장 기록은 기본 꺼짐 상태이며 사용자 동의 후에만 보관함 내 `data.json`에 저장됩니다.
- **지원 및 라이선스**: 제작자 `NotNull92` · 문의 [GitHub Issues](https://github.com/NotNull92/hera-brain/issues) · 개인 비상업적 무료 사용만 허용되며 상업적 이용, 수정 및 2차 제작은 금지됩니다(`LICENSE` 참조).
