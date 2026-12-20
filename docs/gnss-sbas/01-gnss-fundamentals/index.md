# 01 · GNSS fundamentals: orbits, signals and positioning

| Estimated time | Level | Prerequisites | JOreSatTrak release tested |
| :--- | :--- | :--- | :--- |
| 45–60 minutes | Introductory | [Getting started](../../getting-started/index.md); basic trigonometry and physics | `v0.2` |

!!! note "Draft under review"
    This tutorial is a complete first draft awaiting review, testing in JOreSatTrak `v0.2`, and screenshot capture before formal publication.

Every Global Navigation Satellite System (GNSS) — whether the United States Global Positioning System (GPS), the European Galileo system, Russia's GLONASS or China's BeiDou — solves the same core engineering problem: enabling a small, passive receiver on Earth to determine its three-dimensional position and precise time anywhere, at any hour, in any weather. This tutorial explains the orbital geometry, radio signals and ranging mathematics behind that capability, and shows you how to observe real GNSS orbits and slant ranges[^slant] in **JOreSatTrak**.

[^slant]: Slant range is the distance between the satellite and the receiver, as measured along the line of sight. It is the distance between the satellite and the receiver, as measured along the line of sight.

## What you will learn

- Why GNSS constellations operate in Medium Earth Orbit (MEO) rather than Low Earth Orbit (LEO) or Geostationary Earth Orbit (GEO), and how orbital altitude sets the orbital period.
- What the three layers of a GNSS radio signal (carrier, ranging code and navigation message) carry and how a receiver measures signal travel time.
- Why timing errors scale at roughly `300 m` per microsecond (`1 µs`) and why a receiver needs at least four satellites to solve for its position and clock bias.
- How to load GNSS satellites in JOreSatTrak, inspect their Keplerian elements and measure live slant range from a ground station.

---

## 1. Theory

### 1.1 Why GNSS satellites fly in Medium Earth Orbit

A navigation satellite broadcasts its position and the exact time of transmission. To compute a three-dimensional position fix, a user receiver must see several satellites simultaneously, well spread across the sky. The choice of orbital altitude balances three competing constraints:

1. **Coverage footprint:** higher satellites see a larger fraction of Earth's surface, so fewer spacecraft are needed for continuous global coverage.
2. **Received signal power:** radio power decreases with the square of distance ($1/r^2$), so very distant satellites require larger antennas or higher transmit power.
3. **Global geometry:** geostationary satellites sit above the equator (`0°` latitude) and cannot provide good elevation angles at high latitudes or cover the polar regions.

![Comparison of LEO, MEO and GEO orbital regimes](images/orbital-regimes.svg)

GNSS constellations therefore settle in **Medium Earth Orbit (MEO)** at altitudes between roughly `19 100 km` and `23 222 km`. At this height, a constellation of 24 to 30 satellites guarantees that at least four satellites remain visible above the horizon everywhere on Earth, at all times.

The orbital period $T$ of a satellite on a nearly circular orbit depends on its semi-major axis $a$ through Kepler's third law:

$$
T = 2\pi \sqrt{\frac{a^3}{\mu}}
$$

where:

- $T$ is the orbital period in seconds ($\mathrm{s}$);
- $a$ is the semi-major axis measured from Earth's centre ($\mathrm{m}$), equal to Earth's equatorial radius ($R_E \approx 6\,378.137\ \mathrm{km}$) plus mean altitude for a circular orbit;
- $\mu = 3.986\,004\,418 \times 10^{14}\ \mathrm{m^3\,s^{-2}}$ is Earth's standard gravitational parameter.

**Worked example — GPS versus Galileo orbital period:**

- **GPS:** nominal semi-major axis $a_{\text{GPS}} = 26\,560\ \mathrm{km} = 2.656 \times 10^7\ \mathrm{m}$ (altitude $\approx 20\,182\ \mathrm{km}$):

    $$
    T_{\text{GPS}} = 2\pi \sqrt{\frac{(2.656 \times 10^7)^3}{3.986\,004\,418 \times 10^{14}}} \approx 43\,078\ \mathrm{s} \approx 11\ \mathrm{h}\ 58\ \mathrm{min}
    $$

    Because Earth rotates through $360^\circ$ in one sidereal day[^sidereal] (`23 h 56 min 04 s`), a GPS satellite completes exactly two revolutions per sidereal day. Its ground track therefore repeats over the same geographical points once every sidereal day (about 4 minutes earlier each civil solar day).

