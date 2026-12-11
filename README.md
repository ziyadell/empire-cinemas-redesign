<div align="center">

# Empire Cinemas — Homepage Redesign

**Same brand, easier booking.** An unofficial UI/UX concept for the Empire Cinemas KSA homepage.

**[Open the live concept](https://ziyadell.github.io/empire-cinemas-redesign/)**

<a href="https://ziyadell.github.io/empire-cinemas-redesign/"><img src="docs/empire.gif" width="860" alt="Empire Cinemas redesign on desktop and phone: hero carousel, now-showing grid, offers"></a>

</div>

> Portfolio concept only. Not affiliated with or endorsed by Empire Cinemas. Posters and titles belong to their owners.

## The problem

Booking a film on the current homepage means fighting a busy red header, a hero banner that hides the title, and a quick-booking bar where every dropdown looks the same and nothing tells you which one comes next. The branch you picked is forgotten, and a chat bubble sits over the posters.

## What changed

![Before and after](before-after.png)

| | Current site | Redesign |
| :-- | :-- | :-- |
| **Branch** | Picked in a pop-up, asked again later | Chosen once from the header and remembered |
| **Booking** | Four identical dropdowns | Numbered steps (cinema → film → date → time); each field unlocks the next |
| **Hero** | Poster art cropped behind text | One film at a time: a 3D poster that tilts with the cursor, title, rating, genre and one clear *Book now* |
| **Type** | Mixed fonts, small labels | One family (IBM Plex Sans Arabic + IBM Plex Sans) with large, readable titles |
| **Mobile** | Desktop layout squeezed down | Bottom sheets for filters and booking, thumb-reachable actions |

## Highlights

- **Guided quick booking.** The bar shows where you are and what's next, so a ticket is four taps.
- **Interactive posters.** Real depth and light on hover, without slowing the page.
- **Now showing / coming soon** grid with genre and language filters and age-rating badges.
- **Assistant that answers from the page's own data:** films, showtimes and cinemas, in place of the generic chat widget.
- **Remind me** on coming-soon titles, for when booking opens.
- **Light and dark themes** and an Arabic / English switch.

## Brand kept intact

![Brand: type, logo and colour, before and after](brand-before-after.png)

The black, red and yellow of the original identity stay; only hierarchy, spacing and type change.

## Built with

| | |
| :-- | :-- |
| Markup and logic | One self-contained `index.html` (HTML, CSS, vanilla JavaScript) |
| Type | IBM Plex Sans Arabic, IBM Plex Sans |
| Hosting | GitHub Pages, mirrored on Vercel |
