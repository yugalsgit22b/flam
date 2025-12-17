**Interactive Bézier Rope — README**

**Summary:**
- **What:** A web demo that renders a cubic Bézier curve and simulates rope-like dynamics by treating the two middle control points as dynamic masses connected by springs to their neighbors.
- **Why:** To combine Bézier geometry (curve sampling and tangents) with a simple, stable physics model so the curve looks and behaves like a springy rope when the user drags or moves the mouse.

**Math (Bézier)**
- **Cubic Bézier (position):**
	$$B(t)=(1-t)^3P_0 + 3(1-t)^2 t P_1 + 3(1-t)t^2 P_2 + t^3 P_3\quad (0\le t\le1)$$
	- The curve is sampled at small increments (e.g. `tStep = 0.008` or `0.01`) to draw a smooth path.
- **Derivative (tangent):**
	$$B'(t)=3(1-t)^2(P_1-P_0)+6(1-t)t(P_2-P_1)+3t^2(P_3-P_2)$$
	- Tangents are normalized and drawn as short line segments along the curve to visualize direction.

**Physics model**
- **Spring-chain:** the system has four points P0..P3 where P0 and P3 are fixed endpoints and P1/P2 are dynamic. Springs connect consecutive points (P0–P1, P1–P2, P2–P3). Each spring attempts to restore the current distance between its endpoints to the spring's rest length using Hooke's law.
	- Spring force magnitude: \(F = k (dist - rest)\). Forces are applied equally and oppositely to the two connected points.
- **Damping:** viscous damping proportional to velocity is applied as a force: \(F_{damp} = -c v\) (implemented by subtracting damping * velocity from the accumulated forces before integration).
- **Mouse / cursor force:** instead of snapping control points to targets, the mouse applies a soft attraction force toward the cursor. This preserves inertia and produces natural-looking responses when the mouse moves or when a dragged point is released.
- **Optional gravity:** a small downward force is added to create natural sag.

**Integration & Stability**
- **Semi-implicit (symplectic) Euler** is used for integration: velocities are updated from accelerations, then positions are updated from velocities. This scheme is simple and more stable than explicit Euler for spring systems, and keeps energy growth under control when using reasonable timesteps.
- **Clamped timestep:** per-frame dt is clamped (e.g. max ~0.03s) to avoid instability on frame hiccups.

**Design choices & rationale**
- **Spring-chain vs. single-target springs:** chaining springs between neighbors (instead of anchoring each dynamic point to a moving target) lets internal tensions distribute naturally, producing realistic oscillation, wave propagation, and post-release behavior (the rope sways and settles).
- **Mouse as force:** giving the cursor a force (not an enforced position) preserves momentum — the rope continues moving after release instead of locking immediately.
- **Damping + presets:** damping is tuned alongside stiffness to control how quickly oscillations die out. Presets (e.g., "Snappy" and "Smooth") are provided for quick feel changes.
- **Semi-implicit Euler:** chosen for simplicity and practical stability; good trade-off for an interactive demo that must run at 60 FPS in browsers.

**Controls & tuning**
- `Tension (k)`: spring stiffness. Increase for a tighter, faster rope. Typical values used: 140–320.
- `Friction (damping)`: controls decay of oscillations. Increase to reduce bounce.
- `Gravity`: small vertical pull to add sag.
- `Cursor Force` (in the UI): how strongly the mouse pulls the dynamic points. Higher values make mouse influence stronger but can overpower springs.

Practical tips:
- For a fast, snappy rope: increase `k` (e.g., 300) and increase damping moderately (20–28).
- For a slack, wavy rope: decrease `k` and lower damping.

**Files**
- `index.html` — the demo (HTML, inline CSS, and the full JS). Contains UI controls and the canvas renderer.

**Notes**
- All Bézier math and physics are implemented manually; no external physics or Bézier libraries are used.
- If you want an iOS (Swift + CoreMotion) port or additional UI (FPS counter, numeric inputs), I can add that next.