[^sidereal]: A sidereal day is the time Earth takes to complete one full rotation around its axis, measured relative to distant stars rather than relative to the Sun.

- **Galileo:** nominal semi-major axis $a_{\text{Gal}} = 29\,600\ \mathrm{km} = 2.960 \times 10^7\ \mathrm{m}$ (altitude $\approx 23\,222\ \mathrm{km}$):

    $$
    T_{\text{Gal}} = 2\pi \sqrt{\frac{(2.960 \times 10^7)^3}{3.986\,004\,418 \times 10^{14}}} \approx 50\,681\ \mathrm{s} \approx 14\ \mathrm{h}\ 05\ \mathrm{min}
    $$

    Galileo completes 17 revolutions in 10 sidereal days, so its ground-track repeat cycle is 10 sidereal days.

---

### 1.2 Signals and measuring range

GNSS satellites transmit continuous, low-power radio signals in the **L-band** (roughly `1.1 GHz` to `1.6 GHz`), which passes through clouds, rain and fog with minimal attenuation. A classic open-service signal — such as GPS L1 C/A or Galileo E1 OS at `1575.42 MHz` — combines three layers:

1. **Carrier wave:** a sinusoidal radio-frequency (RF) wave (wavelength $\lambda \approx 19.0\ \mathrm{cm}$ at `1575.42 MHz`).
2. **Pseudo-Random Noise (PRN) ranging code:** a fast, deterministic binary sequence (`1.023 Mchip/s` for GPS L1 C/A) that is unique to each satellite. Because different PRN codes have very low cross-correlation, all satellites in the constellation can broadcast simultaneously on the same frequency without jamming one another — a technique called **Code-Division Multiple Access (CDMA)**.
3. **Navigation message:** a slow data stream (`50 bit/s` for GPS L1 C/A) containing the satellite's broadcast **ephemeris** (precise orbital parameters), **satellite clock correction** terms and constellation health status.

![Three-layer structure of a GNSS signal](images/gnss-signal-layers.svg)

To measure distance, the receiver generates an internal replica of each satellite's PRN code and shifts it in time until it aligns with the incoming signal. That time shift measures the **apparent signal travel time** $\Delta t = t_{\text{rx}} - t_{\text{tx}}$, where $t_{\text{tx}}$ is the transmission time read from the satellite signal and $t_{\text{rx}}$ is the reception time on the receiver's own clock.

Multiplying by the speed of light in vacuum ($c = 299\,792\,458\ \mathrm{m\,s^{-1}}$) gives the **pseudorange** $\rho$:

$$
\rho = c \cdot \Delta t
$$

**Worked example — light-travel time and clock sensitivity:**

1. Suppose a GNSS satellite is at a slant range of `22 450 km` ($2.245 \times 10^7\ \mathrm{m}$). The one-way radio travel time is:

    $$
    \Delta t = \frac{\rho}{c} = \frac{2.245 \times 10^7\ \mathrm{m}}{2.997\,924\,58 \times 10^8\ \mathrm{m\,s^{-1}}} \approx 0.074\,885\ \mathrm{s} = 74.885\ \mathrm{ms}
    $$

    For GPS satellites between the horizon (`0°` elevation) and zenith (`90°` elevation), slant range lies between `20 182 km` and `25 783 km`, corresponding to signal travel times between `67.3 ms` and `86.0 ms`.

2. Now consider a timing error of just `1 µs` ($10^{-6}\ \mathrm{s}$):

    $$
    \Delta \rho = c \cdot (1 \times 10^{-6}\ \mathrm{s}) \approx 299.79\ \mathrm{m}
    $$

    Because `1 µs` produces almost `300 m` of range error (and `10 ns` produces `3.0 m`), GNSS satellites carry rubidium, caesium or passive hydrogen maser **atomic clocks**, monitored continuously from the ground. By contrast, a handheld or vehicle receiver uses an inexpensive quartz oscillator whose clock offset can drift by milliseconds. Solving for that offset is the central trick of GNSS positioning.

