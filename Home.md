# 📖 Tenuto v2.1.1 Official Wiki

Welcome to the Tenuto Wiki. Tenuto is a declarative, domain-specific language (DSL) and high-performance Rust compiler (`tenutoc`) designed to be the **HTML of Music**. It bridges the gap between visual engraving (MusicXML/Sheet Music) and mechanical execution (MIDI) by treating music as pure, semantic data.

## 📑 Table of Contents
1. [Core Philosophy](#1-core-philosophy)
2. [Language Crash Course (v2.1 Syntax)](#2-language-crash-course-v21-syntax)
3. [The Three Cognitive Engines](#3-the-three-cognitive-engines)
4. [Advanced Polyphony & Macros](#4-advanced-polyphony--macros)
5. [Compiler Architecture & Pipeline](#5-compiler-architecture--pipeline)
6. [The Rebarring & Spelling Engines](#6-the-rebarring--spelling-engines)
7. [CLI Usage & Output Formats](#7-cli-usage--output-formats)

---

## 1. Core Philosophy

Tenuto was built to solve the "Verbosity Crisis" of XML-based music formats and the "Semantic Data Loss" of MIDI. It does this through three architectural pillars:

1.  **Ontological Separation:** You define the *physics* of an instrument (tuning, patches, keyswitches) separately from the *logic* of the music (pitches, rhythms).
2.  **Contextual Inference ("Sticky State"):** Like a human reading sheet music, the compiler remembers the last duration and octave you wrote. `c4:4 d e` perfectly infers that `d` and `e` are also quarter notes in octave 4.
3.  **Rational Temporal Arithmetic:** Time is evaluated using exact fractions (ℚ). A triplet remains mathematically $\frac{1}{3}$, preventing floating-point quantization drift.

---

## 2. Language Crash Course (v2.1 Syntax)

The Tenuto syntax is clean, robust, and mathematically deterministic. In v2.1, all data-maps use the `@{}` sigil, and all polyphonic blocks use the `<[]>` sigil.

### The Basic Skeleton
Every Tenuto file requires a root block and three distinct phases: **Meta**, **Definitions**, and **Measures**.

```tenuto
tenuto "2.1" {
  %% 1. GLOBAL META
  meta @{ 
    title: "Nocturne", 
    tempo: 120, 
    key: "D", 
    time: "4/4" 
  }

  %% 2. DEFINITIONS (The Physics)
  def pno "Piano" style=standard patch="gm_piano"
  
  %% 3. THE LOGIC (The Music)
  measure 1 {
    %% Explicit pitch (c4), explicit duration (:4). 
    %% d, e, and f "stick" to octave 4 and :4 duration!
    pno: c4:4 d e f | 
  }
}
```

---

## 3. The Three Cognitive Engines

Tenuto adapts to how different instrumentalists think. You declare the `style` of an instrument in its `def` block.

### `style=standard` (Scientific Pitch)
Evaluates standard pitches (`c4`, `f#5`). Also natively handles microtonality using specific suffixes:
*   `qs`: Quarter-Sharp
*   `qf`: Quarter-Flat
*   `tqs` / `tqf`: Three-Quarter Sharp/Flat
*   *Example:* `vln: c4qs:4`

### `style=tab` (Tablature)
Evaluates physical string and fret coordinates, mathematically deriving the pitch based on the instrument's `tuning` array.
*   *Format:* `Fret-String` (String 1 is the highest/thinnest string).
*   *Example:* `gtr: 0-6:4 2-5` (Open low E, 2nd fret A string).

### `style=grid` (Percussion Mapping)
Evaluates arbitrary mapped keystrokes into MIDI percussion triggers.
*   *Definition:* `def drm "Kit" style=grid map=@{ k: [0, 36], s: [2, 38] }`
*   *Example:* `drm: k:4 s k s` (A standard rock beat).

---

## 4. Advanced Polyphony & Macros

### Polyphony (Voice Brackets)
When a single instrument plays multiple independent rhythmic lines (e.g., Piano Left/Right hand, or drum kit limbs), use V2.1 Voice Brackets `<[ ]>`.

```tenuto
measure 1 {
  pno: <[
    v1: c5:4 d e f |  %% Primary voice inherits global sticky state
    v2: c3:1       |  %% Secondary voice resets to default isolate state
  ]>
}
```
*Note: In `--strict` mode, the compiler guarantees that `v1` and `v2` sum to the exact same tick duration, or it will throw an `E3002: Voice Sync Failure` error.*

### Preprocessor Macros & Variables
You can define variables and reusable musical motifs. Macros can be dynamically transposed by appending `+N` or `-N` semitones.

```tenuto
var my_vol = 80
macro Motif(root) = { $root:8 d e f }

measure 1 {
  %% Calls the Motif starting on C4, transposes it up 2 semitones (to D4), and applies volume
  vln: $Motif(c4)+2.vol($my_vol) |
}
```

---

## 5. Compiler Architecture & Pipeline

The `tenutoc` reference compiler is written in Rust and executes in 6 distinct, modular phases.

1.  **Lexer (`logos`):** Transforms UTF-8 text into a flat stream of Tokens. Native DFA regex traps invalid comments and domain-specific primitives instantly.
2.  **Parser (`chumsky`):** A strictly deterministic LL(1) parser. Uses safe peek-guards to prevent infinite loops and `ariadne` to print beautiful context-aware error messages. Outputs the AST.
3.  **Preprocessor:** Inlines `$macros`, dynamically injects `$variables`, and resolves logic targets.
4.  **Inference Engine (IR):** The heart of the compiler. Unrolls the relative "Sticky State" into a flat, absolute timeline of `AtomicEvent`s. Tuplet ratios are baked into the IR here.
5.  **Visual Translation (Rebar & Spelling):** Bridges the gap between MIDI physics and graphical sheet music (See Section 6).
6.  **Backend Exporters (`xml` & `midi`):** Serializes the data into standard interchange formats.

---

## 6. The Rebarring & Spelling Engines

Introduced in v2.1.1, these two engines act as an embedded "Music Theory AI," translating raw math into professional typography.

### The Spelling Engine (`tenutoc::spelling`)
*   **The Line of Fifths:** When an event lacks an explicit spelling (e.g., Tablature), the engine algorithmically derives whether MIDI `61` should be written as `C#` or `Db` based on the active `Key Signature`.
*   **Accidental State Machine:** Follows Elaine Gould's *Behind Bars* engraving rules. It tracks accidentals per-octave, resets memory perfectly at every barline, and forces explicit natural signs (`♮`) when cancelling a previous accidental.

### The Rebarring Engine (`tenutoc::rebar`)
*   **The Guillotine:** Sheet music requires discrete visual measures. If you write a 4-beat note on beat 3 of a 4/4 measure, the Guillotine mathematically slices the note across the barline, creating two notes connected by a `<tie>` tag.
*   **The Void Filler:** If a measure is left chronologically empty, the engine automatically pads the exact remaining tick-space with explicit `<rest/>` events, guaranteeing flawless layout in rendering software.

---

## 7. CLI Usage & Output Formats

The Tenuto CLI dynamically routes output based on the extension you request.

### Basic Compilation
```bash
# Compile to Standard MIDI 1.0 (Hardware / Audio execution)
tenutoc --input score.ten --output render.mid

# Compile to MusicXML 4.0 (Sheet Music interchange)
tenutoc --input score.ten --output score.musicxml
```

### Strict Mode
For archival files or CI/CD validation, use `--strict`. This disables the compiler's auto-recovery features, forcing explicit logic resets at barlines and ensuring mathematically perfect polyphonic synchronization.
```bash
tenutoc --input score.ten --strict
```

### Opening MusicXML Output
MusicXML files generated by Tenuto can be immediately drag-and-dropped into:
*   **MuseScore 4**
*   **Dorico**
*   **Sibelius**
*   **Soundslice** (Web Viewer)

*(Next up on the Roadmap: Phase V - The Language Server Protocol (LSP) for native VS Code integration!)*