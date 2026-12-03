# Muffin Time Timers

A shared turn clock for Muffin Time game nights. Everyone opens the site on their own phone, joins with a name, and the clock, turn order and sounds stay in sync across the table.

- **Clock** (`clock.html`): turn timer, direction and seating order, a siren for the last 5 seconds, an explosion at zero, turn start and end sounds, and a "Pulled a card" button.
- **Referee** (`referee.html`): everything in Clock, plus a Counter / Trap / Action reaction window, turn-order card effects, card and trap counts, a shared soundboard, undo and an event log.

## Playing

1. Everyone opens the site link on their own phone, picks the same version (Clock or Referee), and types their name.
2. The first person to join is the host. They set the direction and time, then tap **Start game**.

Everyone who opens the plain link sits at the same table, `MUFFIN`. Clock and Referee have separate tables. If two groups play at once, one of them types a different table code on the name screen and shares the invite link it gives.

Anyone can tap **Leave game** (tap twice to confirm) and they come off the turn order. If the host leaves, the next person to have joined takes over and the clock keeps running.

**Daddy:** tap the Daddy button and pick a player. You're merged into one seat ("Sam + Alex") that shares one turn, and either of you can end it. The host can split a merged seat, and every new game starts unmerged.

## How the sync works

There's no server of our own. Each phone posts its state to a free public MQTT relay (`broker.emqx.io`, falling back to `broker.hivemq.com`) under the version and table code, and the host's phone keeps the official clock. The table code keeps groups apart but isn't a password.

To test against your own relay, add `?relay=ws://localhost:8899` to the URL.

## Files

- `index.html`: start page
- `clock.html`, `referee.html`: the two versions
- `relay.js`: the small sync layer over MQTT
- `mqtt.min.js`: MQTT.js 5.10.1 (MIT), included in the repo so the site doesn't depend on a CDN
- `*.mp3`: sound effects
