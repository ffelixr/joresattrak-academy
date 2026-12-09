# Getting started with JOreSatTrak

| Estimated time | Level | Prerequisites | JOreSatTrak release tested |
| :--- | :--- | :--- | :--- |
| 20 minutes | Introductory | Java 17 (or newer) installed | `v0.2` (public release) |

This guide shows you how to download and launch **JOreSatTrak**, explore its main views and set up your workspace so that you can follow any tutorial track comfortably on a monitor or tablet.

## What you will learn

- How to download and run a public release of JOreSatTrak.
- How to navigate the 2D ground-track map, the 3D globe and the **Live Awareness** window.
- How to load a first satellite and inspect its position.
- How to arrange JOreSatTrak alongside this website for hands-on study.

## 1. Download and launch JOreSatTrak

JOreSatTrak uses **even version numbers** (such as `v0.2`, `v0.4`) for public releases and odd numbers for internal development builds. Always use the latest public release when following these tutorials.

1. Verify that Java 17 or newer is installed on your computer:

    ```bash
    java -version
    ```

2. Open the [JOreSatTrak GitHub Releases](https://github.com/ffelixr/JOreSatTrak/releases) page and download the latest public release archive.
3. Extract the archive to a folder of your choice.
4. Launch the application using the script for your operating system:

    === "macOS / Linux"

        ```bash
        ./JOreSatTrak_run.sh
        ```

    === "Windows"

        ```bat
        JOreSatTrak_run.bat
        ```

!!! note "Building from source"
    If you prefer to build JOreSatTrak from source with Apache Maven (`mvn clean package`), follow the build instructions in the [JOreSatTrak README](https://github.com/ffelixr/JOreSatTrak#readme).

## 2. Tour of the main window

When JOreSatTrak opens, you see the main workspace containing a menu bar, a toolbar, an **Object List** panel and one or more map views.

<div class="screenshot-placeholder">
[SCREENSHOT PLACEHOLDER: JOreSatTrak main window showing the 2D ground-track map, the Object List panel and the Help ▸ Tutorials menu]
</div>

- **2D View:** displays satellite ground tracks, footprints, reference stations and overlay layers on a flat map projection.
- **3D View:** displays an interactive three-dimensional globe powered by NASA WorldWind Java.
- **Live Awareness:** groups the live Global Navigation Satellite System (GNSS) constellation status, geometry and dilution of precision (DOP), reference stations, ionosphere conditions and Satellite-Based Augmentation System (SBAS) panels.
- **Help ▸ Tutorials:** opens this Academy directly in your system browser at the Academy home page or at any individual tutorial.

## 3. Add your first satellite

!!! tip "Try it in JOreSatTrak"
    1. Open the **Satellite Browser** from the toolbar or the **Windows** menu (shortcut `Ctrl+B`).
    2. Select a Medium Earth Orbit (MEO) navigation satellite — for example a Global Positioning System (GPS) or Galileo spacecraft — and add it to the scenario.
    3. Press **Play** on the time-control toolbar and watch the satellite move along its ground track.
    4. Check the orbital period: for a circular orbit of semi-major axis $a$ around Earth (gravitational parameter $\mu = 3.986\,004\,418 \times 10^{14}\ \mathrm{m^3\,s^{-2}}$), Kepler's third law gives:

        $$
        T = 2\pi \sqrt{\frac{a^3}{\mu}}
        $$

        At the GPS nominal altitude of 20 200 km ($a \approx 26\,560\ \mathrm{km}$), $T \approx 11\ \mathrm{h}\ 58\ \mathrm{min}$ (half a sidereal day).

<div class="screenshot-placeholder">
[SCREENSHOT PLACEHOLDER: A GPS or Galileo satellite visible in the 2D View with its ground track and coverage footprint enabled]
</div>

## 4. Recommended study setup

These tutorials are designed for on-screen reading while you operate JOreSatTrak:

- **Single wide monitor:** place JOreSatTrak on one half of the screen and your browser on the other half.
- **Laptop plus tablet:** run JOreSatTrak full-screen on the laptop and open the Academy on the tablet beside you.
- **Dark mode:** the Academy defaults to dark mode to match JOreSatTrak's dark theme. Use the sun/moon icon in the top bar to switch to light mode at any time.

## Next step

You are ready to begin the first track: **[GNSS &amp; SBAS](../gnss-sbas/index.md)**.
