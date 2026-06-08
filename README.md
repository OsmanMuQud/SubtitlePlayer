# 🎭 Theater Subtitle Player Pro

An elegant, distraction-free, and fully client-side web application designed specifically for live theater operators, stage managers, and rehearsal cueing.

This tool is built as a single, self-contained `index.html` file requiring zero complex setup, databases, or local installation. It is completely operational offline—making it perfect for theatrical venues, backstage booths, and rehearsal spaces with unstable internet connections.

---

## ✨ Key Features

### 🎬 Adaptive, Low-Distraction UI
* **Cinematic Focus:** Designed with deep-space dark backdrops to minimize eye strain and light spill in darkened theater environments.
* **Responsive Layout:** Seamlessly transitions between mobile devices, tablets, and widescreen desktop monitor displays.
* **Auto-Collapsing Controls:** Hide the entire configuration dock with a single click or keystroke (`C`) to leave only the glowing dialogue track visible.

### ⏱️ Live Sync Calibration & Layout Controls
* **Time Offset Adjustment:** Calibrate timings on the fly (by increments of $\pm 0.5\text{s}$) to easily sync pre-timed script tracks with live, breathing human performances.
* **Dynamic Font Resizing:** Scale subtitle text instantly between $50\%$ and $250\%$ to optimize visibility for different sightlines, screen sizes, or seating distances.
* **Color Customization:** Pick high-visibility colors (Amber, White/Black, Green, Cyan) that best contrast with the background.
* **Smart Contrast Engine:** Toggling to the Light theme dynamically transforms "White" subtitle text to a deep high-contrast black (`#09090b`) to maintain legibility.

### 📜 Interactive Script Navigator
* **Script Flow Mode:** Swap the screen into scrollable script mode to see past, present, and future lines.
* **Instant Seek-to-Dialogue:** Tap or click any script line in the scrollbox to instantly leap to that point on the playback timeline.
* **Instant Text Search:** Find specific lines or scenes on the fly with a real-time dialogue filter bar.

---

## ⌨️ Operator Keyboard Shortcuts

To ensure fast, low-latency control during live performances, the player can be entirely operated via hotkeys:

| Key Binding | Action |
| :--- | :--- |
| **Spacebar** | Toggle Play / Pause timeline |
| **← / →** | Nudge playback timeline backward / forward ($1\text{s}$) |
| **Shift + ← / →** | Nudge playback timeline backward / forward ($5\text{s}$) |
| **S** | Toggle between Cinema View and Script Flow Navigator |
| **C** | Hide / Show the bottom Command Dock |
| **[ / ]** | Decrease / Increase subtitle font size |
| **- / =** | Delay or Advance time offset lag ($0.5\text{s}$) |
| **Esc** | Close any open modal / popup dialogs |

---

## 🚀 Getting Started

Because the application is entirely client-side, launching it is incredibly straightforward:

1. Download the `index.html` file.
2. Double-click the file to open it in any modern web browser (Safari, Chrome, Firefox, Edge).
3. Tap **Load Subtitles** to begin!

### Subtitle Import Options:
* **Option 1:** Drag & drop any `.srt` or `.vtt` file directly into the upload dropzone.
* **Option 2:** Paste raw subtitle text tracks directly into the built-in clipboard text board.
* **Option 3:** Use the built-in **Interactive Demo** (featuring timed lines from Shakespeare's *Hamlet*) to test the synchronization, scroll speeds, and theme configurations immediately.

---

## 🛠️ Parsing Specifications

The built-in timeline parser is highly robust and automatically cleans style/markup tags (like HTML tags) while accepting both SRT and VTT standard timestamp formats:

```srt
1
00:01:20,500 --> 00:01:23,200
PROTAGONIST: This is how your subtitle text will appear.
```

## 📄 License
This project is open-source. Feel free to modify, adapt, or host this single-file utility for your theater productions and rehearsals!
