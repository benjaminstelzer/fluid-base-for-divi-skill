---
name: fluid-base-for-divi
description: "Use for WordPress sites using Fluid Base for Divi 5 or Divi 4. Covers plugin setup, presets, module overrides, sync and recovery. Pair with scoville-ui for design work and consistency checks when Fluid Base is active or --fb- variables appear, including typography, spacing, widths, Schriftgrößen and Abstände."
compatibility: "Agent Skills host. Designed for Codex. Guidance works from supplied evidence. Site changes require authorized WordPress access to Divi and Fluid Base. Scoville UI is optional. Visual checks require a browser or supplied renders. Measuring live layout needs browser access. Other hosts untested."
---

# Fluid Base for Divi

Find the setting that controls the requested result. A larger heading on one page, a different size for every Blurb title and a change to the whole type scale are three different jobs.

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

For version differences consult the installed controls and the [Fluid Base manual](https://fluid-base-for-divi.com/user-manual/).