*(Note: atomic clocks in MEO also run slightly faster than clocks on Earth's surface — by roughly `38.6 µs` per day in GPS — owing to special and general relativity; satellite oscillators and broadcast clock parameters compensate for this effect.)*

---

### 1.3 From pseudoranges to position (trilateration)

If the receiver's clock were perfectly synchronised with GNSS system time, measuring the true range $r_i$ to one satellite would place the receiver on a sphere of radius $r_i$ centred on that satellite. A second sphere narrows the location to a circle, and a third sphere narrows it to two points (one on or near Earth's surface, the other far in space).

In reality, the receiver's clock has an unknown offset $\delta t_r$ relative to GNSS time. Every measured pseudorange $\rho_i$ to satellite $i$ is therefore biased by the same common distance $c\,\delta t_r$:

$$
\rho_i = \sqrt{(x_i - x)^2 + (y_i - y)^2 + (z_i - z)^2} + c\,\delta t_r + \varepsilon_i
$$

where:

- $(x_i, y_i, z_i)$ is satellite $i$'s Earth-Centred, Earth-Fixed (ECEF) position at transmission time, computed from the navigation message;
- $(x, y, z)$ is the receiver's unknown ECEF position;
- $\delta t_r$ is the unknown receiver clock bias ($\mathrm{s}$);
- $\varepsilon_i$ collects unmodelled errors and measurement noise ($\mathrm{m}$).

Because there are **four unknowns** — three coordinates $(x, y, z)$ and one clock bias $\delta t_r$ — a three-dimensional fix requires **at least four satellites**.

![Effect of receiver clock bias on 2D trilateration](images/trilateration-clock-bias.svg)

**Worked example — effect of an uncorrected receiver clock bias:**

If a receiver ignores a clock bias of $\delta t_r = 2.5\ \mu\mathrm{s}$, every pseudorange contains a bias of:

$$
c\,\delta t_r = 299\,792\,458\ \mathrm{m\,s^{-1}} \times 2.5 \times 10^{-6}\ \mathrm{s} = 749.48\ \mathrm{m}
$$

With only three satellites, that `749 m` offset cannot be separated from the position coordinates. Adding a fourth satellite lets the receiver solve for $\delta t_r$ alongside $(x, y, z)$, collapsing the uncertainty region back onto the true position — and turning every GNSS receiver into a precise nanosecond-level clock.

The residual term $\varepsilon_i$ is never zero. The table below summarises the main error sources and points to the later tutorials in this track that analyse them in detail:

| Error source | Typical unmitigated magnitude (1σ) | Covered in |
| :--- | :--- | :--- |
| Satellite geometry amplification | Multiplies range errors by DOP | [Tutorial 03 · Geometry and DOP](../03-geometry-and-dop/index.md) |
| Broadcast orbit &amp; clock residuals | ~1–2 m | [Tutorial 04 · Reference stations](../04-reference-stations/index.md) &amp; [Tutorial 07](../07-sbas-corrections-and-integrity/index.md) |
| Ionospheric delay | ~2–15 m (higher during solar storms) | [Tutorial 05 · The ionosphere](../05-ionosphere/index.md) |
| Tropospheric delay | ~0.2–2.5 m (after standard model) | [Tutorial 07 · SBAS corrections](../07-sbas-corrections-and-integrity/index.md) |
| Multipath &amp; receiver noise | ~0.3–3 m (environment-dependent) | — |

??? note "Going further: how receivers solve the nonlinear pseudorange equations"
    The pseudorange equation is nonlinear in $(x, y, z)$ because of the square root. Starting from an initial guess $(\mathbf{r}_0, \delta t_{r,0})$ — for instance Earth's centre or the previous fix — a receiver linearises the equations using a first-order Taylor expansion (Newton–Raphson iteration). Each iteration updates $(\Delta x, \Delta y, \Delta z, c\,\Delta\delta t_r)$ from the line-of-sight unit vectors to each satellite until the correction drops below millimetres. In **Tutorial 03**, we write out this linearised geometry matrix $\mathbf{H}$ explicitly and show how $(\mathbf{H}^T \mathbf{H})^{-1}$ defines **Dilution of Precision (DOP)**.

    **Dilution of Precision**. It is a dimensionless measure that describes how the geometrical distribution of satellites affects the accuracy of a position solution.
