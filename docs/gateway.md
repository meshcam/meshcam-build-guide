# Gateway

The gateway is the one piece of MeshCam that lives in the house. It listens
for your nodes over the radio and sends their photos to the app over your
home internet. Set it up while the node's cell charges, so the node has
something to join on first boot.

The gateway arrives built, flashed and ready. Setup is an antenna, a cable,
power, and a ten-character setup code. It takes about ten minutes.

<!--
DRAFT, not published. Written 2026-12-16 for mc-kdnh against meshcam-firmware
origin/master 0fec103 (gateway firmware unchanged since e5badf1, version string
gateway-0.23.1, consumer build s3-gateway-ship). Every step below matches that
firmware. None of it has run end to end on a board yet.

Open items behind this page (bead ids stay out of the published text):
- Wired setup address meshcam-gw.local: firmware today sets the Ethernet
  hostname to trailcam-gw and announces no mDNS name. The "On Ethernet" step
  depends on mc-8dkm (in progress).
- Setup network on a real board and an iPhone: mc-2q7, mc-c07.
- Claim flow on hardware, and the real address of the account page where a
  buyer adds a gateway: mc-7iu, mc-kzq. The "keeps blinking fast" line below
  names no URL until that exists.
- Setup code label on every unit: mc-qjmi (factory tool never run on a board).
- Lights: patterns are in gw_lights.h, never seen on a board: mc-s8za.
- Factory reset: built, never run on a board, BOOT silkscreen label
  unconfirmed: mc-aok.
- Updates: the USB browser page does not exist. Option A in homelab
  docs/trailcam/gateway-update-path.md is the recommendation and waits for
  Steve's decision: mc-s8za.
- Power over Ethernet does not work yet: mc-cj5.4. Do not mention it here.
- Antenna in the bag never tried on a board: mc-25rr, mc-g2yz.
Source card: homelab docs/trailcam/gateway-quick-start.md.
-->

## What is in the bag

- The gateway board, with a microSD card already in its slot
- An antenna
- A USB-C power supply and cable
- An Ethernet cable
- A label with your setup code: ten letters and digits, like `K7T9M-4QXV3`

Keep the label. You need the code again after a factory reset.

!!! warning "Fit the antenna before you connect power"
    The gateway starts transmitting soon after power-up and repeats about
    every 30 seconds. Running it without an antenna can damage the radio. If
    you ever take the antenna off, unplug the power first.

## 1. Screw on the antenna

Screw the antenna onto the gold connector on the edge of the board. Turn the
nut, not the antenna. Finger tight is enough.

## 2. Pick a spot

Put the gateway where it will stay: indoors, near an outlet, as high as you
can manage. A shelf or a window facing the woods works best. Every wall and
floor between the gateway and your nodes costs range.

## 3. Ethernet or WiFi

The gateway works on either. Ethernet is the simpler of the two.

- **Ethernet:** plug the cable into the board and into your router. The
  gateway uses the cable whenever it finds one.
- **WiFi:** leave the cable out. You pick your network in step 5.

## 4. Plug in power

Check the antenna is on. Plug the USB-C cable into the board and the supply
into a wall outlet.

The red **PWR** light comes on and stays on. The **STATUS** light blinks
slowly: the gateway is running and waiting for its setup code.

## 5. Enter your setup code

How you reach the setup page depends on step 3.

### On WiFi

On a phone or laptop:

1. Open the WiFi list and join the network named **meshcam-gw-** followed by
   four characters. It has no password. Give it up to a minute after
   power-up to appear. The **LINK** light blinks slowly while it is open.
2. The setup page opens by itself. If it does not, open a browser and go to
   `http://192.168.4.1/`.
3. Pick your home network from the list and type its password. A hidden
   network can be typed by name.
4. Type the setup code from the label.
5. Press **Save and connect**.

The meshcam-gw network disappears a few seconds later. That is the gateway
joining your network. If the meshcam-gw network comes back, the password did
not work: join it again and retype the password.

### On Ethernet

A gateway with a cable plugged in does not open a setup network. Its setup
page is on your home network instead.

1. On a phone or laptop on the same home network, open a browser and go to
   `http://meshcam-gw.local/setup`.
2. Leave the WiFi part blank.
3. Type the setup code from the label.
4. Press **Save and connect**.

