# 5 · Verification checklist

Build, install, and for your Look check **overlay Mode tab, overlay Settings tab, and the companion**, in **dark and light**:

- [ ] Card fills/borders read correctly (no card-on-card or text-on-same-color).
- [ ] Quick-tile **selected** state is obvious; labels aren't clipped.
- [ ] Nav bar: the **selected** item's label is visible **and** its highlight is centered on the icon.
- [ ] Gauges: CPU/GPU/PWR/RAM **labels + values fit** (no top/side clipping) at both 2×2 and 1×4.
- [ ] TEMP/FAN values fit in both the stacked and 2-column forms.
- [ ] FPS card: the `60Hz/120Hz` corner label and the big counter fit, in your font.
- [ ] Sliders, dialogs (fan/controller/theme/focus), and the backdrop all match the Look.
- [ ] Run **[`docs/overlay-look-ui-audit.md`](https://github.com/BrianJr03/command-panel/blob/main/docs/overlay-look-ui-audit.md)** (a ready-made screenshot-audit prompt) and fix anything it flags.

When it passes in both themes on a device, open a PR with before/after screenshots of each tab.

---

Back to [[Home|Home]].
