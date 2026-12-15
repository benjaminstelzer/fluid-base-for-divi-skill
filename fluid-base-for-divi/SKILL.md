---
name: fluid-base-for-divi
description: "Use for Fluid Base for Divi in WordPress. Set up the plugin, build or audit Divi 5 and Divi 4 sites, and diagnose typography, spacing, layout widths, presets, module overrides and sync. Also use when a Divi design task involves active Fluid Base settings or --fb- variables, even if the request only mentions Schriftgrößen, Abstände or responsive layouts."
compatibility: "Agent Skills host. Designed for Codex. Guidance works from supplied evidence. Site changes require authorized WordPress access to Divi and Fluid Base. Visual checks require a browser or supplied renders. Other hosts untested."
---

# Fluid Base for Divi

Find the setting that controls the requested result. A larger heading on one page, a different size for every Blurb title and a change to the whole type scale are three different jobs.

## Establish the scope

Use the site's actual Divi and Fluid Base versions, active theme, preset and enabled panels. Check a representative module and the template that renders it. A Divi 5 site can still render legacy modules. A ZIP in a project folder proves neither activation nor configuration. If access is limited, explain what the available settings, export or screenshots establish and which check would resolve the remaining uncertainty.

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

Preserve intentional exceptions, responsive states and Divi presets. Prefer an existing Fluid Base assignment or a supported Divi setting. If neither controls the affected element, explain the gap and scope any CSS to that element. Avoid recreating a parallel scale with fixed sizes, new clamp formulas or broad overrides.

## Check the result

Compare the target with another instance that should follow it and one that should stay unchanged. After a save, check the panel result, sync status where applicable and a fresh page load. For visual work compare the front end with the Builder at narrow, intermediate and wide widths. Inspect the actual text or control, its computed value and the winning declaration. A variable existing in the stylesheet only proves that it was defined.

Report the setting changed, its reach, what you observed and any unverified state. Keep site-specific details out of reusable instructions. For version differences consult the installed controls and the [Fluid Base manual](https://fluid-base-for-divi.com/user-manual/).