---

## 2. See it in JOreSatTrak

### Lab A — Comparing GPS and Galileo orbits and ground tracks

!!! tip "Try it in JOreSatTrak"
    1. Launch JOreSatTrak.
    2. Open **Windows ▸ Satellite Browser** (shortcut `Ctrl+B`).
    3. Expand the **`GPS Operational`** Two-Line Element (TLE) group and add one GPS satellite (for example `GPS BIIR-2 (PRN 13)` or `GPS BIII-1`) to your scenario.
    4. Expand the **`Galileo`** TLE group and add one Galileo satellite (for example `GSAT0101 (GALILEO-PFM)` or any active `GSAT` spacecraft).
    5. In the **Object List** panel, double-click each satellite to open its information window and read:
        - `Altitude [m]`
        - `Semimajor axis (a) [m]`
        - `Eccentricity (e)`
        - `Inclination (i) [deg]`
    6. Observe both ground tracks in the **2D View** and their orbital planes in the **3D View** (**Windows ▸ New 3D Window (Internal)**). Notice how the higher Galileo orbit produces a slightly wider footprint and a slower ground-track sweep.


<figure markdown="span">
    ![JOreSatTrak 2D View and Object List showing one GPS and one Galileo satellite](images/jos_tutorial01_image1.png) 
    <figcaption>Comparing a GPS and a Galileo satellite ground track and orbital plane in JOreSatTrak.</figcaption>
</figure>

### Lab B — Measuring live slant range and signal travel time

!!! tip "Try it in JOreSatTrak"
    1. Open **Windows ▸ Ground Station Browser** (`Ctrl+G`) and add a ground station near you (for example **Madrid** or another city in the list).
    2. Return to **Windows ▸ Satellite Browser** (`Ctrl+B`) and add 5 or 6 satellites from **`GPS Operational`** spread across different orbital planes.
    3. Open **Utilities ▸ Tracking Tool**.
    4. Select your ground station in **Ground Station:** and one of the GPS satellites in **Satellite:**.
    5. Inspect **Current Tracking Information:**, which displays `Azimuth [deg]`, `Elevation [deg]`, and `Range [m]`.
    6. If `Elevation [deg]` is negative, the satellite is currently below your local horizon. Use the **Pass Predictions:** panel (`Time Span [Days]`, `Calculate`, then select a pass and click **Go to Pass**) or step through your other GPS satellites until you find one with a positive elevation.
    7. Divide `Range [m]` by $c = 299\,792\,458\ \mathrm{m\,s^{-1}}$ to obtain the one-way signal travel time in milliseconds.

<figure markdown="span">
    ![JOreSatTrak Tracking Tool showing Ground Station, Satellite, Azimuth [deg], Elevation [deg] and Range [m]](images/jos_tutorial01_image2.png) 
    <figcaption>Measuring live slant range and signal travel time in JOreSatTrak.</figcaption>
</figure>

---

## 3. Exercises

### Exercise 1: Verifying orbital periods from JOreSatTrak

- **Objective:** Calculate the orbital period $T$ of one GPS satellite and one Galileo satellite directly from JOreSatTrak's reported semi-major axis, and compare their ground-track behaviour.
- **Steps:**
    1. From the satellite information window in Lab A, record `Semimajor axis (a) [m]` and `Inclination (i) [deg]` for your chosen GPS and Galileo satellites.
    2. Compute $T = 2\pi\sqrt{a^3/\mu}$ using $\mu = 3.986\,004\,418 \times 10^{14}\ \mathrm{m^3\,s^{-2}}$.
    3. In the **2D View**, advance the simulation time by `24 hours` (or step through **Pass Predictions**) and check whether the GPS satellite returns to nearly the same longitude over Earth while the Galileo satellite shifts.
