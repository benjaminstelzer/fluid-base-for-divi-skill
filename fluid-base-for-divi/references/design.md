# Applying the design

## Find the right area

In WordPress open Divi → Fluid Base. Look at what renders the element before choosing a panel.

| Element | Starting point |
| --- | --- |
| Builder content, including Theme Builder templates | Setup → Divi Builder Area Overrides for shared text spacing and stacking behavior. Use Per-Module Overrides for a particular module type. |
| Classic theme body, sidebar, footer, comments or form | Setup → Classic Theme Area Overrides. Check the matching area and role. |
| Classic menu or footer text linked to the Theme Customizer | Check Typography Font Size in Divi Builder Area Overrides and the corresponding Customizer setting. |
| Widget text inside a Divi Sidebar module | Classic Theme Area Overrides → Typography Font Size has specific widget entries. |
| A form or control rendered by another plugin | Inspect the real markup and styles. A surrounding Divi module does not guarantee control of the nested fields. |

A page may combine all of these. Check what the installed version exposes. Missing controls can reflect the module's native layout, disabled parent options, a filter, the Divi version or an inactive integration.

## Typography

In Setup → Fluid Base Setup check **Fluid Scaling Range** and **Typography Variables**. Record the lower and upper viewport bounds. Compare the same role below, within and above the range. If both endpoints are too small, review the starting size. If the small size works, adjust growth and recheck the large end. Zero growth holds that scale constant. Changing the range affects more than one role.

Choose H1 through H6 in Divi according to the document outline. Then assign the visual size for that role. For supported module titles check the mapping for the actual heading level under Per-Module Overrides → module → Typography Overrides. Different tags can share a visual size. **No module override** can still leave an area assignment in effect.

Example: Two card titles look different. Inspect their tags, module types and connected sizes. If a Blurb and a Text module should match, map the relevant roles to one existing variable. If only one card is exceptional, leave both module defaults intact. Check computed font size, weight, line height, wrapping and any narrower responsive value after saving.

## Spacing

**Spacing Variables** defines the scale. **Vertical Rhythm & List Indent Variables** covers text flow. Inspect the panel that consumes a value before changing the scale.

- Between sections, check Section padding, Row padding, column behavior, and the first or last module's margin.
- Within a module, look under **Spacing Overrides → Module Elements** for named parts. A Blurb title's bottom padding and the module's bottom padding change different distances.
- Between children in a Divi 5 container, inspect **Layout Gap** where available, including stacking on small screens. In a form, measure label-to-input spacing separately from the space between field groups. A wrapper gap and a field margin can both contribute.
- An empty margin side keeps Divi's spacing. Enter zero only to deliberately remove it. Check the hint for other blank fields. **Load style values** fills the panel from the active preset. Review the changes before saving.

Measure from the visible content or control to its neighbour. For equal button heights compare the outer boxes including borders and padding, then check line height and icon placement. A typography change alone cannot align every control.

## Width

**Website Content Width** limits the maximum in pixels. The website override must be active before assigning separate header or footer maxima. **Row Width** sets how much available space regular rows and classic containers use before that cap. A row at 80% of 1,000 px uses 800 px even with a 1,200 px maximum. Equal maxima alone will not line up those edges.

If the copyright line starts farther in than a Builder row, compare the classic footer container, row width, maximum and inner padding at the same viewport. A row's explicit Width or Max Width can win. Check device and hover values too. Nested rows retain native sizing. The admin screen's UI Max Width only changes the settings screen.

## One exception

In Divi 5 open the module's **FB** controls and inspect the individual field. Edit only the intended Divi value, save and compare a second connected instance. Respect any saved opt-out. To undo the exception, choose the intended destination.

| Action | Result |
| --- | --- |
| Replace My Value with Fluid Base | Use the current shared value again. |
| Restore Previous Value | Replace the later edit with the recorded original, which may be empty. |
| Reset to Divi Default | Clear the local value for native inheritance when no usable original is available. |

In Divi 4 use the floating Fluid Base control to disconnect the relevant group. Record the other sides first and preserve them when entering local spacing. Re-enable the group to reconnect it. Divi 4 numerical fields cannot consume CSS variables and lack native Layout Gap.

## Reuse variables in custom elements

Prefer the variable picker in compatible Divi 5 fields. For custom markup inspect the live styles on its actual ancestor. Examples of CSS references are `var(--fb-font-size-0)`, `var(--fb-space-m)` and `var(--fb-line-height-body)`. Verify each one exists, resolves in context and matches the intended role. A CSS name and a Divi variable ID can differ. Use the picker or inspect an existing saved field instead of constructing IDs.

For example, where both tokens resolve and the element should follow the body scale and medium spacing:

```css
.event-card__description {
  font-size: var(--fb-font-size-0);
  padding-block: var(--fb-space-m);
}
```

Check whether existing padding or layout gap already provides that space. If the plugin may be deactivated, agree on the fallback and test the resulting page.
