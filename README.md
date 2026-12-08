# rgui

Immediate-mode GUI library for **Ryn** (`egui`-inspired, zero-GC, rounded anti-aliased widgets, built directly on `std::canvas`).

## Features
- **Modern themes:** `Theme::dark()`, `Theme::midnight()`, `Theme::light()`
- **Anti-aliased primitives:** rounded rectangles, vertical gradients, soft shadows, AA circles
- **Immediate-mode widgets:**
  - Layout: `begin_panel` / `end_panel`, `begin_window` / `end_window` (draggable), `begin_row` / `end_row`, `begin_columns` / `next_column` / `end_columns`, `collapsing`, `separator`, `spacing`, `status_bar`
  - Display: `heading`, `label`, `muted`, `badge`, `key_value`, `progress`, `spinner`, `sparkline`, `bar_chart`, `tooltip`, `toast`
  - Controls: `button`, `primary_button`, `danger_button`, `checkbox`, `radio`, `toggle`, `slider`, `slider_i32`, `stepper`, `cycle`, `selectable`, `tabs`, `text_edit`, `color_picker`

## Quick Start
```ryn
use rgui::ui

fun main() {
    mut gui := ui::Ui::open("My App", 640, 480)
    mut vsync := true
    mut speed := 50.0
    mut name: String = "Orbital"

    while gui.begin_frame() {
        gui.begin_panel("Settings", 20, 20, 320, 340)
        gui.heading("Controls")
        gui.text_edit("Name...", &mut name)
        gui.checkbox("VSync", &mut vsync)
        gui.slider("Speed", &mut speed, 0.0, 100.0)
        when gui.primary_button("Apply") {
            echo "Applied {name}!"
        }
        gui.end_panel()
        gui.status_bar("Ready", "Speed: {speed as i32}")
        gui.end_frame()
    }
}
```
