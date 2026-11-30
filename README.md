# Discord proper light theme

Discord keeps voice and video calls black even in light mode. This QuickCSS makes the call
view match the light theme.

| Before | After |
| --- | --- |
| ![Before](screenshots/before.png) | ![After](screenshots/after.png) |

## What it changes

- Light call background instead of black
- No dark fade behind the call controls on hover
- Channel name that stays readable on light backgrounds and on channels with a dark gradient
- White mute and device icons on the name tags
- Dark speaker and chat icons in the call header
- Readable header pills (like ACTIVE)

## Install

Needs a client mod with custom CSS, like [Vencord](https://vencord.dev) or Vesktop.

1. Settings, Vencord, turn on **Enable Custom CSS**.
2. Themes, **Edit QuickCSS**, paste in `light-calls.css`.

It applies right away, no restart needed.

## Notes

Discord's class names are generated and change with updates, so the rules match on parts of
class names (`[class*="callContainer"]`). If something stops working after an update, inspect
the element (Cmd+Option+I) and adjust the selector.

Client mods are against Discord's terms of service. Use at your own risk.
