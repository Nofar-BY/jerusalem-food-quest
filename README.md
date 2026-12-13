# Jerusalem Food Quest · מסע אוכל בירושלים

**An interactive, comic-style birthday experience: a food quest through Mahane Yehuda market in Jerusalem, built as a mobile web app for one birthday girl and her two friends.**

Instead of a card, the birthday girl got a mission. Her phone guided the group from stop to stop – hummus or artichokes, knafeh, bourekas, arayes, a "stomach status check", crêpe, coffee and rugelach – with a small game at every stop and a secret side quest that unlocked during the day.

Personal project, built for a friend's birthday (2026). Built with Base44 (no-code / AI app builder), Hebrew, right-to-left, mobile first.

> The app was built for one real person and one real day. This repository documents what it does and how it was designed. Personal photos are not included, and the source code is not published.

---

## Why this project is here

Most of my portfolio is about business systems: booking, CRM, automation. This one shows another side of the same skills:

- **Product thinking for a single, very specific user** – what will make *this* person laugh, at *this* market, on *this* day.
- **A real flow with state and branching**, not just a pretty page: progress, choices that change the route, a timed event, and a session that survives a closed browser tab.
- **Privacy by design, even in a gift**: the group selfie is stored privately, the real session is reached only by a private link, and the public link shows a preview with no personal data.

## The experience

```mermaid
flowchart TD
    W[Royal welcome] --> S[Group selfie]
    S --> J[Drive to Jerusalem]
    J --> AR[Arrival at the market]
    AR --> O{Opening dish<br/>hummus or artichokes}
    O --> K[Knafeh]
    K --> B[Bourekas crime scene]
    B --> A[Arayes – hot content warning]
    A --> Q{Stomach status check}
    Q -->|Room for more| KH[Khachapuri bonus]
    Q -->|Dessert mode| C[Crêpe]
    KH --> C
    C --> CO[Coffee recharge]
    CO --> M[Marzipan rugelach]
    M --> E[Mission complete]
    S -. 20 minutes later .-> G[Secret gift side quest]
```

| Stop | What happens on the screen |
| --- | --- |
| Opening dish | Choose one of two dishes, lock the choice ("CHOICE LOCKED"), then confirm it was eaten |
| Knafeh | Approve a "summit meeting" with the knafeh |
| Bourekas | A crime scene: tap 3 suspects (bourekas, tomato sauce, egg) and they land on the plate with a SPLAT – "CASE CLOSED" |
| Arayes | A "hot content" warning label that tears open to reveal the dish |
| Stomach check | A gauge and one question: room for more? The answer changes the route |
| Khachapuri (bonus) | An official printed receipt of the statement "there's room for more" |
| Crêpe | 3 taps crack a layer of caramel until it shatters |
| Coffee | "Room service" charges a coffee battery from 3% to 100% |
| Marzipan | Legendary stop: take a tray of rugelach back home |
| Finish | "MISSION COMPLETE" with the group selfie as a polaroid |

A **croissant progress bar** moves forward with every food stop. It shows no percentages, and it counts only real food stops – the two choices along the way don't move it. Because the route can be 6 or 7 stops long, the bar calculates its position from the route the group actually chose.

## Design

**Pop comic maximalism** on the quest screens, and a **royal welcome** on the invitation screen: saturated pink and yellow on near-black, thick 4 px black borders, solid shadows, halftone dots and comic animations (stamp, burst, shatter). I directed the visual style; the illustrations were generated with ChatGPT.
| | |
| --- | --- |
| Fonts | Rubik, Frank Ruhl Libre, Bangers (comic lettering) |
| Colors | `#1a1a1a` background, `#FF3D7A` pink, `#FFD23F` yellow |
| Direction | Hebrew, right-to-left, designed for a phone held in one hand while walking through a market |

<table>
<tr>
<td align="center"><img src="screenshots/opening-choice-locked.png" width="200" alt="Opening dish choice locked"><br><sub>Opening dish – choice locked</sub></td>
<td align="center"><img src="screenshots/knafeh-approved.png" width="200" alt="Knafeh meeting approved"><br><sub>Knafeh – meeting approved</sub></td>
<td align="center"><img src="screenshots/bourekas-case-closed.png" width="200" alt="Bourekas crime scene closed"><br><sub>Bourekas – case closed</sub></td>
<td align="center"><img src="screenshots/arayes-unlocked.png" width="200" alt="Arayes hot content unlocked"><br><sub>Arayes – content unlocked</sub></td>
</tr>
</table>

## How it works

| Layer | Tool | Role |
| --- | --- | --- |
| App | Base44 (React, Vite, Tailwind CSS, shadcn/ui) | Screens, animations, routing |
| Data | Base44 database | One `QuestState` record per session |
| Server logic | Base44 backend functions | Load and save the session, selfie handling, the secret gift |
| Access | Base44 auth and row-level security | Only admins can read or change sessions |

**Three kinds of session**

| Session | How you reach it | What is saved |
| --- | --- | --- |
| Participant | A private link with a session token | The real quest, saved on the server |
| Public preview | The plain link, with no token | Nothing – state lives only in the browser |
| Admin test | The admin panel | A separate test state, so testing never touches the real quest |

The admin panel creates a private invitation link for each participant, shows the saved state of every session, and can trigger, solve or reset the secret gift for testing.

![The quest screen next to the admin test panel: jump to any screen, switch route A or B, reset single stops, and trigger the secret gift on demand](screenshots/admin-test-panel.png)

<table>
<tr>
<td align="center"><img src="screenshots/admin-invite-links.png" width="300" alt="Admin: private invitation links"><br><sub>Private invitation links (link blurred)</sub></td>
<td align="center"><img src="screenshots/admin-gift-test.png" width="300" alt="Admin: secret gift test controls"><br><sub>Secret gift test controls</sub></td>
</tr>
</table>

**Server functions**

- `questLoad` – loads a session by its private token.
- `questSave` – saves only the changes, validated on the server.
- `selfieComplete` – stores the selfie as a private file and starts the 20-minute timer for the secret gift. It is idempotent: uploading twice doesn't restart the timer.
- `giftAction` – runs the secret side quest (intro, guesses, unlock) and gives the admin tools to simulate, reset and replay it.

The state record keeps what each stop needs (choice made, items collected, crack count, battery level, timestamps), so if the phone locks or the tab closes in the middle of the market, the quest continues from the same screen.

## What I'd take from it to business projects

- **Test mode that can't touch real data** – the same idea I use for demo versions of business tools.
- **Idempotent actions** – a button pressed twice shouldn't do the thing twice. This matters as much in a booking system as in a birthday game.
- **A public link that shows nothing private** – useful whenever a client wants to share a demo.

---

Built by Nofar Barnea Yakobson · [GitHub profile](https://github.com/Nofar-BY)
