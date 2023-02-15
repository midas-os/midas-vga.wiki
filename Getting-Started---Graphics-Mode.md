# Initializing the library
To get started with ``midas-vga`` you'll have to add it to your Rust Project.<br>
Add the following text into your ``Cargo.toml`` file:
```cargo
[dependencies]
midas-vga = "0.1.1"
```
Afterwards, open a file such as ``main.rs`` and initialize the graphics mode.<br>
This can be done with the following code:
```rs
// Include Graphics File from midas_vga
use midas_vga::graphics;

// Main function
fn main() {
    // Initialize the graphics mode
    graphics::init();
}
```
When you run your code you'll see that your emulator, for example qemu, will display a 640x480 window.<br>
In this window you can display sprites, text, shapes and more!<br>

# Rendering something
In order to actually get something onto the screen we'll have to specify that in our program.<br>
We can render a rectangle using one of the built-in functions in ``midas_vga::graphics``, ``draw_rect``.<br>
An example program that renders a 300x300 square looks like this:
```rs
// Include Graphics File & Color File from midas_vga and vga library
use midas_vga::graphics;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize the graphics mode
    graphics::init();

    // Draw Rectangle at (0,0) with size (300,300) and white color
    graphics::draw_rect((0, 0), (300, 300), Color16::White);
}
```
Here we start off with initializing a 640x480 VGA window and then drawing a white square on it. The square has a start position of (0, 0) and a size of (300, 300)