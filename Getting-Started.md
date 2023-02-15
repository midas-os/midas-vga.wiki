# Initializing the library
To get started with ``midas-vga`` you'll have to add it to your Rust Project.<br>
In order to do this add the following text to your ``Cargo.toml`` file:
```cargo
[dependencies]
midas-vga = "0.1.0"
```
From there on open up a file like ``main.rs`` and initialize graphics mode.<br>
This can be done with the following code:
```rs
use midas_vga::graphics;

fn main() {
    let mode = graphics::GraphicsMode::Graphics640x480x16;
    graphics::init(mode);
}
```
When you now run your code you'll see that your emulator, for example qemu, will display a 640x480 window.<br>
In this window you can draw sprites, text, shapes and more!<br>

# Rendering something
In order to actually get something printing onto the screen we'll have to specify that in our program.<br>
We can render a rectangle using one of the built-in functions of ``midas_vga::graphics`` called ``draw_rect``<br>
An example program that renders a 300x300 square looks like this:
```rs
use midas_vga::graphics;
use vga::colors::Color16;

fn main() {
    let mode = graphics::GraphicsMode::Graphics640x480x16;
    graphics::init(mode);
    graphics::draw_rect((0, 0), (300, 300), Color16::White);
}
```
Here we start off with initializing a 640x480 VGA window and then drawing a white square on it. The square has a start position of (0, 0) and a size of (300, 300)