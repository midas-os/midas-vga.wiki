# Initializing the library
To get started with ``midas-vga`` you'll have to add it to your Rust Project.<br>
Add the following text into your ``Cargo.toml`` file:
```cargo
[dependencies]
midas-vga = "0.1.1"
```
Afterwards, open a file such as ``main.rs`` and initialize the graphics or text mode.<br>
This can be done with the following code:

Graphics Mode:
```rs
// Include Graphics File from midas_vga
use midas_vga::graphics;

// Main function
fn main() {
    // Initialize the graphics mode
    graphics::init();
}
```

Text Mode:
```rs
// Include Text File from midas_vga
use midas_vga::text;

// Main function
fn main() {
    // Initialize the text mode
    text::init();
}
```

When you run your code you'll see that your emulator, for example qemu, will display a window emulating a 640x480 (Graphics Mode) or 80x25 (Text Mode) vga buffer.<br>
In this window you can display various things depending on which mode you picked.