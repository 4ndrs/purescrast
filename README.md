# PureScrast

Record a region on macOS, Wayland or X11 using the same controls.
In mpv, the goal is to start recording as soon as you finish drawing
the cropbox.

**Planning stage.** There is no installable build yet. The [project plan](https://github.com/4ndrs/purescrast/issues/1)
tracks the first experiments and open decisions.

## First experiments

- [Try a single recording shortcut in mpv](https://github.com/4ndrs/purescrast/issues/3) with the [PureMPV](https://github.com/4ndrs/PureMPV) cropbox.
- [Compare platform support and controls](https://github.com/4ndrs/purescrast/issues/4) with [scrast](https://github.com/4ndrs/scrast), the existing X11 recorder.
- Test the same recording scenario on [Wayland](https://github.com/4ndrs/purescrast/issues/5), [macOS](https://github.com/4ndrs/purescrast/issues/6) and [X11](https://github.com/4ndrs/purescrast/issues/7).

On the desktop, the plan is to [share a region selector](https://github.com/4ndrs/purescrot/issues/9)
with [PureScrot](https://github.com/4ndrs/purescrot). Inside mpv, PureScrot is
[matching PureMPV’s cropbox](https://github.com/4ndrs/purescrot/issues/8).
The recording experiment focuses on starting quickly.

See the [glossary](GLOSSARY.md) for capture terminology and the
[development guide](AGENTS.md) for checks and contributions.