If that address does not open, your router's list of connected devices
shows the gateway as **meshcam-gw** with its address. Go to
`http://<that address>/setup` instead.

<!-- Depends on mc-8dkm: meshcam-gw.local and the meshcam-gw router name are
not in firmware e5badf1/0fec103 (it says trailcam-gw, no mDNS). Do not
publish this subsection until mc-8dkm lands on firmware master and the page
is re-checked against it. -->

### Typing the code

The code is not fussy. Capitals are not needed, the dash is optional, the
letter O counts as zero, and I and L count as one. If the page says the code
does not look right, nothing was saved. Compare it with the label and try
again.

The setup page only works while the gateway is not yet set up. Once it is,
the page answers "not found". That is deliberate: nobody else on your
network can change it.

## 6. Check it worked

Within a few minutes of **Save and connect**:

- **LINK** is on steady: the gateway is on your network.
- **STATUS** is on steady: the gateway is set up and linked to your account.

A fast-blinking **STATUS** light means the gateway is still checking the
code. If it keeps blinking fast, your MeshCam account does not have this
gateway yet. Sign in to your account and add the gateway there with the same
setup code. You do not need to touch the gateway again: it checks back every
few minutes and finishes on its own.

<!-- The account page address and the QR code on the label are mc-7iu /
mc-kzq. Name the real address here before publishing. -->

When a node is in range, the blue **MESH** light flashes each time the
gateway hears it. That is the light to watch during the node's
[First boot](first-boot.md).

## The lights

| Light | Pattern | Meaning |
| --- | --- | --- |
| PWR (red) | on | The board has power. |
| LINK (green) | on | Connected to your network. |
| | slow blink | The WiFi setup network is open. |
| | two flashes, pause | Your network is up, but the MeshCam service did not answer. |
| | off | No network. |
| MESH (blue) | short flash | Heard a node. |
| | off | Nothing heard just now. Normal. |
| | fast blink that never stops | The radio did not start. Unplug the power and plug it back in. |
| STATUS (blue) | on | Set up. |
| | slow blink | Not set up yet. |
| | fast blink | Checking your setup code. |
| | two flashes, pause | The microSD card cannot be read. |
| | six fast blinks | Factory reset done. The gateway restarts. |

## The microSD card

The card in the slot holds photos while your internet is down, and sends
them on when it comes back. Leave it in.

A replacement card has the same rule as the node's: it must be FAT32. Cards
over 32 GB ship exFAT and must be reformatted first. The
[microSD card](first-boot.md#the-microsd-card) section of First boot has the
steps for each computer. A card the gateway cannot read shows as two flashes
and a pause on **STATUS**. The gateway keeps working without a card, but it
can only hold one photo at a time during an outage.

## If it did not work

- **No LINK light on Ethernet.** Check both ends of the cable and try
  another router port.
- **LINK blinks slowly again after setup on WiFi.** The password did not
  work. Join the meshcam-gw network again and retype it.
- **LINK shows two flashes and a pause.** Your network is fine but the
  gateway cannot reach the MeshCam service. Check that your internet works.
- **No meshcam-gw network after a minute, on WiFi.** Unplug the power, wait
  ten seconds, and plug it back in.
- **Still stuck.** Do a factory reset and start again at step 5.

## Factory reset

1. With the gateway powered, press and hold the button marked **BOOT** for
   five seconds.
2. **STATUS** blinks six times fast and the gateway restarts.

A reset clears your WiFi network and the setup. It does not change the
gateway's identity, so the code on your label works again. Start again at
step 5.

## Updating

The gateway is updated over USB from a web page. You unplug it from the
wall, connect it to a computer with a USB-C data cable, open the update page
in Chrome or Edge, and press one button.

The update page is coming. When it is live, this section links to it with
the full steps. Until then your gateway runs the firmware it shipped with,
and there is nothing to do.

<!-- Not yet: the browser update page does not exist, and option A of homelab
docs/trailcam/gateway-update-path.md waits for Steve's decision (mc-s8za).
The consumer build has no other update path (GW_NO_OTA). Before publishing:
link the page, confirm on a v0.4 board whether BOOT/RESET must be held to
enter flashing mode, and confirm the bag cable is a data cable. If Steve
picks option B instead, rewrite this section. -->
