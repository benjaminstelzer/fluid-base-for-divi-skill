---
name: fluid-base-for-divi
description: "Explain, set up and use Fluid Base for Divi in WordPress. Use for questions about what the plugin does, when to adopt it, how its fluid type and spacing scales reach Divi 5 or Divi 4, and how to manage presets, field exceptions, sync and recovery. Pair with scoville-ui for design work and consistency checks when Fluid Base is active or --fb- variables appear, including typography, spacing, widths, Schriftgrößen and Abstände."
compatibility: "Agent Skills host. Designed for Codex. Guidance works from supplied evidence. Site changes require authorized WordPress access to Divi and Fluid Base. Scoville UI is optional. Visual checks require a browser or supplied renders. Measuring live layout needs browser access. Other hosts untested."
---

# Fluid Base for Divi

Fluid Base is a WordPress plugin that gives a Divi site a shared set of font sizes, spacing and layout defaults. You still build pages in Divi. Use Fluid Base when the same design decisions should carry through to new content and existing layouts without entering a phone, tablet and desktop value on every module. A single unusual heading is usually a local Divi edit.

## How a setting reaches the page

1. **Define the values.** In WordPress open Divi → Fluid Base → Setup → Fluid Base Setup. Set the viewport range, the starting sizes and growth for Body, H1 and spacing. The plugin derives named sizes and outputs CSS variables using `clamp()` for fluid values. Fluid sizes change continuously with the viewport between the two limits and hold their endpoint values beyond them. A scale with zero growth stays fixed.
2. **Connect the fields.** An override tells Fluid Base where to apply a value. A preset can make many connections at once. An area assignment can cover a template, a module assignment can cover connected instances of one type, and an individual Divi field can use a variable directly where supported. An enabled override can also supply a fixed value where the field accepts CSS.
3. **Follow the result.** Divi 5 exposes shared values through Divi variables. Override Sync can update supported saved Builder fields and records their original state. Divi 4 applies shared styling through CSS and leaves saved page content intact. A variable can exist even when no override uses it. Check the actual field, any local exception and the rule that wins on the page.

For example, increasing the spacing scale can change both card padding and section padding. If only the cards need more room, assign a larger existing step to the relevant card padding. If just one card differs, edit that instance. A change to column order at phone width still belongs in the layout settings.

For a product question, explain the benefit and trace one relevant example. For an existing site, distinguish adopting fluid type alone from also replacing spacing and layout defaults. No site access is needed for that. For a site task, apply the steps below to the affected elements.

Use the [online user manual](https://fluid-base-for-divi.com/user-manual/) for control names and procedures. Start with [how the design applies](https://fluid-base-for-divi.com/user-manual/#before-you-start) or [the worked example](https://fluid-base-for-divi.com/user-manual/#blurb-example). Match the instructions to the installed version. If the manual is unavailable, use the bundled references and mark unverified version details.

## Working with Scoville UI

For a Divi interface task, use the installed `scoville-ui` Skill alongside this one when available and allowed. Read it before choosing tools or making changes. Skip it when excluded. Fluid Base works independently for setup, transfers and recovery.

- **Scoville UI** determines the UI scope, audit or implementation mode, evidence allowed, accessibility, layout and consistency checks. Apply its WordPress admin guidance to supported admin screens. A visitor-facing Divi page follows the frontend rules even when edited from WordPress.
- **Fluid Base** identifies the active design settings, affected areas, variable assignments, Divi controls and saved-field behavior. A preset's shipped values describe a starting point. Use the project's actual design and intentional exceptions to decide what should match.
- Use one inspection and one report. For each issue connect the expected relationship to the responsible setting, the affected instances and the evidence. A computed size can explain the result. It cannot establish the intended size by itself.

Apply the selected mode to all examples and linked procedures below. For source review use the supplied files and authorized static evidence. For an appearance audit follow the permitted rendered checks without saving. During implementation a save, reload, browser check, repair or publication still needs to fit the task and evidence route. A missing check stays unverified.

## Establish the scope

Use the site's actual Divi and Fluid Base versions, active theme, preset and enabled panels. Identify the affected modules and the templates that render them. A Divi 5 site can still render legacy modules. A ZIP in a project folder proves neither activation nor configuration. If access is limited, explain what the available settings, export or screenshots establish and which check would resolve the remaining uncertainty.

For instructions, give the shortest route through the relevant controls in the user's language. For an audit, inspect without saving. For implementation, keep changes within the requested scope. An instruction to adjust one page does not authorize applying a site-wide preset. If Fluid Base is absent, use the site's existing tools unless installation is part of the task.

## Choose where to work

| Intended change | Check first |
| --- | --- |
| New installation, adoption on an existing site, switch of preset | [Setup and recovery](references/setup.md) |
| The same change across several connected roles | Divi → Fluid Base → Setup → Fluid Base Setup. Inspect who consumes the variable before editing it. |
| A specific use of a shared size, rhythm, width or gap | [Design settings](references/design.md). Change the assignment if other uses of the same variable should stay unchanged. |
| All connected instances of one module type | Per-Module Overrides → that module → the relevant panel and enable switch. |
| A single field or instance | Its native Visual Builder settings and Fluid Base controls. See [field behavior](references/design.md#one-exception). |
| Values revert, a change is missing, import, reset or deactivation | [Sync and recovery](references/setup.md#when-a-value-does-not-stick). Distinguish repair, replacement and restoration before acting. |

Preserve intentional exceptions, responsive states and Divi presets. Prefer an existing Fluid Base assignment or a supported Divi setting. Before adding CSS, show which requirement the supported settings and existing components cannot meet. Apply any necessary exception at the narrowest responsible layer. Avoid recreating a parallel scale with fixed sizes, new clamp formulas or broad overrides.

## Check the result

For a local change, identify what should change and what must stay unchanged. For a consistency audit, cover the requested regions and variants, including shared templates, responsive states and intentional exceptions. Group by purpose across module types. For example, a link styled as an action and a form submit button may need equal outer heights even though Divi exposes different settings.

Use the evidence selected above. After authorized settings changes check the panel result and relevant sync status. When rendered checks apply, inspect the winning declaration and the visible result at the affected widths. Compare Builder and frontend only where both matter. A defined variable alone cannot show that the element uses it. Report observed results separately from intended effects.

For a diagnosis, trace one concrete path from the variable or fixed input through its assignment to the resulting field. If the evidence stops at configuration, say which part of the result remains unknown.
