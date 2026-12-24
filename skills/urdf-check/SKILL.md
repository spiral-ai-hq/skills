---
name: urdf-check
description: Validates a URDF or xacro robot description before simulation or hardware use - expands xacro, runs check_urdf, prints the link/joint tree, flags missing or zero mass, non-physical inertia tensors, missing joint limits, non-unit axes, unresolved or unsimplified meshes, and REP 103 / REP 105 frame convention problems, with fixes only after approval. Use when a user says "check my URDF", "validate xacro", "robot explodes in Gazebo", "inertia is wrong", "mesh not found", or "check_urdf errors".
---

# URDF check

Use on a robot description (URDF or xacro) before using it in Gazebo, Isaac Sim, MoveIt or on hardware. Read-only by default: propose fixes as a diff and apply only those the user approves.

## Inputs

- The top-level `.urdf` or `.urdf.xacro` file and its package (for `package://` paths), plus any xacro arguments the launch file passes.
- Whether the robot is mobile (frame conventions apply) and which simulator it targets.

## Steps

1. **Expand and parse**
   ```sh
   xacro robot.urdf.xacro [arg:=value ...] > /tmp/robot.urdf
   check_urdf /tmp/robot.urdf            # from liburdfdom-tools (apt: liburdfdom-tools)
   urdf_to_graphviz /tmp/robot.urdf      # optional tree diagram (PDF/GV)
   ```
   Report the root link, the link/joint tree from `check_urdf`, and any parse errors. If xacro fails, report the first error with file and line. For a Gazebo target, also run `gz sdf -p /tmp/robot.urdf > /dev/null` to see conversion warnings.
2. **Mass and inertia** (every non-virtual link that will be simulated):
   - `<inertial>` present with `<mass value>` > 0. Links with no inertial are treated as massless; in Gazebo such links are dropped when merged with fixed joints, and a massless link on a moving joint makes physics unstable.
   - Inertia tensor positive definite: ixx, iyy, izz > 0, the triangle inequalities ixx + iyy >= izz, ixx + izz >= iyy, iyy + izz >= ixx, and the full matrix's eigenvalues all positive (check with NumPy: `np.linalg.eigvalsh([[ixx,ixy,ixz],[ixy,iyy,iyz],[ixz,iyz,izz]])`).
   - Plausibility against collision geometry: for a box of mass m and sides x, y, z, ixx = m(y^2+z^2)/12; cylinder radius r, length h along z: izz = m r^2/2, ixx = iyy = m(3r^2+h^2)/12; sphere: 2/5 m r^2. Flag inertia more than about 10x off from the shape estimate, and the common placeholder 1.0 for every diagonal term.
   - The inertial `<origin>` (centre of mass) lies inside or near the link geometry.
3. **Joints** (every non-fixed joint):
   - `revolute` and `prismatic` have `<limit lower upper effort velocity>`; `continuous` has `effort` and `velocity`. Zero effort or velocity makes the joint unusable in most controllers and MoveIt.
   - `<axis xyz>` is a unit vector (norm 1 within 1e-6) and not all zeros.
   - Optional `<dynamics damping friction>` set for simulation stability; `<safety_controller>` limits inside the hard limits.
   - Mimic joints reference an existing joint.
4. **Meshes**
   - Every `filename="package://<pkg>/..."` or `file://` resolves: `ros2 pkg prefix <pkg>` then check the file exists; flag absolute paths that will not work on other machines.
   - Mesh `scale` is correct (STL/DAE exported in millimetres needs `scale="0.001 0.001 0.001"`; URDF uses metres per REP 103).
   - Collision geometry uses primitives or simplified convex meshes, not the high-poly visual mesh (check face count, e.g. with `meshlabserver`/`trimesh` if available, or file size: a collision STL over a few MB is a red flag).
5. **Frames and conventions**
   - REP 103: SI units (metres, kilograms, radians); x forward, y left, z up for bodies.
   - REP 105 for mobile robots: `base_link` attached rigidly to the body; `odom` and `map` are not in the URDF (they come from localization); optional `base_footprint` on the ground plane below `base_link`.
   - Sensor frames: camera optical frames follow the `_optical_frame` convention (z forward, x right, y down) per REP 103.
   - Unique link and joint names; no disconnected links.
6. **Report**, then offer a fix diff for the xacro (not the expanded URDF) only for findings the user approves.

## Severity

- Critical: parse error, missing mesh, zero/negative mass on a moving link, non-positive-definite inertia, missing limits on a revolute/prismatic joint.
- Major: implausible inertia, collision uses visual mesh, wrong mesh scale, non-unit axis.
- Minor: missing damping, naming or frame-convention issues.

## Output

```
Robot: <name>  Root link: <link>  Links: <n>  Joints: <n> (fixed <n>, moving <n>)
Tree: <check_urdf output>

| Severity | Element | File:line (xacro) | Finding | Suggested fix |

Fix diff (approved items only): <unified diff of the xacro>
```
