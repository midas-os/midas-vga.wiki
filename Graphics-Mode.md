# Basics
This section of the Wiki covers the basics of using Graphics Mode, if you haven't already learnt how to initialize the library check out the [Getting Started Guide](https://github.com/midas-os/midas-vga/wiki/Getting-Started)!<br>
<br>
## Rendering an empty rectangle
Rectangles are one of the most common shapes, and rendering them is essential for a graphics library.<br>
As expected, ``midas_vga`` provides a simple way to render them.<br>

```rs
// Include required files
use midas_vga::graphics::*;
use midas_vga::shapes::*;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize graphics mode
    init();

    // Create rectangle
    let rectangle = Shape::rectangle((0, 0), (100, 100));

    // Draw rectangle
    draw_shape(&rectangle, Color16::White);
}
```

## Rendering a filled rectangle
The code above renders a square at position (10, 10) and size (50, 50).<br>
Unfortunately the square is hollow, but we can change that!<br>
```rs
// Include required files
use midas_vga::graphics::*;
use midas_vga::shapes::*;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize graphics mode
    init();

    // Create rectangle
    let rectangle = Shape::rectangle((0, 0), (100, 100));

    // Draw rectangle
    draw_shape_filled(&rectangle, Color16::White);
}
```

Now we can render a filled rectangle, but this comes at the cost of slower execution.<br>
This is something to look out for when using any function ending with "filled", they might let you render a solid shape but at a significant performance cost.<br>

## Advanced rectangle functions
If you want to center a rectangle on the screen, we can do that by using ``midas_vga::math``!<br>
Example Code:
```rs
// Include required files
use midas_vga::graphics::*;
use midas_vga::math::*;
use midas_vga::shapes::*;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize graphics mode
    init();

    // Calculate rectangle start and end points
    let rect_size = (100, 100);
    let rect_start = calculate_centered_rect(rect_size);
    let rect_end = calculate_rect_end_point(rect_start, rect_size);
    
    // Create rectangle
    let rect = Shape::rectangle(rect_start, rect_end);

    // Draw rectangle
    draw_shape(&rect, Color16::White);
}
```

## Let's draw a circle!
Like with the rectangle, we can use the shape class to construct a circle!<br>
Example code:
```rs
// Include required files
use midas_vga::graphics::*;
use midas_vga::shapes::*;
use vga::colors::Color16;

// Main function
fn main() {
    // Initialize graphics mode
    init();

    // Create circle at (320, 240) with a radius of 100
    let circle = Shape::circle((320, 240), 100);

    // Draw circle
    draw_shape(&circle, Color16::White);
}
```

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