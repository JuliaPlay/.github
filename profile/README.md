<p align="center">
  <img src="https://raw.githubusercontent.com/JuliaPlay/.github/main/profile/assets/banner.png" alt="JuliaPlay: small physics simulations in Julia. Poke at them. Read them. Change them." width="100%">
</p>

<p align="center">
  <b>Small physics simulations in Julia that you can poke at.</b><br>
  Each one is a short, readable package that shows off one thing the Julia ecosystem does really well,<br>
  and each one is meant to be read, changed and extended.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Julia-1.10%2B-9558B2?style=flat-square&logo=julia&logoColor=white" alt="Julia 1.10+">
  <img src="https://img.shields.io/badge/License-MIT-171b24?style=flat-square" alt="MIT license">
  <img src="https://img.shields.io/badge/PRs-welcome-60ad51?style=flat-square" alt="Pull requests welcome">
</p>

<table>
<tr>
<td width="58%"><a href="https://github.com/JuliaPlay/PuttSolver.jl"><img src="https://raw.githubusercontent.com/JuliaPlay/.github/main/profile/assets/card-PuttSolver.gif" alt="A golf ball tries several putts, each closer, until one drops in the hole"></a></td>
<td width="42%" valign="middle">
<h3><a href="https://github.com/JuliaPlay/PuttSolver.jl">PuttSolver.jl</a></h3>
A golf ball works out its own putt on a hilly green, by taking gradients straight through the ODE solver.<br><br>
<img src="https://img.shields.io/badge/OrdinaryDiffEq.jl-60ad51?style=flat-square" alt="OrdinaryDiffEq.jl">
<img src="https://img.shields.io/badge/ForwardDiff.jl-60ad51?style=flat-square" alt="ForwardDiff.jl">
<img src="https://img.shields.io/badge/Makie.jl-3a4152?style=flat-square" alt="Makie.jl">
</td>
</tr>
<tr>
<td width="58%"><a href="https://github.com/JuliaPlay/WindTunnel.jl"><img src="https://raw.githubusercontent.com/JuliaPlay/.github/main/profile/assets/card-WindTunnel.gif" alt="Smoke curling into blue and red swirls behind three red dots"></a></td>
<td width="42%" valign="middle">
<h3><a href="https://github.com/JuliaPlay/WindTunnel.jl">WindTunnel.jl</a></h3>
Draw any shape and watch the air swirl past it: wakes, eddies and vortex streets, live. Runs on the CPU or a GPU.<br><br>
<img src="https://img.shields.io/badge/KernelAbstractions.jl-6682df?style=flat-square" alt="KernelAbstractions.jl">
<img src="https://img.shields.io/badge/Makie.jl-3a4152?style=flat-square" alt="Makie.jl">
</td>
</tr>
<tr>
<td width="58%"><a href="https://github.com/JuliaPlay/GrayScott.jl"><img src="https://raw.githubusercontent.com/JuliaPlay/.github/main/profile/assets/card-GrayScott.gif" alt="Five drops growing into a network of purple stripes"></a></td>
<td width="42%" valign="middle">
<h3><a href="https://github.com/JuliaPlay/GrayScott.jl">GrayScott.jl</a></h3>
Two chemicals, two numbers, and patterns that look alive: spots, stripes, mazes and dividing cells.<br><br>
<img src="https://img.shields.io/badge/OrdinaryDiffEq.jl-aa79c1?style=flat-square" alt="OrdinaryDiffEq.jl">
<img src="https://img.shields.io/badge/Makie.jl-3a4152?style=flat-square" alt="Makie.jl">
</td>
</tr>
<tr>
<td width="58%"><a href="https://github.com/JuliaPlay/HeatPlate.jl"><img src="https://raw.githubusercontent.com/JuliaPlay/.github/main/profile/assets/card-HeatPlate.gif" alt="Three heaters warming a metal plate, with the finite-element mesh drawn over it"></a></td>
<td width="42%" valign="middle">
<h3><a href="https://github.com/JuliaPlay/HeatPlate.jl">HeatPlate.jl</a></h3>
Click to heat a metal plate and watch the finite-element mesh carry the heat across. Show the mesh, refine it, and see how the method works.<br><br>
<img src="https://img.shields.io/badge/Ferrite.jl-e5a24a?style=flat-square" alt="Ferrite.jl">
<img src="https://img.shields.io/badge/Makie.jl-3a4152?style=flat-square" alt="Makie.jl">
</td>
</tr>
</table>

## Try one

```julia
]add https://github.com/JuliaPlay/PuttSolver.jl GLMakie
using GLMakie, PuttSolver
explore()
```

A window opens. Click to move the ball or the hole, press **Find the putt**, and watch it learn. Every JuliaPlay project works the same way: `using GLMakie, <Package>`, then `explore()`.

## Join in

<table>
<tr>
<td width="33%" valign="top">
<b>New to Julia?</b><br>
Pick a <a href="https://github.com/search?q=org%3AJuliaPlay+label%3A%22good+first+issue%22+is%3Aopen&type=issues">good first issue</a>. Each is a small change you can make in an afternoon.
</td>
<td width="33%" valign="top">
<b>Have an idea?</b><br>
<a href="https://github.com/JuliaPlay/.github/issues/new/choose">Suggest a new simulation</a>. Tell us what it would show and which Julia package does the heavy lifting.
</td>
<td width="33%" valign="top">
<b>Want to build one?</b><br>
Every project follows the same <a href="https://github.com/JuliaPlay/.github/blob/main/STYLE.md">style</a>: same colours, same window, same commands, so yours fits right in.
</td>
</tr>
</table>

<sub>We follow the <a href="https://julialang.org/community/standards/">Julia Community Standards</a>.</sub>
