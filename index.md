# PlayDeck Privacy Policy

*Last updated: September 20, 2026*

PlayDeck does not collect, transmit, or sell any user data. There is no backend server for this extension.

## What PlayDeck stores, and where

Your configured media sources and preferences (theme, accent color, popup size, controls style, and similar settings) are saved using your browser's local extension storage, on your device only. This data is never transmitted anywhere and is not synced to any account.

## What PlayDeck never collects

Browsing history, search history, or any record of what you've watched or listened to. Media metadata (title, artist, artwork) that appears in the popup lives only in memory while a tab is open and is discarded when the tab closes or the browser restarts — it is never written to storage or sent anywhere.

## Network requests

The only network activity PlayDeck initiates is:

1. The page you're already controlling.
2. An optional favicon request made directly to a source's own domain (e.g. `gaana.com/favicon.ico`) when you add it in Settings — never through a third-party tracking or favicon service.

## Permissions

PlayDeck requests the minimum permissions needed to function, and site access is granted per-domain only when you explicitly add and approve a source — never for all websites at once.

| Permission | Why |
|---|---|
| `storage` | Saves your sources and preferences locally. Nothing else is stored. |
| `tabs` | Lets the popup see open tabs' titles/URLs to match them against your configured sources. |
| `scripting` | Injects the control script only into tabs matching a source you've added and been granted access to — never all sites. |
| `alarms` | A periodic (5 min) cleanup pass that drops tracked state for tabs that no longer exist. Not used for tracking. |
| Per-site host access | Requested individually, from a real user gesture (Add Source / Test Source / Grant Access), for exactly the domain being added — never requested for the whole web up front. |
| `notifications` (optional) | Only requested if you explicitly turn on playback notifications in Settings → Behavior. |

## Contact

Questions about this policy can be sent to anish.nair02@gmail.com.
