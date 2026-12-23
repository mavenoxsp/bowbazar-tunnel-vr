# Bowbazar tunnels 3D / VR

An interactive 3D and WebXR experience of structural health monitoring in the eastbound and westbound Bowbazar tunnels: strain gauges, Geolook wireless nodes, gateways, cable tray and cable routes.

Open the GitHub Pages link in any browser. On a Meta Quest, open the same link in the headset browser and press **Enter VR**. You start in the lobby, where a guide speaks to you.

## Story

1. **Descend**: a Kolkata street with traffic and people, then a lift down to the tunnel
2. **The pass**: stop signs flash, the horn sounds and a metro train goes by while the live strain graph moves
3. **Ride a reading**: follow one reading from the gauge, along the tray, through the node, by radio to the gateway
4. **Live dashboard**: every node and gauge on one screen
5. **Earthquake**: feel the drill, see the alarm, go to the red node
6. **Slow squeeze**: 30 days of ring convergence in 30 seconds
7. **Fix a node**: pick up real tools, open the lid, work on the circuit
8. **Explore freely**: walk both tunnels, take the lift to the street and back, call the metro
9. **Drive or fly**: inspection trolley, inspection engine, metro cab, taxi, auto, bus or helicopter
10. **Gateway planner**: remove, add or move gateways and nodes, and see which nodes still reach a gateway

## Gateway planner

Open `Gateway planner` under the 3D view, in the menu or in the lobby. Green lines are routes in use, grey lines are other clear views, red shows where the curve ends a gateway's view, and orange marks where a repeater is needed. A view counts as clear when a straight ray stays at least 1 m from the lining. This is geometry, not a radio measurement: check signal strength on site before fixing the positions.

Day light or night can be changed in the lobby, in the menu, or with the button under the 3D view. The guide's voice can be turned off; subtitles stay on.

## Controls

See `controller-guide.png`.

- **Tools**: reach for a tool and press grip or trigger once. It stays in your hand. Press grip again to put it down. You can also point at a tool from further away.
- **Work**: touch the yellow marker with the right tool. The work starts by itself.
- **Cables**: hold grip on a cable to pull it, let go to release.
- **Bare hands**: pinch works like grip and trigger. Pinch the subtitle to continue. A left pinch in the air opens the menu.
- **Travel**: open the menu, choose Travel, and pick a vehicle. The left stick drives and steers, the right trigger goes, the left trigger brakes, B gets you out. In the helicopter the right stick climbs and sinks. **Auto** on the panel drives for you.
- Left stick walks, right stick forward teleports, right stick sideways turns. Eye height for seated use is under Options in the menu. X opens the menu, Y returns to the lobby, A continues, B toggles fly on foot.

## Picture quality

The headset version uses photographed light, sun shadows and scanned surfaces, set for a steady 72 pictures a second. On a computer with a graphics card, **Ultra graphics** under the 3D view adds moving shadows and sharper drawing.

All readings, alarms, day counts, depths and soil layers shown are illustrative.

## Credits

People and guide: [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) (MIT). Hands and controllers: [WebXR input profiles](https://github.com/immersive-web/webxr-input-profiles) (MIT). 3D library: [three.js](https://threejs.org) (MIT). Voice: Kokoro (Apache 2.0). Fonts: Barlow (OFL).

Vehicles, tools and props are from Sketchfab under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed in size, colour and detail: hatchback, SUV and sedan by Daniel Zhabotinsky; Hindustan Ambassador by rSquare; Autorickshaw by IanWhittaker; TATA 2515 by danieljorge435; Generic Town Bus by own.guest; Suzuki Carry Minivan by ProPolyModels; Old Scooter by Nadia Ribitis; drill by Artieee; screwdriver by kubassa; wrench by Oliver Triplett; hammer by re1monsen; welder by RAW; helicopter by surveytown; fire extinguisher by Loïc.

Sky, light and scanned surfaces: [Poly Haven](https://polyhaven.com) and [ambientCG](https://ambientcg.com) (CC0).

The train, trolley, engine, buildings, street and signs were made for this project.
