# phantom

<p align="center">
    <em>A tray application that prevents a computer from becoming idle.</em>
</p>

<p align="center">
    <a href="build.zig.zon"><img alt="zig" src="https://img.shields.io/badge/zig-0.17.1%2B-blue.svg?style=flat-square"></a>
    <a href="build.zig"><img alt="platform" src="https://img.shields.io/badge/platform-windows%20%7C%20linux-blue.svg?style=flat-square"></a>
    <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square"></a>
</p>

<br>

phantom moves the mouse pointer by a small random offset every ten seconds while it is active. Idle timers and presence indicators treat a lack of input as absence, even while a long build or transfer is running. The application can be toggled with Ctrl+Alt+M or from the tray menu.