- **Expected observation:** Both orbits are nearly circular ($e < 0.02$). The GPS period is close to `11 h 58 min` (inclination $\approx 55^\circ$), so two orbits nearly match one sidereal day (`23 h 56 min`); the Galileo period is close to `14 h 05 min` (inclination $\approx 56^\circ$), so its ground track shifts in longitude from day to day.

??? success "Solution"
    For nominal values:

    - **GPS:** $a \approx 2.656 \times 10^7\ \mathrm{m} \Rightarrow T = 2\pi\sqrt{(2.656 \times 10^7)^3 / (3.986\,004\,418 \times 10^{14})} \approx 43\,078\ \mathrm{s} = 11\ \mathrm{h}\ 57\ \mathrm{min}\ 58\ \mathrm{s}$. Over one solar day (`24 h 00 min`), the satellite completes slightly more than two orbits, so the ground track repeats about 4 minutes earlier every day.
    - **Galileo:** $a \approx 2.960 \times 10^7\ \mathrm{m} \Rightarrow T \approx 50\,681\ \mathrm{s} = 14\ \mathrm{h}\ 04\ \mathrm{min}\ 41\ \mathrm{s}$. Over `24 h`, Galileo completes $\approx 1.70$ orbits, so successive daily ground tracks do not overlap; the full pattern repeats every 10 sidereal days (17 revolutions).

### Exercise 2: Slant range, travel time and clock-bias sensitivity

- **Objective:** Convert a live JOreSatTrak slant range into radio propagation time and quantify how clock errors map to range errors.
- **Steps:**
    1. In **Utilities ▸ Tracking Tool**, find a GPS satellite currently above `15°` elevation from your ground station and record `Elevation [deg]` and `Range [m]`.
    2. Compute the one-way signal travel time $\Delta t = \text{Range} / c$ in milliseconds.
    3. Compute the range error caused by (a) an uncorrected receiver clock bias of `2.5 µs` and (b) a residual satellite clock error of `10 ns` (`0.01 µs`).
- **Expected observation:** `Range [m]` falls between roughly `2.02 × 10^7 m` (`20 200 km`, high elevation) and `2.47 × 10^7 m` (`24 700 km`, `10°` elevation), giving $\Delta t$ between `67 ms` and `82 ms`.

??? success "Solution"
    1. Taking an example reading of `Range [m] = 22 450 000 m` (`22 450 km`):

        $$
        \Delta t = \frac{2.245 \times 10^7\ \mathrm{m}}{2.997\,924\,58 \times 10^8\ \mathrm{m\,s^{-1}}} \approx 74.885\ \mathrm{ms}
        $$

    2. For a receiver clock bias of $\delta t_r = 2.5\ \mu\mathrm{s} = 2.5 \times 10^{-6}\ \mathrm{s}$:

        $$
        \Delta\rho_r = c \cdot \delta t_r = 299\,792\,458 \times 2.5 \times 10^{-6} \approx 749.48\ \mathrm{m}
        $$

    3. For a residual satellite clock error of $\delta t_s = 10\ \mathrm{ns} = 1.0 \times 10^{-8}\ \mathrm{s}$:

        $$
        \Delta\rho_s = c \cdot \delta t_s = 299\,792\,458 \times 1.0 \times 10^{-8} \approx 3.00\ \mathrm{m}
        $$

### Exercise 3: Checking the four-satellite requirement

- **Objective:** Test how many satellites in a partial constellation are simultaneously visible above a `10°` elevation mask at your ground station.
- **Steps:**
    1. With your ground station selected in **Utilities ▸ Tracking Tool**, check the `Elevation [deg]` of each of the 5–6 GPS satellites you loaded in Lab B at the current simulation epoch.
    2. Count how many have `Elevation [deg] >= 10°`.
    3. Load the remaining satellites from **`GPS Operational`** (or switch to the **Live Awareness** window, which tracks the full constellation automatically — covered in detail in Tutorial 02) and check again.
- **Expected observation:** With only 5 or 6 satellites loaded, fewer than four are typically above `10°` at any single instant, so a 3D position + clock fix would fail. With the full operational constellation (~31 satellites), typically 7 to 11 GPS satellites are simultaneously above `10°`.

