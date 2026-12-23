# SubsCaly

Live: https://jayabalanvinothkumar.github.io/SubsCaly/

A subscription calendar you can tear the pages off. Drag the curled corner to rip the month away; the next one is underneath.

- Each subscription is a tile on the day it charges, with paid and failed marks
- Rolling total of what is left to pay this month
- Weekly to two-yearly cycles, free trials, cancellation deadlines
- EUR, INR, USD, GBP and CHF (non-euro prices carry a rough euro amount)
- Icons picked from the subscription's name, with a picker, or use your own picture
- Export to a phone calendar (`.ics`), JSON backup and restore
- Works offline once opened; add it to the Home Screen from Safari's Share menu

Your subscriptions are stored only in the browser on your device. Nothing is sent to a server or kept in this repository, so use **Save backup** before clearing site data or changing phones.

## LedgerAI

Opened as an artifact inside Claude, the page reads fixed payments live from the viewer's LedgerAI connector. The hosted copy cannot reach that connector, so it uses the subscriptions entered on the device.

## Hosting

Plain static files, no build step. In GitHub: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

Icons: [Phosphor Icons](https://phosphoricons.com), MIT licence.
