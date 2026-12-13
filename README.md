<h1 align="center">Anylogic - Multi-Method Simulation Platform on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-166534?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Anylogic - agent-based modelling, discrete event simulation, system dynamics, road traffic library</i></p>

<p align="center"><img src="./assets/cover.png" alt="Anylogic on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://datalogic5.github.io/anylogic/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Anylogic

Anylogic is a multi-method simulation modelling environment from The AnyLogic Company. It combines agent-based, discrete event, and system dynamics modelling in one Windows desktop application, with custom Java extensibility plus GIS and road traffic libraries for operations research and simulation analysts.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 2-core x64, 2.0 GHz | 4-core or more, 3.0 GHz |
| RAM | 8 GB | 16 GB or more |
| GPU or network | OpenGL 2.0 capable | Dedicated GPU, 4 GB VRAM |
| Storage | 4 GB free disk space | SSD with 20 GB free |
| Java | Bundled JRE | JDK 17 for custom Java code |

## Recipes

### Recipe N: Build an agent-based population model

Create a population of agents that move and interact on a canvas.

1. In the Palette, drag **Agent** onto the canvas and name the agent type.
2. Open the agent type and add a **Statechart** with two states and a transition.
3. Return to **Main**, drag **Population** from the Agent palette and set the number of agents.
4. Set the environment space type and run the model with the **Run** button.

**Gotcha:** Agent animation coordinates default to the agent's local space, so agents may overlap until you define a network or continuous space.

### Recipe N: Configure a discrete event process flow

Model a service queue using the Process Modeling Library.

1. Drag **Source**, **Queue**, **Service**, and **Sink** blocks onto Main in sequence.
2. Connect the blocks left to right with the port connectors.
3. Select **Source** and set arrival rate and interarrival time distribution.
4. In **Service**, set capacity and delay time, then run the simulation.

**Gotcha:** Block capacity is a resource count, not a throughput rate, so setting capacity to 1 still serializes service unless delay time is zero.

### Recipe N: Add a system dynamics stock and flow

Combine feedback loops with a stock-and-flow diagram.

1. Open the **System Dynamics** palette and drag a **Stock** onto the canvas.
2. Add a **Flow** and connect it between two stocks or to a cloud.
3. Drag a **Parameter** and **Variable** and link them into the flow equation.
4. Right-click a stock and open **Properties** to set its initial value.

**Gotcha:** Flow rates evaluate in model time units, so a rate typed in per hour behaves differently when the model time unit is days.

### Recipe N: Import a GIS map and add routes

Place agents on a real geographic map with road routing.

1. From the **GIS** palette, drag **GIS Map** onto Main and search for a location.
2. Drag **GIS Route** or **GIS Point** onto the map and click to place nodes.
3. Set the map tile provider in the GIS Map properties panel.
4. Connect a road agent to the routes and run the model.

**Gotcha:** Map tiles download at runtime, so offline runs show blank geography unless you cache tiles or embed a static map.

### Recipe N: Extend a model with custom Java code

Add a custom function using the built-in code editor.

1. In the **Projects** panel, right-click the model and choose **New > Function**.
2. Name the function, set the return type and arguments, and write Java in the body.
3. Call the function from an event action or a block property field.
4. Compile with **Build Model** and check the **Problems** view.

**Gotcha:** The default package name matters. Moving a class into a new package breaks imports unless you update every reference.
​
### Recipe N: Run a parameter variation experiment

Sweep a parameter across runs and compare outputs.

1. Right-click the model in **Projects** and choose **New > Experiment > Parameter Variation**.
2. Set the parameter range, number of runs, and iteration step.
3. Add a dataset or chart output to capture the metric per run.
4. Run the experiment and inspect results in the **Analysis** view.

**Gotcha:** Variation runs execute sequentially by default, so large parameter grids take much longer than a single simulation.

## FAQ

### ### How do I export a model as a standalone Java application?
​
Use **File > Export > Java Application** to generate a self-contained build. You set the main class and model name in the export dialog, and the resulting folder runs with the bundled JRE.

### ### Can I connect Anylogic to an external database during simulation?

Yes. Use the **Database** palette or JDBC calls in custom Java code, and configure the connection in **Model Properties > Advanced**. Data reads and writes occur at model runtime.

### ### What is the difference between a library block and a custom agent?

Library blocks come from palettes such as Process Modeling Library and are prebuilt. Custom agents are types you create, with their own statecharts, parameters, and Java methods.

### ### How do I switch the model time unit from days to hours?

Open **Model Properties > Time** and change the time unit field. All rates, delays, and event timings then re-interpret against the new unit, so review every time expression after changing it.

## Notes

Anylogic is a trademark of The AnyLogic Company. This page is an independent resource and is not affiliated with, endorsed by, or sponsored by The AnyLogic Company or its subsidiaries.

<!-- m:147ecf0b9a -->

