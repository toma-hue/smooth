# Smooth

A floating bar that replaces the Windows 11 taskbar, Start, Alt+Tab and quick settings. Written in Rust.

**[Download Smooth-Setup.exe](https://github.com/toma-hue/smooth/raw/main/Smooth-Setup.exe)** and open it. The file is not signed, so Windows may warn you.

![The bar](img/bar.png)

| Start | Quick settings | Setup |
|---|---|---|
| ![Start](img/start.png) | ![Quick settings](img/quick.png) | ![Setup](img/setup.png) |

- Stays like a taskbar, or slides away under maximized windows: *Settings → Bar → Hide by itself*.
- Liquid glass over the wallpaper: the arrow next to Brightness, then **Glass**.
- Starts right after you sign in.

To remove it, use *Installed apps* in Windows.

## Build

```
cargo build --release
```

## License

[GPL-3.0](LICENSE). A modified version of [fursonek/smooth](https://github.com/fursonek/smooth), changed in December 2026.
