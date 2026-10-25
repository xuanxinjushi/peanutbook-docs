# Authoring Chapter Slide Decks: Public Overview (`slides.md`) and Member Masterclass (`premium.md`)

A flagship Peanutbook does not stop at the printed page. Every chapter is accompanied by **two complementary presentation slide decks**:

1. **`slides.md` (Public / Free Overview)**: A crisp, 15–25 slide conceptual tour designed for free public preview, YouTube lectures, social media distribution, and classroom lectures.
2. **`premium.md` (Member-Exclusive Deep Dive)**: An exhaustive, 40–80+ slide graduate/professional-level masterclass featuring complete mathematical derivations, production PyTorch code walkthroughs, architectural trade-offs, failure modes, and animated visualizations.

Both decks are written in standard [Marp Markdown](https://marp.app) with KaTeX math and render into PDFs, interactive web slideshows, and **broadcast-quality narrated MP4 video lectures** driven by automated CosyVoice text-to-speech.

---

## 1. Dual-Tier Pedagogical Strategy

| Dimension | Public Overview (`slides.md`) | Member Masterclass (`premium.md`) |
| :--- | :--- | :--- |
| **Target Audience** | Open readers, YouTube viewers, prospective buyers | Book purchasers, verified course members, researchers |
| **Typical Length** | 15–25 slides (~10–18 minutes video) | 40–80+ slides (~30–75 minutes video) |
| **Focus** | Big picture intuition, visual maps, key theorems | Step-by-step proofs, edge cases, implementation details |
| **Mathematical Depth**| State the theorem, explain the geometry and "why" | Derive the theorem step-by-step, analyze counterexamples |
| **Code Coverage** | Concise snippet demonstrating the main API | Production-ready PyTorch/NumPy modules, benchmarks, GPU memory |
| **Exercises** | 1 interactive "Your Turn" conceptual question | Full walkthroughs of pen-and-paper and coding exercises |
| **Access & Video** | Free open access on YouTube and Web companion | Paywall-protected, dynamic anti-recording watermark (`#M-USER`) |
| **Audio Path** | `ppt/audio/tracks/slides/` | `ppt/audio/tracks/premium/` |
| **Compiled Video** | `chapterN.mp4` | `chapterN_premium.mp4` |

---

## 2. Blueprint for `slides.md` (Public Overview Deck)

A public deck acts as the **conceptual hook and executive summary** of the chapter. It should walk the viewer through the chapter's intellectual narrative without getting bogged down in tedious algebra.

### Canonical Slide Sequence (15–20 Slides)

```text
Slide 1:  Title & Attribution (Lead class, title, subtitle, author)
Slide 2:  Roadmap & Intellectual Hook (Why does this topic matter in AI?)
Slide 3:  The Core Dilemma / Geometric Problem (Intuitive diagram or cartoon)
Slide 4:  Definition 1 (Clean card layout with left/right dual perspectives)
Slide 5:  Visual Intuition (High-resolution, un-bordered Matplotlib figure)
Slide 6:  Core Theorem Statement & Geometric Interpretation
Slide 7:  Theorem Intuition (Direct sum, orthogonal complement, or projection)
Slide 8:  Concrete 2D/3D Example (Step-by-step numbers and visual map)
Slide 9:  Animation / Dynamic Process (Video slide: <!-- video: anim/*.mp4 -->)
Slide 10: AI/ML Application 1 (e.g. Attention mechanism, Loss landscape, or PCA)
Slide 11: AI/ML Application 2 (e.g. LoRA rank bottleneck or Adam preconditioning)
Slide 12: Hands-On Code Preview (NumPy / PyTorch snippet with reveal tags)
Slide 13: ⏸️ "Your Turn" Conceptual Challenge (Problem box + pause cue)
Slide 14: Challenge Solution (Left card: reasoning; Right card: geometric check)
Slide 15: Chapter Takeaways & Summary Card
Slide 16: Next Steps & Link to Deep Dive (Call to action to read premium.md)
```

---

## 3. Blueprint for `premium.md` (Member Deep Dive Deck)

The premium masterclass is designed for serious students and engineers who want **mastery**. It leaves no hand-waving gaps: every assertion is proven, every edge case is inspected, and every algorithm is traced in code.

### Canonical Slide Sequence (40–80+ Slides)

```text
Section 1: Foundations & Motivation (Slides 1–8)
  - Member welcome, chapter context, and rigorous prerequisites
  - Comprehensive roadmap covering the 4 major modules of the chapter
  - Formal definitions with complete mathematical rigor

Section 2: Rigorous Derivations & Full Proofs (Slides 9–25)
  - Theorem 1: Full step-by-step proof (using View 2/View 3 decomposition)
  - Geometric lemmas and algebraic inequalities
  - Edge cases, boundary degeneracies, and counterexamples

Section 3: Visual & Numerical Mechanics (Slides 26–40)
  - High-precision geometric diagrams
  - Dedicated narrated animation slides (Manim clips demonstrating dynamics)
  - Step-by-step manual calculation with real matrices/vectors

Section 4: Production AI/ML Engineering & Code (Slides 41–55)
  - Production PyTorch implementation from scratch (custom autograd layers)
  - Numerical stability analysis (condition numbers, floating-point drift)
  - Memory footprints, CUDA tensor layouts, and GPU wall-clock benchmarks

Section 5: End-to-End Project Walkthrough (Slides 56–65)
  - Walkthrough of the chapter's companion notebook (`code/proj.ipynb`)
  - Real-world dataset experiments (e.g. Palmer Penguins, GPT-2 token embeddings)
  - Training dynamics, loss curves, and diagnostic visualizations

Section 6: Tri-Track Exercise Walkthroughs (Slides 66–75+)
  - Problem 1: Pen-and-paper mathematical derivation + complete solution
  - Problem 2: NumPy vectorized algorithm challenge + optimized solution
  - Problem 3: PyTorch deep learning architecture challenge + code solution
  - Concluding synthesis and bridge to the next chapter
```

---

## 4. Marp Headers and Visual Layout Rules

Both decks live in `chapterN-slug/ppt/`. They share clean, high-contrast, modern styling.

### Frontmatter Contracts

#### `slides.md`
```markdown
---
marp: true
theme: default
paginate: true
size: 16:9
math: katex
title: "Math4AI - Chapter 3: Subspaces and Orthogonality"
author: "Fuheng Wu"
header: "Math4AI · Chapter 3: Subspaces and Orthogonality"
footer: "Fuheng Wu · 2026"
---
```

#### `premium.md`
```markdown
---
marp: true
theme: default
paginate: true
size: 16:9
math: katex
title: "Math4AI - Chapter 3: Premium Deep Dive (Member Exclusive)"
author: "Fuheng Wu"
header: "Math4AI · Chapter 3: Premium Masterclass [📘 math4ai.org](https://math4ai.org)"
footer: "Fuheng Wu · Member Exclusive Masterclass"
---
```

### The 10 Inviolable Layout Rules

1. **Plain Figures**: Images (`img.fig`) sit directly on the slide background without decorative shadows, borders, or background cards.
2. **Aspect Ratio Preservation**: Always size images using `style="max-height: 380px; width: auto;"` (or `max-width: 100%`). Never set both fixed width and height. Geometric plots must have equal aspect ratios (`ax.set_aspect('equal')`) in Python so circles do not stretch into ellipses.
3. **Equal-Height Top-Aligned Cards**: Multi-column cards must be wrapped in `<div class="cols cols-2">` (or `cols-3`). Cards stretch to equal height automatically; never hardcode individual card heights.
4. **Left-Aligned Box Content**: Headings, lists, and prose inside `.card`, `.blue-box`, and `.amber-box` must be left-aligned. Center alignment is reserved solely for standalone figures or title lines.
5. **No Overlapping Boxes**: Maintain at least 14px vertical clearance between cards and callout boxes using CSS utility classes (`mt-6`, `mb-8`).
6. **Protect the Footer Band**: The bottom 40px (y > 680 in 720p canvas) is reserved for the running footer and page numbers. Nothing may intrude into this zone.
7. **One Concept Per Card**: When speaker notes narrate a two-part comparison ("on the left... on the right..."), place each part into its own distinct `.card`.
8. **Give Crowded Figures Their Own Slide**: If a diagram shrinks below 200px tall to fit next to text, split the slide into two: text on the first, full-size diagram on the second.
9. **Separate Math from Code**: Do not cram large display math equations and 15 lines of code into a single slide.
10. **Problem Slide Template**: For interactive "Your Turn" slides, use an amber box with a pause icon, followed immediately by the step-by-step solution slide:
    ```markdown
    ---
    ## ⏸️ Your Turn: Verify the Null Space
    
    <div class="amber-box">
    Find a basis for the null space of matrix $A$:
    $$A = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$$
    </div>
    
    <!-- speaker-notes:
    Look at the matrix in the amber box. Pause the video now, and try it yourself. When you are ready, continue, and we will solve it together.
    -->
    ```

---

## 5. Speaker Notes Crafting Guide (CosyVoice TTS)

The speaker notes in HTML comments (`<!-- speaker-notes: ... -->`) are **the voice of the instructor**. In Peanutbook's automated video pipeline, these notes are synthesized directly into spoken narration via **CosyVoice**.

### Rule 1: The "Teacher in the Room" Voice
Narration must guide the viewer's eyes across the slide layout:
* **Open with a pointing gesture**: *"Look at the left card first."*, *"Now turn to the right card."*, *"Read the blue box at the bottom."*
* **Describe figures with shapes and colors**: *"The solid blue arrow represents the column space, while the dashed red arrow marks the left null space."*
* **State equation location before meaning**: *"Look at the displayed equation in the middle card: the rank plus the nullity equals the number of columns."*

### Rule 2: 100% Spoken English (No Raw Math Symbols or Digits)
The TTS engine cannot pronounce raw LaTeX code (`\mathbf{x}`, `\sum_{i=1}^n`) or bare numbers reliably. You must transcribe all symbols into natural spoken English:

| Slide Text | Incorrect Speaker Note | Correct Speaker Note |
| :--- | :--- | :--- |
| $\mathbf{x} \in \mathbb{R}^N$ | `x in R^N` | "vector x in R N" (or "the N-dimensional input vector x") |
| $A^\top$ | `A^T` | "A transpose" |
| $\sum_{i=0}^{N-1} x_i$ | `sum of x_i` | "the sum of x sub i, from i equals zero to N minus one" |
| $\|\mathbf{v}\|_2 = 1$ | `||v||_2 = 1` | "the L two norm of vector v equals one" |
| $\nabla_{\boldsymbol\theta} \mathcal{L}$ | `grad theta L` | "nabla theta of the loss" (or "the gradient of the loss with respect to theta") |
| $42$ | `42` | "forty-two" |
| $-0.5$ | `-0.5` | "negative zero point five" |
| $\lambda$ | `\lambda` | "lambda" |

### Rule 3: Progressive Reveal Tags (`[show:]`)
You can synchronize slide element animations with the audio narration using step tags:

```markdown
<!-- speaker-notes:
- [show: .card-left]:
  Look at the left card. The column space contains all possible outputs of the transformation.
- [show: .card-right]:
  Now look at the right card. The null space holds all input directions that collapse to zero.
-->
```

For code blocks, reveal line by line:
```markdown
<!-- speaker-notes:
- [show: code 1-2]:
  First, we initialize the input matrix A and target vector y.
- [show: code 3]:
  Next, we solve the normal equations using PyTorch's linear solve function.
-->
```

---

## 6. Embedding Animated Video Clips (`ppt/anim/`)

Static slides can fall short when explaining dynamic transformations (e.g. Gram-Schmidt sweeps, gradient descent flows, or SVD rotations).

Peanutbook allows embedding dedicated, narrated video clips generated via **Manim** or **Matplotlib**:

```text
chapterN-slug/ppt/anim/
├── my_animation.py         # Manim or Matplotlib Python script
└── my_animation.mp4        # Rendered 1080p MP4 clip
```

In your slide deck:
```markdown
---
## Visualizing the Gram–Schmidt Process

<!-- video: anim/gram_schmidt.mp4 -->

<!-- speaker-notes:
Watch how the first vector is normalized onto the unit circle. Then the second vector is projected onto the first, and its residual is extracted to form a perfectly orthogonal pair.
-->
```

The video engine (`slides_video.py`) will automatically:
1. Play the animation smoothly on the slide canvas.
2. Synchronize audio narration with the clip.
3. Freeze on the final frame if the audio narration continues after the clip finishes.

---

## 7. Quality Audit & Build Verification

Before publishing decks or generating final lecture MP4s, run the machine-automated audit pipeline:

```bash
# 1. Audit visual layout (equal card heights, no box overlaps, footer clearance)
python .agents/skills/slide-layout/scripts/check_layout.py chapterN/ppt/slides.md
python .agents/skills/slide-layout/scripts/check_layout.py chapterN/ppt/premium.md

# 2. Audit speaker notes for TTS compliance (catches raw symbols, unpronounceable math, raw digits)
python .agents/skills/speaker-notes/scripts/ttscheck.py chapterN/ppt/slides.md
python .agents/skills/speaker-notes/scripts/ttscheck.py chapterN/ppt/premium.md

# 3. Render HTML presentation slides
bubble-slides render chapterN/ppt/slides.md
bubble-slides render chapterN/ppt/premium.md

# 4. Generate final broadcast-quality MP4 videos with TTS voiceover
bubble-slides video chapterN/ppt/slides.md    # Outputs out/chapterN.mp4
bubble-slides video chapterN/ppt/premium.md   # Outputs out/chapterN_premium.mp4
```

