# JuliaPlay

Small physics simulations in Julia that you can poke at. Each one is a short, readable package that shows off one thing the Julia ecosystem does really well, and each one is meant to be read, changed and extended.

<table>
<tr>
<th><a href="https://github.com/JuliaPlay/PuttSolver.jl">PuttSolver.jl</a></th>
<th><a href="https://github.com/JuliaPlay/WindTunnel.jl">WindTunnel.jl</a></th>
<th><a href="https://github.com/JuliaPlay/GrayScott.jl">GrayScott.jl</a></th>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/JuliaPlay/PuttSolver.jl/main/assets/demo.gif" width="300" alt="A golf ball tries several putts, each closer, until one drops in the hole"></td>
<td><img src="https://raw.githubusercontent.com/JuliaPlay/WindTunnel.jl/main/assets/demo.gif" width="300" alt="Smoke curling into blue and red swirls behind three red dots"></td>
<td><img src="https://raw.githubusercontent.com/JuliaPlay/GrayScott.jl/main/assets/demo.gif" width="300" alt="Five drops growing into a network of purple stripes"></td>
</tr>
<tr>
<td>A golf ball works out its own putt on a hilly green, by taking gradients straight through the ODE solver.</td>
<td>Draw any shape and watch the air swirl past it: wakes, eddies and vortex streets, live.</td>
<td>Two chemicals, two numbers, and patterns that look alive: spots, stripes, mazes and dividing cells.</td>
</tr>
<tr>
<td>OrdinaryDiffEq.jl · ForwardDiff.jl · Makie.jl</td>
<td>KernelAbstractions.jl · Makie.jl</td>
<td>OrdinaryDiffEq.jl · Makie.jl</td>
</tr>
</table>

## Try one

```julia
]add https://github.com/JuliaPlay/PuttSolver.jl GLMakie
using GLMakie, PuttSolver
explore()
```

## Join in

- New to Julia? Look for issues labelled [good first issue](https://github.com/search?q=org%3AJuliaPlay+label%3A%22good+first+issue%22+is%3Aopen&type=issues), small changes you can make in an afternoon.
- Have an idea for a new simulation? [Open an issue here](https://github.com/JuliaPlay/.github/issues/new/choose). Every JuliaPlay project follows the same [style](https://github.com/JuliaPlay/.github/blob/main/STYLE.md), so a new one fits right in.
- We follow the [Julia Community Standards](https://julialang.org/community/standards/).
