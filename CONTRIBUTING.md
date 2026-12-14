# Contributing to JuliaPlay

Thanks for stopping by. JuliaPlay projects are small on purpose, so they are a good place for a first
Julia contribution.

## Getting set up

```julia
]dev https://github.com/JuliaPlay/PuttSolver.jl
]add GLMakie
]test PuttSolver
using GLMakie, PuttSolver
explore()
```

## Making a change

1. Pick an issue, or open one to say what you want to try. Issues labelled `good first issue` are small and
   self-contained.
2. Keep the physics in plain functions and the plotting in `explore` and `demo`.
3. Run the tests. If you changed what the window shows, attach a screenshot to the pull request.
4. Follow the [style](https://github.com/JuliaPlay/.github/blob/main/STYLE.md): same theme, same window, same README sections. The theme lives in this repo;
   if you change it here, the "Theme matches JuliaPlay" check in each project goes red once the change is merged, until its copy is updated.

## A new simulation

Open an issue in [JuliaPlay/.github](https://github.com/JuliaPlay/.github/issues/new/choose) with what it would show and which Julia package does the heavy lifting.
New projects follow [STYLE.md](https://github.com/JuliaPlay/.github/blob/main/STYLE.md) and copy [theme/theme.jl](https://github.com/JuliaPlay/.github/blob/main/theme/theme.jl) verbatim.

Everyone taking part follows the [Julia Community Standards](https://julialang.org/community/standards/).
