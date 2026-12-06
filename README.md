# Revolution Lab

**MAT 140 / Calculus I · Cengage Section 7 · Midlands Technical College**

Explore solids of revolution with the **washer, disk, and cylindrical shell methods**. Move a yellow slice across the 2D region and watch it sweep through 360° in the 3D view. The lab shows the dimensions of the selected slice, sets up the volume integral, and estimates the volume of the full solid.

![Revolution Lab showing the yellow washer at x = 1, the triangular region rotating about y = 3, and the volume integral](./revolution-lab.jpg)

Live app at **<https://realityexpander.github.io/MAT140-MAT-140-Cengage-Section-7-Revolution-Lab/>**

[View the source](./index.html) · [Try the first example](#why-is-the-inner-radius-1) · [Equation input](#equation-input) · [Controls](#controls)

## Run locally

1. Open [index.html](./index.html) on GitHub and choose **Download raw file**.
2. Open the downloaded HTML file in a modern browser.
3. Select a built-in example or enter your own equations under **Problem setup**.

The app runs offline. All HTML, CSS, and JavaScript are in one file. No installation, server, or build step is required.

## Why is the inner radius 1?

The default **Original · Triangle** example revolves the region bounded by $y=x$, $y=2$, and $x=0$ about $y=3$.

1. Select **Washer**, **Slice only**, and **End view**.
2. Press **Play**. The yellow slice sweeps out a ring. Its nearest edge is at $y=2$, one unit from the rotation axis.
3. Move **Slice position**. The outer radius $R(x)=3-x$ changes while the inner radius $r(x)=3-2=1$ stays fixed.
4. Lower the rotation axis to $y=2$. The gap closes, so the cross-section becomes a disk. Select **Disk** to see the new integral.

### Compare two methods on the same solid

Press **Reset** to restore $y=3$. Switch between **Washer** and **Shell**. The built-in example changes the equations and slice direction for you.

**Washers** use vertical slices. Measure from the axis to the farthest and nearest edges.

$$
V=\pi\int_0^2\left[(3-x)^2-1^2\right]\,dx=\frac{20\pi}{3}
$$

**Shells** use horizontal slices. The radius is $3-y$, and the slice extends from $x=0$ to $x=y$, giving a shell height of $y$.

$$
V=2\pi\int_0^2(3-y)y\,dy=\frac{20\pi}{3}
$$

Both methods give approximately **20.94395 cubic units**.

## Set up a custom problem

1. Choose **Washer**, **Disk**, or **Shell**.
2. Choose the rotation axis and enter its offset. **X-axis** sets a horizontal line $y=k$. **Y-axis** sets a vertical line $x=k$. Choose **Zero offset** to rotate about the coordinate axis itself.
3. Under **Define by**, choose **Boundary curves** or enter the dimensions directly.
4. Enter the **Lower** and **Upper** integration limits. Use the variable shown beside **Integration limits**.
5. Check the shaded region, highlighted slice, and volume integral.

| Rotation axis | Washers and disks | Shells |
| --- | --- | --- |
| Horizontal, $y=k$ | Vertical slices, $dx$, enter functions of $x$ | Horizontal slices, $dy$, enter functions of $y$ |
| Vertical, $x=k$ | Horizontal slices, $dy$, enter functions of $y$ | Vertical slices, $dx$, enter functions of $x$ |

**Washer and disk slices** are perpendicular to the axis. Shell slices are parallel to it.

### Equation input

| Input mode | What to enter |
| --- | --- |
| **Boundary curves** | Two explicit functions in either order. For example, enter `sqrt(x)` and `x^2` with limits `0` and `1`. |
| **Radii** | Enter outer radius $R$ and inner radius $r$ with $R \ge r \ge 0$. Choose the side of the axis to draw. Disk mode fixes $r=0$. |
| **Shell formulas** | Enter the shell height and starting coordinate along the axis. Leave the radius blank for **Auto**, or enter a formula matching the distance to the axis. |

When you change the offset, **Boundary curves** keeps the region fixed and recalculates the radii. **Radii** keeps your distances fixed and moves the region with the axis.

| Expression | Examples |
| --- | --- |
| Arithmetic and powers | `2x`, `x^2`, `(x+1)/(x+2)` |
| Roots and absolute values | `sqrt(x)`, `cbrt(x)`, `root(x,3)`, `abs(y-3)` |
| Constants, limits, and offsets | `pi`, `e`, `pi/2`, `-3/2`, `sqrt(2)` |
| Exponentials and logarithms | `exp(x)`, `ln(x)`, `log(x)` (base 10) |
| Trigonometry in radians | `sin(x)`, `cos(x)`, `tan(x)`, `sec(x)`, `csc(x)`, `cot(x)` |
| Inverse trigonometry | `asin(x)`, `acos(x)`, `atan(x)` |
| Minimum and maximum | `min(x,2)`, `max(0,y)` |

Use parentheses around function arguments and compound denominators. Use `cbrt(x)` for cube roots of negative values.

## Controls

| View | Action | Control |
| --- | --- | --- |
| 2D | Move the yellow slice | Select **Slice** and drag, or use **Slice position**. |
| 2D | Pan | Select **Pan** and drag, or hold **Shift** while dragging in either mode. |
| 2D | Zoom one or both axes | Select **X only**, **Y only**, or **Both**, then use **+ / −**, scroll, or pinch. |
| 2D | Restore equal scales and recenter | Select **Fit** or press **Home** with the graph focused. |
| 3D | Rotate and zoom | Drag to rotate. Scroll or use **+ / −** to zoom. |
| 3D | Examine a cross-section | Choose **Slice only** and **End view**. Choose **Full solid** to see it in context. |
| 3D | Animate or inspect a partial turn | Select **Play** or **Pause**, or drag **Revolution** from 0° to 360°. |
| Keyboard | Pan the graph or rotate the model | Focus the desired view and use the arrow keys. |
| App | Restore the original triangle and views | Select **Reset**. |

Independent X and Y zoom changes the appearance of the 2D graph. The 3D geometry and volume stay the same. The volume readout always represents a **full revolution**, even when the animation is paused partway through.

## Built-in examples

Use these exact volumes to check your work. Each row uses the example’s initial axis and limits.

| Example | Boundary equations | Limits | Rotation axis | Exact volume |
| --- | --- | --- | --- | --- |
| Original · Triangle | $y=2$, $y=x$ | $0\le x\le 2$ | $y=3$ | $20\pi/3$ |
| Disk · Square root | $y=\sqrt{x}$, $y=0$ | $0\le x\le 4$ | $y=0$ | $8\pi$ |
| Shell · Parabola | $y=4-x^2$, $y=0$ | $0\le x\le 2$ | $x=0$ | $8\pi$ |
| Washer · Two curves | $y=\sqrt{x}$, $y=x^2$ | $0\le x\le 1$ | $y=0$ | $3\pi/10$ |
| Shell · Offset axis | $x=y$, $x=0$ | $0\le y\le 2$ | $y=-1$ | $28\pi/3$ |
| Disk · Sphere | $y=\sqrt{4-x^2}$, $y=0$ | $-2\le x\le 2$ | $y=0$ | $32\pi/3$ |

## Troubleshooting and numerical limits

- **A disk would fill a hole.** Choose **Washer** if any perpendicular slice leaves a gap between the region and the axis.
- **Shells overlap.** If the rotation axis lies inside the integration interval, shells from opposite sides can sweep through the same space. The app withholds the volume. Try perpendicular slices.
- **The variable changed.** Built-in examples include both slice directions. For custom problems, rewrite the equations and limits in the new variable and check that the shaded region still matches.
- **A curve is undefined or the integral fails to converge.** Check the domain and use finite, continuous functions on each interval. Split multibranch curves into suitable pieces.
- **The result is approximate.** The lab uses numerical integration. A displayed multiple of $\pi$ is a numerical match. Verify exact answers analytically, especially for rapidly oscillating functions or possible discontinuities.

---

Copyright 2026 Chris Athanas · [Source](https://github.com/realityexpander/MAT140-MAT-140-Cengage-Section-7-Revolution-Lab)
