# UEFI GOP

The UEFI Graphics Output Protocol is a cross-platform abstraction which allows the developer to access graphics output devices. While providing no 3D acceleration and only limited 2D acceleration, the GOP can be used for drawing the GUI of a UEFI application until more advanced drivers are loaded.

The GOP *can* be used after `exit_boot_services` is called. It is meant to replace the classic [VGA](https://en.wikipedia.org/wiki/Video_Graphics_Array) drivers with a new architecture which fixes some of their issues:

- allows multiple graphics devices to work at the same time, [VGA arbitration](https://www.kernel.org/doc/html/v4.16/gpu/vgaarbiter.html) is unnecessary.

- works on all platforms: x86, x86_64, ARM, AArch64, etc., assuming the appropriate drivers and hardware support is present.

- supports all imaginable resolutions: unlike VGA, which only supports certain [VESA video modes](https://en.wikipedia.org/wiki/VESA_BIOS_Extensions)

- eliminates the need for a [video BIOS expansion ROM](https://en.wikipedia.org/wiki/Video_BIOS) which runs in 16-bit mode.

- exposes hardware-accelerated blitting where supported.

## Obtaining a handle

To retrieve a handle implementing this protocol, you can use `uefi_utils::proto::find_protocol`.

The GOP's module in this crate is `uefi::proto::console::gop::GraphicsOutput`.

For example:

```rust
if let Some(mut gop_proto) = uefi_utils::proto::find_protocol::<GraphicsOutput>() {
    // obtain a reference to the interface the handle implements
    let gop = unsafe { gop_proto.as_mut() };

    // draw some graphics ...
}
```

Alternatively, you can use the Boot Services `locate_handle` and `handle_protocol` to locate and obtain a reference to a GOP.

There should be one GOP implementation for every output (display) of the computer.

## Drawing to screen

The UEFI GOP exposes two simple abstractions for drawing graphics:

- a `frame buffer` which represents the graphics card's back buffer allocated for a certain display.

- a `blt` (**bl**ock **t**ransfer) function which can do high-speed memory copy between the frame buffer and itself, or to and from some other buffers.

The frame buffer is a linear array of pixels in a certain format. It has a width and height. It also has a stride (also known as a pitch), which represents the number of bytes a line of the frame buffer has.

In theory, a row of the frame buffer should only have `width * size_of(Pixel)` bytes, but for alignment purposes, the stride might be bigger.

## Blitting

On certain hardware, the frame buffer is in a opaque format, or cannot be accessed by the CPU. In those cases, it is not possible to draw directly to the frame buffer. You must draw to another buffer with a known pixel format, and then submit a blit command to copy that buffer into the back buffer.

Blitting can also copy a rectangle from the frame buffer to another rectangle in the frame buffer, or move data out of the frame buffer into a CPU-visible buffer. It can also do very fast color fills. The source and destination rectangles are always the same size: no stretching / squashing will be done.

## Animations

UEFI does not mention if double buffering is used, nor how often the frame buffer gets sent to the screen, but it's safe to assume that the graphics card will re-draw the buffer at around the monitor's refresh rate. You will have to implement your own double buffering if you want to avoid tearing with animations.