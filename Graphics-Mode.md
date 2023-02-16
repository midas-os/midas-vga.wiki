# Basics
This section of the Wiki covers the basics of using Graphics Mode, if you haven't already learnt how to initialize the library check out the [Getting Started Guide](https://github.com/midas-os/midas-vga/wiki/Getting-Started)!<br>
<br>
## Rendering an empty rectangle
Rectangles are one of the most common shapes, and rendering them is essential for a graphics library.<br>
As expected, ``midas_vga`` has a simple method to render hollow and filled rectangles.<br>

```rs
// Include required files
use midas_vga::graphics;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize the graphic mode
    graphics::init();

    // Draw square at (10, 10) with a size of (50, 50)
    graphics::draw_rect((10, 10), (50, 50), Color16::Blue);
}
```

## Rendering a filled rectangle
The code above renders a square at position (10, 10) and size (50, 50).<br>
Unfortunately the square is hollow, but we can change that!<br>
```rs
// Include required files
use midas_vga::graphics;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize the graphic mode
    graphics::init();

    // Draw filled square at (10, 10) with a size of (50, 50)
    graphics::draw_rect_filled((10, 10), (50, 50), Color16::Blue);
}
```

Now we can render a filled square, but this comes at the cost of slower execution.<br>
This is something to look out for when using any function ending with "filled", they might let you render a solid shape, but at a significant performance cost.<br>

## To be continued!