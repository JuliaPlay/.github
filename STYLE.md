# The JuliaPlay style

Every JuliaPlay simulation looks and works the same way, so once you have used one you know them all.
If you want to add a new one, follow this page.

## Look

- The theme lives in [`theme/theme.jl`](theme/theme.jl). Each package copies it verbatim to `src/theme.jl`,
  and CI checks the copy matches this repo. Change the theme here first, then update the copies.
- Dark background and lighter tints of Julia's four logo colours, plus one accent per project:

  | name     | hex       | used for |
  |----------|-----------|----------|
  | `blue`   | `#6682df` | WindTunnel's accent |
  | `green`  | `#60ad51` | PuttSolver's accent |
  | `purple` | `#aa79c1` | GrayScott's accent |
  | `amber`  | `#e5a24a` | HeatPlate's accent: heat needs a warm colour |
  | `red`    | `#d5635c` | the thing you touch, in every project: the hole, the obstacle you draw, the drop you place |

- Each project has one accent colour. Scalar fields use `play_colormap(accent)`, signed fields use
  `play_diverging()`.

## Window

Built with `play_figure(title, subtitle; accent)`:

```
+-------------------------------------------------------------+
| Title                                                        |
| one line on what you are looking at                          |
+-----------------------------------------------+-------------+
|                                               | SECTION     |
|            the simulation                     | sliders     |
|                                               | buttons     |
|                                               |             |
+-----------------------------------------------+-------------+
| status line (accent colour)                   |   JuliaPlay |
+-------------------------------------------------------------+
```

- Mouse on the simulation does the one obvious thing (place, draw, drop). Everything else is a slider or a button.
- The status line says what is happening in plain words ("attempt 7, missed by 12 cm").

## Code

- One package per simulation, named after what it does: `PuttSolver.jl`, `WindTunnel.jl`, `GrayScott.jl`.
- The package depends on `Makie`, never on a backend. Users pick one:
  `using GLMakie` for the live window, `using CairoMakie` for files.
- Every package exports the same three functions:
  - `explore()` opens the live window and runs until you close it.
  - `build_explorer()` builds the same window without showing it and returns `(; fig, state)`.
    `<Package>.advance!(state)` moves it on by one frame. Tests and `demo` drive the window this way.
  - `demo(path = "demo.gif")` records the short clip used in the README.
  - These names are exported by every project, so with two loaded in one session call them by package:
    `PuttSolver.explore()`.
- The physics lives in plain functions with no plotting, so it can be tested and reused on its own.
- Use the community packages that do the job well (OrdinaryDiffEq, ForwardDiff, KernelAbstractions, ...)
  and name them in the README. Showing what they can do is half the point.
- Julia 1.10 and newer. MIT licence.
- Releases: register with `@JuliaRegistrator register` in a commit comment; the TagBot workflow (copy of
  `templates/TagBot.yml`) then tags the release.
- Docstrings on exported functions; keep other comments rare and short.

## README

Same sections, same order:

1. The GIF.
2. One line: what it is.
3. **Try it**: three lines, from `]add` to `explore()`.
4. **What you're seeing**: one paragraph in plain words, no equations.
5. **How it works**: the model and the method, equations welcome.
6. **Built with**: the Julia packages that do the work, linked.
7. **Play with the code**: two or three ideas for changes, linking the `good first issue` label.
8. **Where to go next**: two or three production packages for people who want to go further, one line each.

## GIF

`demo("demo.gif")` records 960x576 at 20 fps for about 6 seconds. Commit it as `assets/demo.gif`, shown at the top of
the README. If it is bigger than about 3 MB, re-encode it first (this took WindTunnel from 5.8 MB to 3.7 MB):

```
ffmpeg -i demo.gif -vf "fps=15,scale=720:-1:flags=lanczos,split[a][b];[a]palettegen=max_colors=64:stats_mode=diff[p];[b][p]paletteuse=dither=bayer:diff_mode=rectangle" -loop 0 assets/demo.gif
```

The org page uses a smaller copy of each demo, kept in this repo as `profile/assets/card-<Name>.gif` (600 px wide,
12 fps, 64 colours, same command with `fps=12` and `scale=600`), so the front page stays light.
