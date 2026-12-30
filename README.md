# SS-PPO: Safety-Shielded Reinforcement Learning for Home Solar Batteries

An embedded AI controller that decides whether a home battery should charge, discharge or stay idle, so that the home buys less electricity from the grid. A safety shield checks every decision before it reaches the battery.

> **Looking for code and equations?** This is a university project, and its detailed design belongs to Taif University. My independent project in the same field is completely open: **[Safe Battery Control](https://github.com/fawaz-almunashit/safe-battery-control)**, with the code, the equations, a proof, experiments on real data and a [live demo](https://fawaz-almunashit.github.io/safe-battery-control/).

![3D model of the system](docs/system-model.jpg)

*Interactive 3D model of the home system, built in plain HTML, CSS and JavaScript to explain the project.*

## The problem

A reinforcement learning agent can learn when to store solar energy and when to use it. Nothing in that training guarantees that it will never drain or overfill the battery, and one wrong decision is enough to do so.

## The approach

```mermaid
%%{init: {"flowchart": {"rankSpacing": 32, "nodeSpacing": 32, "padding": 10}}}%%
flowchart TD
    A[Solar power, load, battery charge and time] --> B[PPO agent]
    B -->|proposed action| C{Safety shield<br>checks it against<br>a battery model}
    C -->|safe| D[Run the action]
    C -->|unsafe| E[Reduce the power<br>or stay idle]
```

- **PPO** (Proximal Policy Optimization) proposes an action.
- **The shield** predicts the battery charge at the end of the step. If the action would leave the allowed range, the shield reduces its power or replaces it with idle.
- **The same shield** is applied in training and on the device, so the agent learns with it in place.

In a simulation with one million random commands, the shield cut the steps outside the allowed range from 35% to zero.

## My role

I led the 12-member team, designed the controller, the safety shield and the test setup, and presented the design to the examining committee. The agent and the shield run on a Raspberry Pi 5, and an ESP32 stands in for the home over a Modbus RTU link, so the controller can be tested without high-voltage equipment.

## Status

The design stage is complete, and the design was presented to the examining committee in December 2026. The testbed has not been built yet, so the result on this page comes from simulation.

---

Senior capstone project at Taif University, led by [Fawaz Saeed Al Munashit](https://github.com/fawaz-almunashit). The report, the detailed design and the code are not published here.
