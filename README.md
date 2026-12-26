# Bowbazar tunnels 3D / VR

An interactive 3D and WebXR experience of structural health monitoring in the eastbound and westbound Bowbazar tunnels: strain gauges, Geolook wireless nodes, gateways, cable tray and cable routes.

Open the GitHub Pages link in any browser. On a Meta Quest, open the same link in the headset browser and press **Enter VR**. You start in the lobby, where a guide speaks to you.

## Story

1. **Descend**: a Kolkata street with traffic and people, then a lift down to the tunnel
2. **The pass**: stop signs flash, the horn sounds and a metro train goes by while the live strain graph moves
3. **Ride a reading**: follow one reading from the gauge, along the tray, through the node, by radio to the gateway
4. **Live dashboard**: network view, all 39 sections, one section in cross section, and a graph for each of the 144 gauges (live, 24 hours, 7 days, 30 days)
5. **Earthquake**: feel the drill, see the alarm, go to the red node
6. **Slow squeeze**: 30 days of ring convergence in 30 seconds
7. **Fix a node**: pick up real tools, open the lid, work on the circuit
8. **Explore freely**: walk both tunnels, take the lift to the street and walk there, call the metro, get into any stopped vehicle
9. **Drive or fly**: inspection trolley, electric locomotive, metro cab, taxi, auto, bus or helicopter
10. **Gateway planner**: a live 3D model where gateways and nodes slide along both tunnels, with plan, L-section and full size views, radio links, cable length and advice

## Gateway planner

Open `Gateway planner` under the 3D view, in the menu or in the lobby. It is a live 3D model of both tunnels, with the nodes, gateways, gauge cables, radio links and passing metros.

- **Views**: 3D model, plan, L-section (the tunnels unroll into a straight long section with ring numbers) and Stand inside, which puts you in the full size tunnel next to the chosen box.
- **Move**: drag any gateway or node along the tunnel, in the 3D model, the plan or the L-section. In the headset, point at it and hold the trigger. The arrow buttons and the arrow keys move it ring by ring. Boxes settle on ring positions.
- **Turn the model** on a screen: drag empty space, scroll or pinch to zoom.
- **Colours**: green is a link in use, red is a cut link, blue is the stretch the chosen box can see, and the orange ring marks a better place. A passing metro cuts the links it covers.
- **Live results**: radio routes, hops, the stretch the chosen box can see, and the cable to cut change as it moves. Cable is worked out for each gauge: distance to the node, plus 10%, plus 3 m, rounded up.
- **Advice**: every second ring in the tunnel is checked for the chosen box, then the rings beside the best ones. For a gateway it gives the best ring. For a node it gives the least cable ring, the nearest ring with a direct view of a gateway, and the extra cable that needs.
- **Layouts**: 2, 3 and 4 gateways and the first drawing are compared with yours for cable, connection, a standing train and the loss of one gateway.
- **Cross section**: drag the chosen box round the ring.

A view counts as clear when a straight ray stays at least 1 m from the lining, and clears a parked train when that option is on. This is geometry, not a radio measurement: check signal strength on site before fixing the positions. Each gauge stays on its own node when a node moves.

Day light or night can be changed in the lobby, in the menu, or with the button under the 3D view. The guide's voice can be turned off; subtitles stay on.

## Controls

See `controller-guide.png`.

- **Tools**: reach for a tool and press grip or trigger once. It stays in your hand. Press grip again to put it down. You can also point at a tool from further away.
- **Work**: touch the yellow marker with the right tool. The work starts by itself.
- **Cables**: hold grip on a cable to pull it, let go to release.
- **Bare hands**: pinch works like grip and trigger. Pinch the subtitle to continue. A left pinch in the air opens the menu.
- **Travel**: open the menu, choose Travel, and pick a vehicle. The left stick drives and steers, the right trigger goes, the left trigger brakes, B gets you out. In the helicopter the right stick climbs and sinks. Every key and message is on the dashboard of the vehicle: point and press, or touch it.
- **Handles**: in the locomotive, the metro and the trolley, hold the green handle and push it to go, hold the red handle and pull it to brake. A handle stays where you leave it. Use grip or trigger, a pinch with bare hands, or drag it with a mouse or finger. Steering wheels and handlebars can be held in the same way.
- **Get in**: stand near a stopped vehicle, a lift or a parked train. A small icon appears; point and click it, or press A in the headset, F or Enter on a computer.
- Left stick walks, right stick forward teleports, right stick sideways turns. Eye height for seated use is under Options in the menu. X opens the menu, Y returns to the lobby, A continues, B toggles fly on foot.

