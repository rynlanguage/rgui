# rgui

Immediate-mode GUI library for **Ryn** (`egui`-inspired, zero-GC, rounded anti-aliased widgets, built directly on `std::canvas`).

## Features
- **Modern themes:** `Theme::dark()`, `Theme::midnight()`, `Theme::light()`
- **Anti-aliased primitives:** rounded rectangles, vertical gradients, soft shadows, AA circles
- **Immediate-mode widgets:**
  - Layout: `begin_panel` / `end_panel`, `begin_window` / `end_window` (draggable), `begin_row` / `end_row`, `begin_columns` / `next_column` / `end_columns`, `collapsing`, `separator`, `spacing`, `status_bar`
  - Display: `heading`, `label`, `muted`, `badge`, `key_value`, `progress`, `spinner`, `sparkline`, `bar_chart`, `tooltip`, `toast`
  - Controls: `button`, `primary_button`, `danger_button`, `checkbox`, `radio`, `toggle`, `slider`, `slider_i32`, `stepper`, `cycle`, `selectable`, `tabs`, `text_edit`, `color_picker`

### Your own window

`Ui::open` creates its own window. To draw rgui inside a window the application opened, attach the UI to it
instead: the application draws its own content into `gui.fb` after `begin_frame` (before the widgets), and
rgui presents everything into that one window. Input arrives through the `Ui` (`mouse_x`, `key_down`, …).
`close` then frees the framebuffers but does not close the window — close it with `gui.window.close()`.

```ryn
use rgui::ui
use rgui::draw
use rgui::theme
use std::window

fun main() {
    win := window::open("My App", 880, 600)
    mut gui := ui::Ui::attach(win)
    while gui.begin_frame() {
        draw::fill_circle(gui.fb, gui.bw, gui.bh, 200, 200, 30, theme::rgb(99, 132, 255))
        gui.begin_panel("Settings", 20, 20, 320, 200)
        // widgets...
        gui.end_panel()
        gui.end_frame()
    }
    gui.close()
    gui.window.close()
}
```

See `examples/shared_window.ryn` for a runnable version (app drawing + widgets in one window).

### Your own swapchain

When the application presents by itself — its own back buffer, a Vulkan swapchain image, a texture upload —
rgui can render straight into that buffer with no rgui framebuffer and no rgui present at all:
`Ui::attach_framebuffer(fb, width, height)` draws into the caller's ARGB pixels directly (`end_frame` does
not present; `close` does not free them). `Ui::external(width, height)` is the same idea with rgui's own
framebuffer that the caller composites itself. In both modes there is no window behind the `Ui`: `begin_frame`
always succeeds and input is what the caller writes into the Ui fields (`mouse_x`, `mouse_down`, `key_curr`,
`typed_chars`) before the frame. See `examples/swapchain.ryn`.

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
