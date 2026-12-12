<div align="center">

<a href="https://arena-match-booking.vercel.app"><img src="assets/banner.svg" alt="Matchday Arena: 3D stadium seat booking" width="100%"></a>

<p>
  <a href="https://arena-match-booking.vercel.app"><img src="https://img.shields.io/badge/Live%20site-arena--match--booking.vercel.app-ff5f14?style=for-the-badge&logo=vercel&logoColor=white" alt="Live site"></a>
</p>
<p>
  <img src="https://img.shields.io/badge/Three.js-r170-000000?style=flat-square&logo=threedotjs" alt="Three.js">
  <img src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/WebGL-2-990000?style=flat-square&logo=webgl&logoColor=white" alt="WebGL">
  <img src="https://img.shields.io/badge/Hosted%20on-Vercel-000000?style=flat-square&logo=vercel" alt="Vercel">
  <img src="https://img.shields.io/badge/Seats-43%2C924-d6232f?style=flat-square" alt="43,924 seats">
</p>

### [▶ Open the live site](https://arena-match-booking.vercel.app)

</div>

A fully 3D stadium in the browser. Fans start above the arena and its park, fly into a stand, zoom into a block, and pick their exact seat. Before they confirm, they see the real view from that seat. Live screens around the bowl play football clips, and the same experience works on laptops and phones.

> This repository is the showcase only: demo recordings, screenshots, how it was built, and how it works.

---

## See it in action

<table>
  <tr>
    <td width="70%" align="center"><b>Laptop</b><br><a href="https://arena-match-booking.vercel.app"><img src="assets/demo.gif" alt="Laptop demo: aerial view, stand, block, seat, ticket, view from the seat" width="100%"></a></td>
    <td width="30%" align="center"><b>Phone</b><br><a href="https://arena-match-booking.vercel.app"><img src="assets/demo-mobile.gif" alt="Phone demo of the same flow" width="100%"></a></td>
  </tr>
</table>

## The flow

<img src="assets/flow.svg" alt="Stadium, Stand, Block, Seat and ticket, Your view" width="100%">

1. **Stadium.** An aerial orbit over the arena. Hover or tap a stand to see how many seats are left and the lowest price.
2. **Stand.** The camera flies in. Every block shows its tier, price and seats left.
3. **Block.** Zoom into a block. Free seats glow orange and taken seats are blue.
4. **Seat.** Your seat is highlighted and a ticket appears with a rendered picture of the view from that exact seat. Upgrade to a skybox, or keep your seat.
5. **Your view.** The camera drops to eye height in your seat. Look around, then confirm the ticket.

---

## Screenshots

### Laptop

| Aerial: hover a stand | Stand: hover a block for its price |
|---|---|
| ![Aerial view](screenshots/laptop/01-aerial.jpg) | ![Stand view](screenshots/laptop/02-stand.jpg) |

| Block: pick a seat | Seat: ticket with a preview of the view |
|---|---|
| ![Block view](screenshots/laptop/03-block.jpg) | ![Seat and ticket](screenshots/laptop/04-seat-ticket.jpg) |

| View from the seat | Skybox upgrade |
|---|---|
| ![View from the seat](screenshots/laptop/05-view-from-seat.jpg) | ![Skybox view](screenshots/laptop/06-skybox-view.jpg) |

| Ticket confirmed |
|---|
| ![Confirmed](screenshots/laptop/07-confirmed.jpg) |

### Phone

| Aerial | Stand | Block | Ticket | Your view |
|---|---|---|---|---|
| ![Aerial](screenshots/mobile/01-aerial.jpg) | ![Stand](screenshots/mobile/02-stand.jpg) | ![Block](screenshots/mobile/03-block.jpg) | ![Ticket](screenshots/mobile/04-seat-ticket.jpg) | ![Your view](screenshots/mobile/05-view-from-seat.jpg) |

---

## Highlights

| | |
|---|---|
| 🏟️ **43,924 seats** | Every seat has its own stand, tier, block, row, number, price and status, across 64 blocks |
| 🎥 **Eased camera flights** | Smooth moves link every step, with drag to orbit, scroll or pinch to zoom, and look-around from the seat |
| 🖼️ **Real seat preview** | The ticket shows a picture rendered from your seat's eye position |
| 📺 **14 live screens** | Animated football clips; only the screens nearest the camera play |
| 🔊 **Crowd sound** | Crowd noise generated in the browser, so there are no audio files |
| 📱 **Phone and laptop** | Separate layouts and quality presets; tap once to preview and again to go |
| ⚡ **Smooth on modest hardware** | Draws only when something changes, caches shadows and adapts sharpness |
| 📦 **No asset downloads** | The stadium, park, textures and screens are all generated in code at start-up |

## Read more

- **[How it was built](HOW-IT-WAS-BUILT.md):** the build process step by step, from the bowl geometry to deployment.
- **[How it works](HOW-IT-WORKS.md):** the start-up, the booking flow, camera flights, picking, the render loop and the live screens.

## This Project Is Still In progress.......

---

<div align="center">
<sub>Demo only: no payment is taken and no real tickets are sold. AMS United, Maas City FC and Matchday Arena are fictional.</sub>
</div>