## Vehicles

| Vehicle | Top speed |
|---|---|
| Metro, locomotive | 150 km/h |
| Trolley | 38 km/h |
| Helicopter | 200 mph (322 km/h) |
| Car, taxi | 100 km/h |
| Bus, auto, scooter, truck, van | 60 to 90 km/h |

### The city

The street over the tunnels is now part of a city of 8.2 km of connected roads with 28 junctions. All of it can be driven, walked and flown over. Only the street above the eastbound tunnel follows the real alignment. The other roads, the park and the buildings are invented and are not a map of Bowbazar.

- **Signals**: junctions with three or four roads have traffic lights. Traffic stops at red. **Auto** also stops at red and picks its own way.
- **To site**: this key on the dashboard drives back to the metro site by the shortest road.
- **City map**: on the dashboard of every road vehicle, on the helicopter panel, and in the menu while above ground. The yellow dot is the metro site.
- **City park**: under Go to in the menu. It has a pond, a clock tower that shows the time, and four gates. People can walk in; cars stay out. The helicopter can land on the grass and on any road.
- Houses near the visitor are drawn in full. Further away the same houses are drawn as light copies, to keep the drawing load down.

Vehicles can collide. The body is dented where it was hit, glass cracks, and the controllers shake. People who are hit fall, get up hurt and limp away. Getting into a car that has a driver pulls the driver out. **Street action** under Options in the menu turns all of this off, and vehicles then stop before they touch anything: use that for client and safety training sessions.

The locomotive body follows photographs of a WAG-7 class engine. Number, name plate and roundel are Geolook's own.

## Picture quality

The headset version uses photographed light, sun shadows and scanned surfaces, set for a steady 72 pictures a second. On a computer with a graphics card, **Ultra graphics** under the 3D view adds moving shadows and sharper drawing.

## Tunnel finish

The lining, the walkway plates, the plinths and rail seats, the cable brackets, the fire main, the handrail, the lamps, the red ring numbers and the escape signs follow photographs and videos taken in the running tunnel. The lining and plate surfaces were made from those photographs. The photographs themselves are not in this repository.

- Services on the walls are placed as seen near rings 1101 to 1111. Their exact heights and the side of the third rail at rings 1189 to 1356 need checking on site.
- Panel layout, cast marks and stains are typical, not a record of each ring. Leaks seen on site are not shown.
- In the eastbound tunnel the cable runs are moved a little to leave room for the nodes and the new cable tray.

## Loop track

The two curved tubes that join the eastbound and westbound tunnels were added so that a ride can go round without stopping. They are wide enough for 150 km/h. They are not part of the real alignment and carry no gauges.

All readings, alarms, day counts, depths and soil layers shown are illustrative.

## Credits

People and guide: [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) (MIT). Hands and controllers: [WebXR input profiles](https://github.com/immersive-web/webxr-input-profiles) (MIT). 3D library: [three.js](https://threejs.org) (MIT). Voice: Kokoro (Apache 2.0). Fonts: Barlow (OFL).

Vehicles, tools and props are from Sketchfab under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed in size, colour and detail: hatchback, SUV and sedan by Daniel Zhabotinsky; Hindustan Ambassador by rSquare; Autorickshaw by IanWhittaker; TATA 2515 by danieljorge435; Generic Town Bus by own.guest; Suzuki Carry Minivan by ProPolyModels; Old Scooter by Nadia Ribitis; drill by Artieee; screwdriver by kubassa; wrench by Oliver Triplett; hammer by re1monsen; welder by RAW; helicopter by surveytown; fire extinguisher by Loïc.

Sky, light and scanned surfaces: [Poly Haven](https://polyhaven.com) and [ambientCG](https://ambientcg.com) (CC0).

The train, trolley, engine, buildings, street and signs were made for this project.
