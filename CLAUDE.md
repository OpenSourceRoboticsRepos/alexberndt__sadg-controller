# sadg-controller

ROS 2 (Humble) Python package for "Receding Horizon Re-Ordering of Multi-Agent Execution Schedules" (Berndt et al., T-RO 2024):
a multi-agent plan from ECBS is turned into a Switchable Action Dependency Graph (SADG); a small MILP (python-mip, CBC) re-orders
the agents while the plan is executed, using their progress.

## Architecture
- `sadg_controller/sadg_controller/mapf/`: roadmap (CSV grid, 9 = wall, 1 = start/goal place), ECBS call (`ecbs` binary), plan parser.
  `roadmap.py` seeds `random` with 1 at import, so the launch files always draw the same starts and goals.
- `sadg/compiler.py`: Algorithm 2 (vertices, forward and reverse dependencies, groups). `sadg/sadg.py`: `optimize(horizon)`.
- `sadg/dependency_group.py`: which groups may be switched (`is_switchable`, `within_horizon`).
- `controller.py`: 2 s loop (send goals, optimise with horizon 5). `agent.py`: simulated point robot. `simulation.py`: drawing only.
- `third_party/libmultirobotplanning`: colcon wrapper of the libMultiRobotPlanning submodule (4c75fa20).

## Build and run (upstream)
`ros2 launch sadg_controller scenario.launch.xml agent_count:=8 roadmap:=test`

## Docker (replication files, not upstream)
- `docker/Dockerfile.demo`: local tree, headless (Agg), CPU only. `docker build -f docker/Dockerfile.demo -t sadg:demo . && docker run --rm --init sadg:demo`
- `docker/run_demo.sh`: README launch checked by `ros_monitor.py`, then `sadg_sim.py` (our ROS-free simulator with the paper's delay
  model and brute-force checks) and `summarise.py` (tables, figure, result line).
- `docker/large_fleet.launch.py`: 40 or more agents on few CPUs.
