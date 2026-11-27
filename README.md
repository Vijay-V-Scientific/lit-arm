# lit-arm — sim-to-real on a fixed-base manipulator (UR5e)

Part of **[LitSim](https://github.com/Vijay-V-Scientific/litsim)** by V-Scientific
— a light MuJoCo simulation, control and task layer for robotics research.

This repo is the research home for LitSim's **manipulator** experiments: does a
pick-and-place controller tuned on one simulated UR5e survive a UR5e whose mass,
friction and actuator gain are wrong? That single question *is* sim-to-real, and
it is the difference between a video and a working robot.

## The experiment

The arm must reach a sequence of pick/place points on the workbench. Two controllers:

- **open-loop** — a finite-gain servo (gravity comp + position term) with **no
  feedback**: it trusts the model it was tuned on.
- **closed-loop** — the same, plus encoder feedback that removes whatever the
  hardware got wrong.

LitSim then randomises the hardware — **mass ±30%, damping 0.4–2.5×, actuator gain
±30%**, plus command latency, motor lag, sensor latency, noise, bias and coulomb
friction on the wire (the full `LoopbackBridge`) — and runs the *same* controller on
16 worlds it was never tuned for.

## Measured result

| | open-loop | closed-loop |
|---|---|---|
| nominal UR5e, max landing error | 15.3 mm | 0.2 mm |
| 16 randomised hardware worlds (20 mm tol.) | **0 / 16** | **16 / 16** |
| worst / median error on those worlds | 202 mm / 87 mm | 3.0 mm / 2.2 mm |

The open-loop arm cannot hold even the *nominal* model — gravity droop alone puts
it 15 mm off — and randomising mass sends it 9 cm into the wrong place. Encoder
feedback closes the gap on every world.

## Install & run

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt        # pulls LitSim, mujoco, mujoco-menagerie
python ur5e_pick_place_s2r.py          # add --worlds 32 for more samples
```

Headless (no display): prefix with `MUJOCO_GL=egl`.

## Files

- `ur5e_pick_place_s2r.py` — the whole experiment; prints the table above.

Everything else (physics, the bridge, domain randomisation, controllers) is
imported from the `litsim` package.
