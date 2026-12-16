# Scannable Writing Prompt (Japanese Typographic Cues + Visual Data Blocks)

A tiny, high-leverage formatting prompt that makes AI responses dramatically easier to scan on both mobile and desktop — combining Japanese typographic hierarchy with tables, charts, diagrams, and dashboards.

■ **Credit & Source**
  → Originally shared by **Thai Pangsakulyanont**
  → Original post: [Facebook](https://www.facebook.com/1658509977/posts/10230380023998622/) ([short link](https://www.facebook.com/share/1A3aR2ChVv/))

---

■ **The Prompt** ([`PROMPT.md`](./PROMPT.md))

```text
Format your writing for easy scanning. Use kigou (e.g. hishigata, shikaku, yajirushi, komejirushi), jisage, marusuuji and futoji. Don't pack multiple things in one line just to save vertical space. Combine this structure with Markdown tables, charts, Mermaid diagrams, or dashboards whenever presenting status overviews, comparisons, metrics, or multi-item progress.
```

---

■ **What Each Japanese Term Means**

| Term | Japanese | Symbol / Style | Role |
| :--- | :--- | :--- | :--- |
| **kigou** | 記号 | `■` `◆` `→` `※` | Visual markers that anchor the eye |
| **hishigata** | 菱形 | `◆` / `◇` | Diamond marker for sub-topics or highlights |
| **shikaku** | 四角 | `■` / `□` | Square marker for main section headers |
| **yajirushi** | 矢印 | `→` | Arrow for outcomes, actions, or follow-up points |
| **komejirushi** | 米印 | `※` | Reference mark for caveats, footnotes, or reminders |
| **jisage** | 字下げ | 2-space indent | Indentation that shows hierarchy at a glance |
| **marusuuji** | 丸数字 | `① ② ③` | Circled numbers for ordered steps or items |
| **futoji** | 太字 | **bold** | Bold sparingly on key words only |

---

■ **Pairing Text Hierarchy with Visual & Data Blocks**

| Content Type | Best Format | When to Use |
| :--- | :--- | :--- |
| **Takeaways, steps, caveats** | `■` `◆` `① ② ③` `→` `※` + `jisage` | Executive summaries, action plans, warnings |
| **Multi-item status / comparisons** | **Markdown Table** | Task trackers, parity checks, model/option matrices |
| **Metrics, trends, before/after** | **Chart block** | Latency benchmarks, revenue splits, quota usage |
| **Flows & architecture** | **Mermaid Diagram** | Roadmaps, pipelines, system boundaries |
| **Executive overview / decisions** | **Dashboard** | Weekly pulses, multi-project status, approval cards |

---

■ **Why It Works**
  ① **2-second scanning**
    → Your eyes jump straight to section headers (`■`), numbered steps (`① ② ③`), and actions (`→`) without reading walls of text.
  ② **Zero line-packing**
    → One idea per line prevents dense paragraphs that break down on phone screens.
  ③ **Right medium for the right signal**
    → Prose stays ultra-light while numbers, comparisons, and multi-item progress move into tables, charts, and dashboards.
  ④ **Works across languages**
    → Especially effective for **Thai**, **English**, and **Japanese** where plain bullet lists blur together.

---

■ **How to Use**
  ① Paste the prompt from [`PROMPT.md`](./PROMPT.md) into your custom instructions, system prompt, `AGENTS.md`, or `CLAUDE.md`.
  ② Works as-is for chat replies, morning briefs, status updates, and executive dashboards.

※ Saved here as a public archive so this prompt never gets lost.
