# How it works

This page explains what happens inside the site, from page load to a confirmed ticket, in plain language and short pseudocode. Try it live at **https://arena-match-booking.vercel.app**.

---

## The pieces

```
┌──────────────┐   numbers in, seats out   ┌──────────────┐
│   Layout     │ ────────────────────────▶ │    Seats     │  instanced, far + near detail
│ bowl, tiers, │                           └──────────────┘
│ blocks, seats│ ───────────────┐          ┌──────────────┐
└──────────────┘                └────────▶ │   Stadium    │  tiers, glass, roof, pitch, goals
┌──────────────┐                           └──────────────┘
│ Environment  │  sky light · sun · cached shadows · park · trees
└──────────────┘
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Camera rig   │  │ Live screens │  │ Crowd sound  │  │ App + UI     │
│ flights,     │  │ canvas clips │  │ Web Audio    │  │ flow, picking│
│ orbit, look  │  │              │  │              │  │ render loop  │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
```

| Part | Job |
|---|---|
| **Layout** | Pure maths: the bowl outline, the 2 tiers, 4 stands, 64 blocks and all 43,924 seats with row, number, price, gate and status |
| **Stadium** | Turns the layout into stepped concrete, the glass band, fascia, facade, roof frame, pitch, boards and goals |
| **Seats** | One instanced mesh per block; swaps in rounded high-detail seats for the block you're in |
| **Environment** | Sky, image-based lighting, the sun with cached shadows, the park ground and trees |
| **Camera rig** | Eased flights, orbit limits per step, and look-around from the seat |
| **Live screens** | 14 screens fed by three animated canvas channels |
| **Crowd sound** | Generated crowd ambience, switched by the Sound button |
| **App + UI** | Device presets, the booking flow, picking, cards, the ticket and the render loop |

## Start-up

```
on page load
    device  ← phone or laptop? touch or mouse? CPU cores? graphics chip?
    preset  ← sharpness, shadow size, tree count, live screens, seat material
    show the loading bar

    layout   ← generate bowl, tiers, stands, 64 blocks, 43,924 seats
    stadium  ← sweep tiers and walls around the bowl, add roof, pitch, goals
    world    ← sky lighting, sun, park ground (tree shadows painted in), trees
    seats    ← one instanced mesh per block, coloured red (free) / blue (taken)
    screens  ← 14 screens under the upper tier

    compile every shader now          // no stalls later
    fade out the loader
    fly from high above to the aerial view
```

## The booking flow

The app is always in exactly one mode:

```
AERIAL ──click stand──▶ STAND ──click block──▶ BLOCK ──click seat──▶ SEAT
                                                                     │
                                         ┌──── keep my seat ─────────┤
                                         ▼                           ▼
                                       VIEW                       SKYBOX (upgrade)
                                         └──────── confirm ticket ───┘
```

Every mode decides four things: the camera pose, what you can hover or tap, which seats are highlighted, and which panel is showing.

```
go to a mode(target)
    clear any hover card, hide ticket and view panels
    update breadcrumbs, back button and the hint line
    recolour only the blocks that need it
    fly the camera to the pose for this mode
    when it lands: set orbit limits for this mode, show this mode's panel
```

**Back** (the arrow button, the breadcrumbs or the Esc key) simply goes to the previous mode. If you start a new move mid-flight, the earlier flight is cancelled cleanly.

### Seat colours

| Mode | What changes |
|---|---|
| Aerial, hovering a stand | That stand's free seats turn orange |
| Stand, hovering a block | That block's free seats turn orange |
| Block | Your block: free seats orange, taken seats blue, hovered seat yellow |
| Seat | Your block: your seat orange, other free seats light grey, taken seats blue |

Only the blocks whose colours change are rewritten, so even a 1,000-seat block recolours instantly.

## Picking what's under the pointer

Testing a ray against 43,924 seats on every mouse move would be slow, so the site uses a shortcut:

```
for each block, build an invisible patch that follows the tops of its seats

on pointer move or tap
    ray ← from the camera through the pointer
    hit ← nearest block patch the ray crosses          // 64 tiny meshes, very fast
    aerial mode → hit.block.stand
    stand mode  → hit.block
    block mode  → nearest free seat to the hit point (within 80 cm)
```

**Laptop:** hovering previews and clicking goes. **Phone:** the first tap previews and a second tap on the same thing goes.

## Camera flights

```
fly to(pose = position, look-at point, field of view)
    from ← where the camera is now
    widen the shadow area to cover both ends of the route   // shadows drawn once
    every frame
        t ← ease-in-out(time / duration)                     // 1.1 – 2.6 s by distance
        position ← blend(from, pose, t) + a gentle lift in the middle
        look at  ← blend(from look-at, pose look-at, t)
        field of view ← blend(...)
    on landing
        fit the shadow area tightly around the new view
        enable the controls for the new mode
```

Poses are computed from the layout itself: a stand's pose comes from the stand's direction, a block's from its centre and the direction facing the pitch, and a seat's from the seat. On tall phone screens the poses are pulled back so the subject still fits.

## The "your view" picture on the ticket

```
on landing at a seat
    eye ← seat position + 1.2 m up, a step towards the pitch
    render the scene once from the eye into a small area of the canvas
    copy those pixels into an image and put it on the ticket
    redraw the normal view
```

The picture is cached, so coming back to the same seat is instant.

## Render loop: draw only when something changed

```
every animation frame
    changed ← camera flew or moved
           OR seats were recoloured
           OR a live screen drew a new frame
           OR the window was resized or the tab came back
           OR more than 1 s since the last draw            // safety net

    if not changed → skip (the GPU stays idle)
    if the shadow area moved → redraw the shadow map once
    draw the scene
    feed the frame time into adaptive quality
```

## Adaptive quality

```
measure the device's natural frame interval while idle   // ~16 ms, or ~33 ms on capped phones
budget ← max(21 ms, natural interval × 1.35)

every 45 drawn frames
    if the average is over budget twice in a row
        lower sharpness by 0.25 (never below the preset minimum)
        once at the minimum, halve the shadow map instead
```

## Live screens

```
three channels, each an animated canvas mini-match:
    players drift with the ball, the ball passes between players,
    a scoreboard ticks along, and now and then a GOAL! banner flashes

every 1.5 s, only while the camera is still
    rank screens by distance, keeping only those in view and within 260 m
    the nearest N play live (N = 6 on laptops, 3 on phones)
    the others show the branded placeholder

while any screen is live
    redraw the channels in use about 12 times a second
```

## Staying robust

| Event | Response |
|---|---|
| Tab shown again, page restored, window focused | Redraw now |
| Real size or pixel-ratio change | Resize and redraw |
| Graphics context lost | Wait quietly |
| Graphics context restored | Rebuild sky lighting, redraw shadows, redraw the frame |

---

Back to the [README](README.md) · See [how it was built](HOW-IT-WAS-BUILT.md)
