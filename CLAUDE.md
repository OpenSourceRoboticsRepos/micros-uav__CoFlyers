# CLAUDE.md

## What this is

CoFlyers (Huang et al., "CoFlyers: A Universal Platform for Collective Flying of Swarm Drones", IROS 2023):
a MATLAB/Simulink platform for designing and verifying swarm (flocking) algorithms. It has a **prototype
simulator** (rapid prototyping, parameter auto-tuning, batch processing), two MATLAB App Designer GUIs (map
drawing, simulation) and a **verification system** built on Simulink that talks over UDP to ROS/PX4/Gazebo
(high-fidelity simulation), Tello + OptiTrack (Windows C++ program) or Crazyswarm + OptiTrack (real drones).
Bundled swarm algorithms: Vasarhelyi (2018), Vicsek (1995), Couzin (2002), PSO, a "crossing" obstacle demo.
Repo at "CoFlyers V3.1.3".

## Layout

- `matlab_simulink_ws/Prototype_Simulator/` - the prototype simulator:
  - `main_rapid_prototyping.m`, `main_batch_processing.m`, `main_auto_tuning.m` (GA/PSO, needs Global
    Optimization + Parallel Computing toolboxes), `CoFlyersGUI.mlapp`, `CoFlyersGUI_map.mlapp`.
  - `combine_modules/model_swarm.m` - the simulation loop (observation -> noise -> upper swarm control ->
    bottom control -> dynamics -> map update -> evaluation). `upper_layer/` - repeat / batch / auto-tuning
    drivers.
  - `lower_layers/<module>_module/` - motion (point_mass, point_mass_rotation, quadcopter), swarm algorithms,
    evaluation metrics, noise, map (STL obstacles, terrain PNG, shill agents), sensor (lidar), visual.
  - `xml_config_files/*.xml` - scenarios. Values are MATLAB expressions and may reference other parameters
    (`CoFlyers.map.x_range`); `utils/xml_read/read_parameter_xml.m` evaluates them and **writes** the
    `*_module_parameters.m`, `setting_parameters.m`, `swarm_module_generate_desire.m`,
    `evaluation_module_one/average.m` files that the modules call at run time (the committed copies were
    generated from `parameters.xml`).
- `matlab_simulink_ws/Simulink_Module/` - Simulink model + UDP interface for the verification system.
- `ros_ws/src/` (ROS 1 `px4_sitl_coflyers`, `udp_common`), `for_external_projects/` (PX4 launch/world files,
  Crazyswarm package), `tello_optitrack_win/` (Visual Studio solution).

## Build / run (upstream)

MATLAB R2021b+: open
`Prototype_Simulator`, run `main_rapid_prototyping.m` / `main_batch_processing.m`. Verification needs Simulink,
PX4 + Gazebo (Ubuntu 18.04) or the real hardware.

## Docker (replication)

- `Dockerfile` (`gnuoctave/octave:11.1.0` + Octave `statistics` 2.1.4 / `datatypes` 1.6.3): copies the repo to
  `/opt/CoFlyers` (writable by the non-root user `coflyers`, because the simulator regenerates its parameter
  files), keeps a pristine copy in `/opt/coflyers-pristine`, and an Octave-parsable copy of
  `Couzin2002_module_generate_desire.m` (variable `do` renamed; `do` is an Octave keyword) in
  `/opt/coflyers-overlay`. No upstream file is modified.
- `docker/octave/compat/` - put in front of the path: `read_parameter_xml.m` (Octave port: own XML tokenizer,
  char/cellstr instead of MATLAB strings, same evaluation order and same generated files),
  `read_map_param_struct.m` (cellstr STL names), `stlread.m` (ASCII/binary STL), `vecnorm.m` (vectorised;
  Octave's is ~50x slower), `pagemtimes.m`, `heaviside.m`, `datetime.m`, `getCurrentTask.m`, `+coder/`.
- `docker/octave/run_demo.m` (run by `docker/run_demo.sh`, the default CMD): (1) parses all 12 XML scenarios and
  checks that the files generated from `parameters.xml` equal the committed MATLAB-generated ones; (2) rapid
  prototyping of `parameters.xml` (64 quadcopters, Vasarhelyi) for `COFLYERS_T_RP` s (default 20); (3) a 2x2
  batch-processing grid (velocity noise {0, 0.5} x upper control period {0.1, 1.0} s, point-mass, 40 s each),
  CSV in `COFLYERS_OUT`; prints `[demo] RESULT: PASS|FAIL`. `COFLYERS_ALL_CONFIGS=1` also runs every scenario
  for 2 s.

```bash
docker build -t osrr/micros-uav__coflyers:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/micros-uav__coflyers:demo
```

Not covered: Simulink verification system, GUIs, auto-tuning (`ga`/`particleswarm`), plotting/video (visual
module disabled with `CoFlyers.visual.activate_plot=0`), parallel pools. Octave runs ~15x slower than real time
for the 64-quadcopter scenario (0.0025 s dynamics step).
