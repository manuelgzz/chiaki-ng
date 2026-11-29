# Chiaki-NG shared interface design

Use the same visual language in the Qt desktop app (Windows and Linux) and the Android client. Keep input and layout native to each platform: desktop remains keyboard/controller friendly; Android remains touch friendly and adjusts to portrait, landscape, and handheld screens.

## Shared tokens

| Token | Value |
| --- | --- |
| Background | `#0B1220` |
| Surface | `#111D2D` |
| Raised surface | `#1B2B40` |
| Accent and focus | `#00A7FF` |
| Primary text | `#E6EDF5` |
| Card corner radius | `16` logical pixels / dp |
| Card elevation | `2` dp on Android; subtle border on desktop |

## Interaction

- Use the blue accent for selected, focused, and primary actions.
- Keep focus visible for controller and keyboard navigation on desktop.
- Preserve Android minimum touch targets and avoid desktop-only hover interactions.
- Keep the stream view full-screen; apply the shared palette to menus and status overlays without covering gameplay.