??? success "Solution"
    A 3D position fix has four unknowns $(x, y, z, \delta t_r)$ and therefore requires **at least 4 visible satellites** above the receiver's elevation mask (commonly `5°–15°` to avoid severe atmospheric delay and ground multipath). A full MEO constellation of 24+ satellites is specifically designed to guarantee $\ge 4$ visible satellites globally at all times; a handful of satellites cannot maintain continuous coverage.

---

## 4. Check your understanding

1. **Why do GNSS constellations avoid Geostationary Earth Orbit (GEO) for their primary ranging satellites?**

    ??? success "Answer"
        GEO satellites sit at `35 786 km` over the equator (`0°` latitude). They cannot cover high-latitude or polar regions (elevation drops to `0°` around `81°` latitude and is poor well before that), their signals suffer greater free-space path loss, and all GEO satellites lie along a narrow equatorial arc — giving poor vertical geometry. (GEO satellites *are* well suited as regional SBAS broadcast relays, as covered in Tutorial 06.)

2. **Why can all GPS L1 C/A satellites transmit simultaneously on the same centre frequency (`1575.42 MHz`) without interfering destructively?**

    ??? success "Answer"
        Each satellite modulates the carrier with a unique **Pseudo-Random Noise (PRN)** ranging code (CDMA). Because the PRN codes are nearly orthogonal (low cross-correlation), the receiver can isolate one satellite's signal by correlating against its matching local PRN replica while treating the others as low-level noise.

3. **If a receiver knows its clock is synchronised to within `10 ns` of GNSS time, could it compute a 3D fix with only 3 satellites?**

    ??? success "Answer"
        In principle, yes (three equations in three unknowns $x, y, z$ give two candidate sphere-intersection points, one of which is far above Earth and easily rejected). In practice, consumer receivers use inexpensive quartz oscillators whose offset is unknown to milliseconds, so they must solve for four unknowns and require at least four satellites.

4. **A GPS satellite and a Galileo satellite pass directly overhead (`90°` elevation) at your station. Which signal arrives with the shorter light-travel time, and by roughly how much?**

    ??? success "Answer"
        The GPS satellite (`~20 182 km` altitude, $\Delta t \approx 67.3\ \mathrm{ms}$) has the shorter travel time compared with Galileo (`~23 222 km` altitude, $\Delta t \approx 77.5\ \mathrm{ms}$), a difference of roughly `10.1 ms` (`3 040 km / c`).

---

## 5. Key points

- GNSS constellations operate in **Medium Earth Orbit (MEO)** (`19 100–23 222 km`) to balance global 4-satellite coverage, sky geometry and received signal power.
- A GNSS signal combines an **L-band carrier**, a satellite-specific **PRN ranging code** (enabling CDMA) and a **navigation message** carrying ephemeris and clock corrections.
- Range is inferred from signal travel time ($\rho = c\,\Delta t$); every `1 µs` of timing error produces roughly `300 m` of range error.
- Because the receiver clock bias $\delta t_r$ is unknown, a 3D fix $(x, y, z, \delta t_r)$ requires **at least four satellites**.

---

## 6. Further reading

- **GPS Directorate (2022).** *Interface Specification IS-GPS-200N: Navstar GPS Space Segment / Navigation User Segment Interfaces*, Section 3 &amp; Section 20.
- **European Union (2023).** *European GNSS (Galileo) Open Service Signal-in-Space Interface Control Document (OS SIS ICD)*, Sections 2–4.
- **Kaplan, E. D. &amp; Hegarty, C. J. (eds.) (2017).** *Understanding GPS/GNSS: Principles and Applications* (3rd ed.), Chapter 2.
- **Sanz Subirana, J., Juan Zornoza, J. M. &amp; Hernández-Pajares, M. (2013).** *GNSS Data Processing, Volume I: Fundamentals and Algorithms* (ESA TM-23/1), Chapters 1–2.
- See also the shared [Glossary](../../glossary.md) and [References](../../references.md).

**Next in this track:** [02 · GNSS constellations and their status](../02-constellations-and-status/index.md)
