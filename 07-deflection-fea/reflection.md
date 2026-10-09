# Reflection — 3D forces and moments on a quadcopter arm

## Reference inputs

All groups use the same prescribed beam: **L = 120 mm**, **b = 20 mm**, **h = 10 mm**, **E = 3.0 GPa**, **T = 250 gf**. These values provide a common comparison with the earlier 120 mm arm analysis; they need not match our group's previously selected plate.

## Step 1 — Vertical bending

- The beam-theory vertical tip deflection is **0.282432 mm** and the FEA face-fit result is **0.277766 mm**. The FEA result is about **1.65% lower** than beam theory, so the two models agree closely.

- Beam theory predicts the displacement of the beam centerline, while the 3D FEA gives displacement values at many points across the end face. A representative tip deflection is obtained by fitting the motion of the free-end face to a rigid translation plus a small rotation and using the fitted translation of the face centroid. This is the notebook's **FEA face fit** value.

## Step 2 — Bending in a second plane

- The vertical tip deflection from `Fy` is greater than the lateral tip deflection from `Fz`. Using the FEA face-fit values,

  **0.277766 / 0.071026 ≈ 3.91**

  so the vertical deflection is approximately **3.9 times larger**. Beam theory predicts a factor of 4.

- The difference comes from the rectangular cross-section's two second moments of area. For this geometry,

  **I_y = h b^3 / 12**

  and

  **I_z = b h^3 / 12**.

  Since `b = 20 mm` and `h = 10 mm`, `I_y` is four times larger than `I_z`. The `Fy` load bends the arm about the z-axis and therefore uses the smaller stiffness `E I_z`, while `Fz` bends about the y-axis and uses the larger stiffness `E I_y`. This makes the arm much stiffer under the lateral `Fz` loading.

## Step 3 — Thrust and motor reaction moment

- Under `Fy+My`, the beam compliance matrix predicts nonzero **v_L**, **w_L**, **theta_y**, and **theta_z**. The vertical thrust `Fy` produces vertical displacement `v_L` and rotation `theta_z`, while the motor reaction moment `My` produces lateral displacement `w_L` and rotation `theta_y`.

- With `Fy` alone, the FEA vertical tip displacement is **0.277766 mm**, while the lateral displacement is essentially zero. When `My` is added, the vertical bending response remains essentially unchanged, but a lateral tip displacement of **-0.013129 mm** is introduced.

  The magnitude of this additional lateral displacement compared with the vertical thrust deflection is approximately

  **0.013129 / 0.277766 × 100 ≈ 4.73%**.

  Therefore, the motor reaction moment creates a noticeable lateral deflection, but it is much smaller than the primary vertical bending caused by thrust.

- `My` causes lateral bending rather than torsion because it is a moment about the **y-axis**, while the arm's longitudinal axis is the **x-axis**. A moment about x would cause twisting. Reversing the sign of `My` would reverse the direction of the lateral displacement `w_L` and rotation `theta_y`, while the vertical response caused by `Fy` would remain essentially unchanged.

## Step 4 — Torsion

- The `Fy` load bends the beam centerline, so displacement of the tip center is a useful measure of the bending deformation. A pure `Mx` load instead twists the cross-section about the longitudinal x-axis. During this motion, the center of the end face can remain nearly stationary even though the cross-section is rotating. Therefore, tip-center displacement is not a good measure of torsion.

  The appropriate quantity for torsional deformation is the **tip twist angle, theta_x**.

- Beam theory predicts

  **theta_x = 0.026513 deg**

  while the FEA face-fit result is

  **theta_x = 0.026154 deg**.

  The difference is approximately **1.35%**, so the two results agree closely.

  One reason for the small difference is that the rectangular cross-section can experience three-dimensional warping during torsion, while the beam-theory model represents the response using the Saint-Venant torsion constant `J` and an idealized one-dimensional beam. Mesh discretization and the fully clamped 3D boundary condition can also contribute to the small difference.

## Model limitations

One important limitation of the model is the assumption that the arm is made from a **homogeneous, isotropic, linearly elastic material**. An actual manufactured or 3D-printed quadcopter arm may be anisotropic and have stiffness and strength that depend on material or print direction. The model also idealizes the root as perfectly clamped and does not include details such as bolt holes, the motor mount, vibration, or flight dynamics. Because of these assumptions, the deformation and local stresses of a real arm could differ from the idealized FEA prediction.
