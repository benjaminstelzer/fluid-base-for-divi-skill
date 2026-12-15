# Fluid Base for Divi Skill

Changing the size of one Blurb title is easy. The interesting question is what happens to the other Blurbs the next time you save your settings.

This Agent Skill helps you work with [Fluid Base for Divi](https://fluid-base-for-divi.com/) in WordPress. It helps the agent find out whether a change belongs in the shared design, in the settings for a module type or in a single module.

## How it works

- The agent checks which version of Divi renders the element and which Fluid Base settings apply.
- It follows the value from the shared variable to the field that uses it. That also helps explain why two headings with the same tag can look different.
- It keeps a one-off edit local and checks another instance that should stay unchanged.
- It distinguishes a missing connection from a deliberate exception. It won't reset all managed fields to fix a single title.

## How to use

> Use $fluid-base-for-divi to check why the text in my Theme Builder footer ignores the classic footer settings. Leave the site unchanged.

> I want fluid type on an existing Divi 5 site. Which preset keeps the current spacing?

> Make the space between the image and title smaller in this Blurb only. Keep the other Blurbs connected.

### Working with Scoville UI

If you use [Scoville UI](https://github.com/benjaminstelzer/scoville-ui), you can ask for both Skills in the same request.

> Use $scoville-ui and $fluid-base-for-divi to check the spacing on this page. Include the mobile layout and leave the site unchanged.

Scoville UI checks which elements should line up. Fluid Base helps trace the difference to a setting. For example, the space below a heading can come from the title itself, the gap between modules or both.

## Install

The Skill is designed for Codex and requires an Agent Skills host. With an export or screenshots it can explain settings, while live changes need authorized WordPress access to Divi and Fluid Base and visual checks need a browser or supplied renders. Measuring a live layout requires browser access. Scoville UI is optional. Other hosts are untested.

```text
Install this Agent Skill for all my projects from this exact package directory:
https://github.com/benjaminstelzer/fluid-base-for-divi-skill/tree/main/fluid-base-for-divi
```

This installs the Skill. You install the WordPress plugin separately.

## Limitations

A Fluid Base export saves the configuration. If you also need to recover individual edits in Divi pages, take a full site backup before replacing settings.

## Developer links

- [Skill instructions](fluid-base-for-divi/SKILL.md)
- [Design settings and examples](fluid-base-for-divi/references/design.md)
- [Setup and recovery](fluid-base-for-divi/references/setup.md)
- [Fluid Base user manual](https://fluid-base-for-divi.com/user-manual/)
