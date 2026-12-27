<p align="center">
  <img src="docs/banner.png" alt="Kalky" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Kalky/releases/latest"><img src="https://img.shields.io/badge/Linux-AppImage_·_.deb_·_.rpm_·_Arch-17161c?style=for-the-badge&labelColor=8fd6c1&logo=linux&logoColor=black" alt="Download for Linux"></a>
  <a href="https://github.com/Amariless/Kalky-source"><img src="https://img.shields.io/badge/Source_code-8fd6c1?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Kalky/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Kalky?label=version&color=8fd6c1" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Kalky/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Kalky.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-3d444d" alt="GPL 3.0 license">
  <img src="https://img.shields.io/badge/platform-Linux-3d444d" alt="Linux">
</p>

## What it is

Kalky is a calculator for Linux. It opens as a simple one, and everything an advanced calculator offers is one step away: scientific functions, statistics, number bases, conversions, graphs, equations, matrices, money and dates.

You write the whole calculation, with the keyboard or the keys on screen, and the result appears as you type. It is exact: `0.1 + 0.2` is `0.3`, and `1 ÷ 3 × 3` is `1`.

## Highlights

<table>
<tr>
<td width="25%"><img src="docs/01-look0.png" alt="Basic mode in the dark theme, with the result of 1249.90 times 3"></td>
<td width="25%"><img src="docs/02-graphs.png" alt="Graphs of a parabola and a sine wave"></td>
<td width="25%"><img src="docs/03-convert.png" alt="Converter with 250 millimetres in every unit of length"></td>
<td width="25%"><img src="docs/04-bases.png" alt="Number bases with 48879 in hexadecimal, decimal, octal and binary"></td>
</tr>
<tr>
<td valign="top"><b>Simple first.</b> Big keys, a live result and the exact fraction when there is one.</td>
<td valign="top"><b>Graphs.</b> Several functions at once. Drag to move, scroll to zoom.</td>
<td valign="top"><b>Converter.</b> 164 units of 21 kinds, and more than 160 currencies.</td>
<td valign="top"><b>Number bases.</b> 8 to 64 bits, signed or not, with bits you can click.</td>
</tr>
<tr>
<td><img src="docs/05-stats.png" alt="Statistics of a list of six numbers"></td>
<td><img src="docs/06-equation.png" alt="A quadratic equation with its two solutions"></td>
<td><img src="docs/07-money.png" alt="A tip shared between two people"></td>
<td><img src="docs/08-welcome.png" alt="The welcome, with four looks to choose from"></td>
</tr>
<tr>
<td valign="top"><b>Statistics.</b> A list of numbers, or pairs with regression.</td>
<td valign="top"><b>Equations and systems.</b> Every solution is checked. Matrices too.</td>
<td valign="top"><b>Money and dates.</b> Tip, discount, tax, loan, interest and time between dates.</td>
<td valign="top"><b>Four looks.</b> A native one, and three drawn after real calculators. Light, dark, or your desktop's colors.</td>
</tr>
</table>

<p align="center">
  <img src="docs/09-history.png" alt="Scientific mode in a wide window with the history open" width="100%">
</p>

The history stays open beside the calculator in wide windows. Click an earlier calculation to use it again.

<details>
<summary><b>Can I trust the results?</b></summary>
<br>

- Arithmetic with whole numbers, decimals and fractions is exact.
- For everything else, Kalky keeps track of the possible error and only shows digits it is sure of. When it cannot be sure, it says so.
- The tests compare thousands of random calculations with independent references, and you can [run them yourself](https://github.com/Amariless/Kalky-source#build).

Some conventions: `50 + 10%` is `55`, `-2^2` is `-4`, `2^3^2` is `512`, and `6÷2(1+2)` is `9`. Graphs always use radians. Equations show real solutions only.

</details>

<details>
<summary><b>Keyboard</b></summary>
<br>

| Key | Action |
|---|---|
| <kbd>Enter</kbd> or <kbd>=</kbd> | Calculate |
| <kbd>Esc</kbd> | Clear |
| <kbd>↑</kbd> <kbd>↓</kbd> | Earlier calculations |
| <kbd>Ctrl</kbd>+<kbd>1</kbd> … <kbd>Ctrl</kbd>+<kbd>0</kbd> | Change mode |
| <kbd>Ctrl</kbd>+<kbd>H</kbd> | History |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Functions and constants |
| <kbd>Ctrl</kbd>+<kbd>,</kbd> | Settings |

In a terminal, `kalky -e "sqrt(2)/3"` prints the result.

</details>

<details>
<summary><b>Privacy</b></summary>
<br>

Calculations and history stay on your computer. Kalky connects to the internet for two things only: exchange rates, when you open *Currency*, and a check for new versions, which you can turn off.

</details>

## Speed

<div align="center">

| | Installed | AppImage |
|:---|---:|---:|
| Open, until the window is drawn | 0.08 s | 0.14 s |
| Memory of its own | 16 MB | 38 MB |
| Processor use while idle | none | none |

</div>

Measured on a Ryzen 7 8700F with CachyOS. A slower computer will give higher figures.

<details>
<summary><b>What's new in 1.1</b></summary>
<br>

- The window and its messages have round corners (1.1.2).
- Graphs are about five times quicker to move, zoom and type in, and the AppImage is smaller (1.1.1).
- Its own title bar, in the same row as the mode, the history and the menu. It takes the colors of each look.
- Messages use the same style as the window.
- With Kalky open and idle, it uses no processor at all.

</details>

## Download

Open the [latest release](https://github.com/Amariless/Kalky/releases/latest) and pick the file for your system:

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Ubuntu 22.04, Linux Mint 21, Debian 13** or newer | `kalky_1.1.2_amd64.deb` | `sudo apt install ./kalky_1.1.2_amd64.deb` |
| **Fedora** | `kalky-1.1.2-1.x86_64.rpm` | `sudo dnf install ./kalky-1.1.2-1.x86_64.rpm` |
| **openSUSE** | `kalky-1.1.2-1.x86_64.rpm` | `sudo zypper install --allow-unsigned-rpm ./kalky-1.1.2-1.x86_64.rpm` |
| **Arch, CachyOS, EndeavourOS** | `kalky-1.1.2-1-x86_64.pkg.tar.zst` | `sudo pacman -U kalky-1.1.2-1-x86_64.pkg.tar.zst` |
| **Any other Linux** | `Kalky-1.1.2-x86_64.AppImage` | Make it executable (`chmod +x`) and open it. |

</div>

You need a 64-bit PC. A small notice inside the window tells you when there is a new version.

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
<td align="center"><img src="docs/languages/it.png" width="40" alt="Italian"><br><sub>Italiano</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Kalky/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-8fd6c1?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Kalky/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-8fd6c1?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Kalky/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-8fd6c1?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Kalky-source](https://github.com/Amariless/Kalky-source)**, under the GNU GPL 3.0 or later. The arithmetic is done by [libqalculate](https://qalculate.github.io), by Hanna Knutsson. The window uses Qt 6 (LGPL v3), and the display digits are [DSEG](https://github.com/keshikan/DSEG), by Keshikan. Exchange rates: [Rates By Exchange Rate API](https://www.exchangerate-api.com).

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
