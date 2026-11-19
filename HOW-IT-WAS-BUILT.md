# How it was built

Matchday Arena is a static website. A single page loads one JavaScript bundle, and that bundle builds the whole stadium in the browser with WebGL. No game engine, plugin or app is involved, and no 3D model, image or audio files are downloaded.

**Live site:** https://arena-match-booking.vercel.app

---

## 1. Mapping out the experience

The site had to turn ticket buying into a short journey, with the view shown before the purchase:

| Step | Camera | What you can hover or tap | Panel |
|---|---|---|---|
| Stadium | High aerial orbit | A stand | Seats left and the lowest price |
| Stand | Above the pitch, facing the stand | A block | Tier, block number, price and seats left |
| Block | Looking down over the rows | A seat or another block | Row, seat and availability |
| Seat | Close-up of the chosen seat | Another seat | Ticket with a picture of the view |
| Your view | Eye height in the seat | Drag to look around | Confirm, or choose another seat |

Each step got a camera pose, a hint line, breadcrumbs and a back action. That list became the build checklist.

## 2. Choosing the tools

- **Three.js** for WebGL rendering, with its built-in sky, orbit controls and geometry helpers.
- **Vite** to bundle everything into a small static site.
- **Plain JavaScript and CSS** for the interface, with no UI framework, so start-up stays fast.
- **Vercel** for hosting the static build on a global CDN.

## 3. Generating the stadium

The stadium is built in code from a few numbers instead of being loaded as a model.

- **Bowl shape.** The edge of the stands follows a *superellipse*, a rounded rectangle that hugs a 105 × 68 m pitch with about ten metres of run-off. Every row is the same shape offset further out.
- **Two tiers.** The lower tier has 22 rows and the steeper upper tier has 26. Each row is a stepped tread and riser swept around the bowl, with lighter concrete on the aisles.
- **Stands and blocks.** The bowl is split into four stands (north, east, south, west). Each stand has 8 blocks per tier, 64 blocks in total, with equal-length blocks so the aisles line up.
- **Seats.** Seats are placed every 52 cm along each row and turned to face the pitch, for **43,924 seats** in total. Each one stores its stand, tier, block, row, number, price and whether it is taken. Occupancy is generated in realistic clusters of 2–5 seats.
- **Details.** The build adds a glass hospitality band between the tiers, a white upper fascia, red padded walls and LED advertising boards, a steel roof frame with two long trusses, floodlights, goals with nets, corner light masts, and an outer facade.
- **Lettering.** The words *MATCHDAY* and *ARENA* are spelled out in white seats on the side stands, sampled from text drawn on a hidden canvas.

## 4. Drawing 43,924 seats quickly

- **Instancing.** Each block is one instanced mesh, so the whole crowd of seats costs 64 draw calls. Blocks off screen are skipped automatically.
- **Far and near detail.** Distant seats use a 10-triangle shape that keeps only the faces you can actually see. The block you zoom into switches to rounded seats with legs, which look identical from far away and much better up close.
- **Colour per seat.** Seat colours are per-instance, so highlighting a stand, a block or a single seat only rewrites a small colour buffer.

## 5. Making it look real

- **Sky lighting.** A physical sky model gives both the background and image-based lighting, so the plastic seats, glass and steel pick up the sky colour.
- **Sun and shadows.** A low afternoon sun casts soft real-time shadows from the roof trusses across the pitch and over the seats.
- **Tone mapping.** A filmic tone curve gives a broadcast-style colour grade.
- **Procedural textures.** The striped pitch with full markings, the park ground with paths and plaza rings, the glass, the facade, the ad boards and the goal nets are all painted on canvases at start-up.
- **The park.** Thousands of instanced low-poly trees are planted in natural clusters around the stadium. Their soft shadows are painted straight into the ground texture, so they cost nothing at run time.

## 6. Interaction and the booking flow

- Eased camera flights connect every step. Each step has its own orbit limits, so you can look around without getting lost.
- Hovering on a laptop, or tapping on a phone, highlights a stand, block or seat and shows a price card pinned to it in 3D.
- When you pick a seat, the page renders a small picture from that seat's eye position and puts it on the ticket.
- The skybox upgrade flies you to the hospitality level of the same stand.
- A confirmation screen closes the flow, and that seat then shows as taken.

## 7. Live screens and sound

- 14 screens hang under the upper tier. Each plays one of three live channels: an animated mini-match with players, a ball, a scoreboard and the occasional *GOAL!* banner, drawn on a canvas.
- Only the screens nearest the camera play live (up to 6 on laptops, 3 on phones). The rest show a branded placeholder. Which screens play is re-checked only when the camera is still.
- The **Sound** button turns on crowd ambience generated in the browser: a murmur bed plus random swells, with no audio files.

## 8. Phones and laptops, handled separately

At start-up the page checks the device type, touch input, CPU cores and graphics chip, then picks a preset:

| | Laptop (high quality) | Laptop (integrated GPU) | Phone |
|---|---|---|---|
| Sharpness | up to 2× | up to 1.25× | up to 2× |
| Shadow map | 4096 | 2048 | 2048 |
| Trees | 3,600 | 2,600 | 1,800 |
| Live screens | 6 | 6 | 3 |
| Seat material | Clear-coated plastic | Standard | Standard |
| Controls | Hover, click, drag, scroll | Hover, click, drag, scroll | Tap to preview, tap again, pinch |

The phone layout respects notches and home bars, stacks the ticket as a full-width card, scrolls the breadcrumbs to the current step, and avoids heavy blur effects. The phone camera poses are pulled back so a whole stand fits on a tall screen.

## 9. Making it smooth

- **Draw only when needed.** If nothing moved or changed, the GPU does no work for that frame.
- **Cached shadows.** The sun is fixed, so shadows are drawn once and redrawn only when the shadow area moves. During a flight, one shadow area covers both ends of the route.
- **Shader warm-up.** Every shader is compiled during loading, so nothing stalls mid-flight.
- **Adaptive sharpness.** If a device can't keep up, sharpness drops gently, then the shadow map shrinks. The check measures the device's natural frame rate first, so phones capped at 30 fps aren't mistaken for slow ones.
- **Triangle budget.** Profiling on an integrated laptop GPU cut the scene from 2.5 million to 0.9 million triangles. Lower-poly trees and seats with only their visible faces took flights from about 30 fps to a steady 60 fps.
- **No black screens.** The page redraws after resizes, tab switches and focus changes, and rebuilds its lighting if the graphics context is lost.

## 10. Testing

- Every step of the flow was driven in a real browser, at laptop size (1440 × 900) and phone size (390 × 844 with touch), by clicking and tapping the 3D scene the way a person would.
- Frame times were recorded during flights, and the console was checked for errors after each change.
- The screenshots and demo GIFs in this repository were captured automatically from the live site.

## 11. Shipping

- The site is built with Vite into one HTML file, one CSS file and one JavaScript bundle (about 150 KB gzipped).
- It is deployed to **Vercel** as static files on the global edge network: https://arena-match-booking.vercel.app
