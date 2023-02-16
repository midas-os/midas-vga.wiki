# Basics
This section of the Wiki covers the basics of using Graphics Mode, if you haven't already learnt how to initialize the library check out the [Getting Started Guide](https://github.com/midas-os/midas-vga/wiki/Getting-Started)!<br>
<br>
## Rendering an empty rectangle
Rectangles are one of the most common shapes, and rendering them is essential for a graphics library.<br>
As expected, ``midas_vga`` has a simple method to render them.<br>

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
This is something to look out for when using any function ending with "filled", they might let you render a solid shape but at a significant performance cost.<br>

## Advanced rectangle functions
If you want to center a rectangle on a screen just using its size you can use the ``draw_centered_rect`` function.
Example Code:
```rs
// Include required files
use midas_vga::graphics;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize the graphic mode
    graphics::init();

    // Draw filled square in the center of screen with size (50, 50)
    graphics::draw_centered_rect((50, 50), Color16::Blue);
}
```

## What about circles?
We can draw rectangles, but what about another common shape? The circle.<br>
Luckily ``midas_vga`` provides an easy way to draw them!<br>
You can use the following function to draw a circle:
```rs
// Include required files
use midas_vga::graphics;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize the graphic mode
    graphics::init();

    // Draw hollow circle at (10, 10) with a radius of 50
    graphics::draw_circle((10, 10), 50, Color16::Blue);
}
```

The same goes for drawing a filled circle, we just need to add the "_filled" suffix to the function to draw one!

## Drawing Text
### Function collection
Like with rectangles and circles ``midas_vga`` provides a collection of functions to draw text.<br>
The collection consists of the following functions:
```rs
write_str(position: Point<usize>, string: &str, color: Color16);
write_str_centered(bounds_start: Point<usize>, bounds_end: Point<usize>, string: &str, color: Color16);
write_str_centered_x(bounds_start: Point<usize>, bounds_end: Point<usize>, y: usize, string: &str, color: Color16);
write_str_centered_y(bounds_start: Point<usize>, bounds_end: Point<usize>, x: usize, string: &str, color: Color16);
```

### Implementations
```rs
todo!();
```