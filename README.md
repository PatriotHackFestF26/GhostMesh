# GhostMesh

**An off-grid, surveillance-resistant mesh network on ESP32-S3, defended by an AI intrusion prevention system.**

> Meshtastic leaks who's talking. We built a mesh protocol that doesn't, and an AI watchtower that catches and blocks attackers inside the network.

Built for **Patriot HackFest Fall 2026**, track **"Life underground"**, problem **#7**: *the Directorate controls the network and can shut it down whenever it wants. How would people organize, share information or call for help without it?*

> **Status:** Submitted. Demo video: [`docs/results/videos/final/GhostMesh_FULL.mp4`](docs/results/videos/final/GhostMesh_FULL.mp4).

---

## The problem

In 2087 the surface is unlivable, and two billion people live in the Hollow, cities carved into old mines and subway tunnels. The Directorate controls the air, movement between levels and the network, and it can cut the network off whenever it wants. Every tower and router it runs is a choke point: it can be switched off, and it logs who talks to whom.

Off-grid meshes like Meshtastic keep working without towers, but their cleartext routing headers still show who is talking to whom, which is exactly what a watching Directorate needs. GhostMesh is the resistance's answer to problem #7: a network the Directorate can't switch off, can't read, and can't map, that also notices and ejects intruders. Because it carries any short message, it also helps with blackout warnings (#1), finding family across levels (#8) and sharing outbreak data the official numbers hide (#9).

## What GhostMesh does

- **Multi-hop messaging with no infrastructure.** Cheap ESP32-S3 boards relay end-to-end encrypted text over ESP-NOW. If A can't reach C, B forwards it.
- **Self-healing by design.** Managed flooding sends every message over every path, so there are no routes to repair: unplug a relay and the next message goes around it (measured on hardware: median 0.97 s, 0 messages lost).
- **Metadata privacy.** The destination never appears in cleartext, sender pseudonyms and Wi-Fi MACs rotate every epoch, and every frame is a fixed 240 bytes.
- **Replay and outsider protection.** A network-key link tag drops outsider frames at the first hop; sequence numbers and timestamps inside the ciphertext stop replays.
- **AI intrusion prevention.** A watchtower node streams traffic metadata to an ML-based IPS that detects spoofing, flooding, replay, and routing abuse, then broadcasts a signed BLOCK so the mesh ejects the attacker.

## Architecture

```
 [Laptop chat]           [Laptop chat]
      │ serial                │ serial
   ┌──┴──┐    ┌─────┐     ┌───┴─┐
   │  A  │────│  B  │─────│  C  │       ← mesh nodes (ESP32-S3, ESP-NOW)
   └──┬──┘    └─────┘     └──┬──┘
      │       ┌─────┐        │
      └───────│  D  │────────┘           ← relay (B and D both relay every message)
              └─────┘
   ┌──────────────┐  serial   ┌─────────────────────────────┐
   │  Watchtower  │──────────▶│ Laptop: IPS (features → ML) │
   │ (listens all)│◀──────────│ → signed BLOCK broadcast    │
   └──────────────┘           └─────────────────────────────┘
   ┌──────────────┐
   │   Attacker   │  ← red-team board (X); attacks run from a laptop: flood / replay / spoof / routing abuse
   └──────────────┘
```

Nodes A–D share one codebase, built once per board because each board's keys are compiled in (`pio run -e A` … `-e D`). The watchtower (W) and the attacker (X) are separate builds (`[env:W]`, `[env:X]`) that leave the node code out. X holds no keys and never transmits on its own: it's a radio passthrough, and the attacks are laptop scripts in `security/attacks/` that craft every frame ([decision 18](docs/decisions.md)).

| Layer | Tech |
|---|---|
| Radio | ESP-NOW (connectionless Wi-Fi frames, 250-byte max payload) |
| Firmware | C/C++ on ESP32-S3, FreeRTOS tasks (Arduino-ESP32 via PlatformIO; W and X on ESP32-WROOM-32E) |
| Crypto | X25519 + XChaCha20-Poly1305, Ed25519-signed BLOCKs (Monocypher 4.0.2) |
| Routing | Managed flooding |
| Simulation | Python discrete-event sim running the real `routing.c` (via `ctypes`), 20–50 nodes |
| IPS | Python: Isolation Forest + Random Forest, rule-based baseline, Streamlit dashboard |
| Analysis | `.pcap` export + Wireshark Lua dissector |

Full protocol spec (frame format, forwarding rules, serial schema): **[PROTOCOL.md](PROTOCOL.md)**

## Repository layout

```
GhostMesh/
├── README.md
├── PROTOCOL.md            # Protocol spec: frame format, forwarding, reliability, security
├── LICENSE
├── firmware/              # Board firmware (PlatformIO, one build per board: A–D, W, X)
│   ├── src/               # Node, watchtower and attacker code: radio, routing, crypto
│   ├── lib/monocypher/    # Crypto library (unmodified upstream)
│   ├── test/              # Laptop tests: routing, crypto, ratchet, node
│   └── config/            # roster.json (public keys and IDs); per-board keys go in keys/ (gitignored)
├── sim/                   # Network simulator, experiments, plots, Manim video scripts
├── security/              # Keygen, pcap converter, Wireshark dissector, attacks, threat model
├── ips/                   # Ingest, features, models, dashboard, datasets
├── tools/                 # Chat client, hop viewer, recording and RSSI tools
├── recordings/            # IPS demo video and dashboard screenshots
├── docs/                  # Decision log, diagrams, filming notes, results, screenshots, videos
└── .claude/               # Claude Code settings and hook
```

## Getting started

> 4× ESP32-S3 Super Mini (A–D), 2× ESP32-WROOM-32E (W, X), USB-C data cables, PlatformIO. Details: [firmware/README.md](firmware/README.md).

### Hardware

| Item | Qty |
|---|---|
| ESP32-S3 Super Mini (nodes A–D, onboard RGB LED, optional SSD1306 OLED) | 4 |
| ESP32-WROOM-32E dev board (watchtower W, attacker X) | 2 |
| USB **data** cables (not charge-only) | One per board |
| Power banks | 2–3 (so relays can sit apart) |
| Laptops | 2+ (chat client, IPS) |

### Flash the firmware

```bash
python3 security/keygen.py                          # once: keys for A-D, X and watchtower W (gitignored)
cd firmware
pio run -e A -t upload --upload-port COM8          # same for B, C, D
pio run -e W -t upload --upload-port COM13         # watchtower (ESP32-WROOM-32E)
# details: firmware/README.md
```

### Run the chat client

```bash
pip install pyserial
python tools/chat_client.py --port COM8            # one per board you type on (A and C); /dev/ttyACM0 on Linux
```

### Run the IPS dashboard

```bash
cd ips && pip install -r requirements-lock.txt
streamlit run dashboard.py                         # http://localhost:8501
python3 live.py --port <watchtower serial port>     # feed it live from W
# details: ips/README.md
```

### Run the simulator

```bash
python3 sim/run.py scaling      # experiments: see python3 sim/config.py
python3 sim/analyze.py scaling  # table + plots in sim/out/figures/
```

## Results

| Metric | Target | Actual |
|---|---|---|
| Delivery rate, A → C via B (50 msgs) | ≥ 95% | **94%** (47/50), Nov 20, A → C relayed by B/D through a wall (RSSI gate −85 dBm on A and C). Counted from ACKs back at A, so a lower bound: just short of the target. [Details](docs/results/hardware-measurements-2026-11-20.md) |
| Reroute time after relay unplugged | ≤ 10 s | **Median 0.97 s, max 4.28 s**, 0 messages lost, 5 trials ([PROTOCOL.md §13](PROTOCOL.md#13-metric-definitions) asks for 10). Met. [Details](docs/results/hardware-measurements-2026-11-20.md) |
| Replay rejection | 100% | **Laptop tests: 100%** (duplicate, 10 s stale and 90 s replayed frames dropped and not relayed, `firmware/test/test_routing.c`). **Hardware, Nov 20** ([replay session](ips/datasets/2026-11-20_replay_01.jsonl)): no board relayed 240 s-old replays; boards that had missed the original relayed 6% of 30 s-old and 1% of 90 s-old replays once, and the recipient's 5 s freshness check still rejects those ([PROTOCOL.md §9.10](PROTOCOL.md#910-known-limitations)). Drops at the recipient aren't in W's log |
| Encrypt + decrypt time on ESP32-S3 | < 5 ms | **12.7 ms**: encrypt 3.2 ms + trial-decrypt 9.5 ms (1000 runs on A). Missed. Trial-decrypt is ~3× a frame's 3.2 ms airtime, so CPU limits a board before airtime does, at ~100 frames/s. [Details](docs/results/hardware-measurements-2026-11-20.md) |
| Detection time per attack (ML) | ≤ 5 s | **Met on hardware:** the IPS acts 1.2–2.0 s after X starts (14 attack runs on Nov 20), plus up to 3 s for W to send the BLOCK. Replay attack in the demo: blocked 4 s after it started. [IPS results](ips/README.md#results) |
| IPS recall / FPR (ML vs. rules) | ML ≥ rules | **Met on real attacks:** on the held-out Nov 20 session from X (spoof, routing, replay, slow flood), Random Forest 100% recall / 0.0% FPR vs. rules 0% / 6.8% (Isolation Forest 46% / 0.5%). Synthetic test: 99% / 0.0% vs. rules 37% / 8.9%. Real hardware, no attacks: 0 false alarms in 654 windows (Nov 18) and 1,231 (Nov 17). [IPS results](ips/README.md#results) |
| Sim: transmissions per delivered msg, flooding vs. route learning (50 nodes) | Route learning lower | Lower, but not deployed: 88.9 → 79.1 with random pairs (−11%), 90.7 → 64.9 with 5 conversations (−28%). See [sim results §7](docs/results/sim-results.md) |

## Screenshots

**Simulation: one message crossing a 50-node mesh.** A replay of a real `scaling` run through the actual `routing.c`, 310 ms in, as C receives the message. Blue nodes relayed it, grey nodes stayed quiet after hearing k = 2 copies, orange nodes are still waiting out their jitter.

![50-node simulation: one message crossing the mesh](docs/results/screenshots/sim_50node_flood.png)

**IPS: a replay attack caught live.** The watchtower dashboard on Nov 20 with the real boards: X replays captured frames (green bars), and the IPS blocks it 4 s later.

![IPS dashboard: replay attack detected and blocked in 4 s](recordings/ips_recording/screenshots/05_ask_the_watchtower_chatbot.png)

**IPS: rule vs. AI on real attacks.** The mesh map with the blocked attacker, and how each detector scored on the Nov 20 attacks from X: the simple rule caught 0%, the Isolation Forest 46%, the Random Forest 100%. The activity feed explains the block in plain English.

![IPS dashboard: mesh map, rule vs. AI scores, and an explained block](recordings/ips_recording/screenshots/03_mesh_map_and_rule_vs_ai.png)

**Hardware: relay node D, untethered.** An ESP32-S3 Super Mini with its SSD1306 OLED, running on a power bank. The OLED shows its live state: `D node SYNC` (clock synced from W, epoch 36186), its current pseudonym, how many boards it hears and their signal strength, rx/tx/KEYS counters, duplicates dropped, RSSI-gate and allowlist drops, the last message in and out, and the send queue (`q0 ok0 x0`).

![Node D on a breadboard: ESP32-S3 Super Mini with its SSD1306 OLED, on a power bank](docs/images/oled-node-d.jpg)

**Security map: keys, flows and protections.** Which keys each testbed board holds, what crosses each link, and how confidentiality, integrity and availability are kept. The interactive version, with a second view that marks the weak points, is [docs/diagrams/security-map.html](docs/diagrams/security-map.html).

![Security map: keys, flows and protections on the testbed](docs/results/screenshots/security_map_keys_and_protections.png)

**Anatomy of a 240-byte frame.** What every byte does, which part a sniffer can read, and what Meshtastic's 16-byte cleartext header leaks by comparison. Source: [docs/diagrams/packet-anatomy.svg](docs/diagrams/packet-anatomy.svg).

![Anatomy of a GhostMesh frame, compared with Meshtastic's header](docs/results/screenshots/packet_anatomy.png)

**Replay attack, dropped at the first hop.** A frame from the replay clip: X re-sends a real frame from A, and B drops it because its epoch is 4 minutes old, even though the link tag is valid.

![Replay clip: B drops a 4-minute-old replayed frame](docs/results/screenshots/replay_dropped_at_first_hop.png)

More dashboard screenshots (normal traffic, RSSI per radio, a second attacker blocked, the "About this IPS" panel) are in [recordings/ips_recording/](recordings/ips_recording/README.md).

## Known limitations

- **Range is tabletop-scale.** ESP-NOW reaches many meters, so on one table every board hears every other one, even at minimum TX power. For the demo, multi-hop is forced with three rooms (A, then relays B and D, then C) plus an RSSI gate at −85 dBm on A and C, so A and C really can't hear each other; MAC rotation stays on the whole time. We decided against a MAC allowlist since it would be a security risk.
- **Route learning isn't deployed.** The mesh uses managed flooding. We built a route-learning mode that limits each flood to how far away the recipient is, but any scoped TTL tells a sniffer roughly how far the recipient is, so we kept it off and only use it in the sim to measure what it would save (see [PROTOCOL.md §6](PROTOCOL.md)).
- **MAC-rotating attackers** can try to dodge a block. A per-transmitter cache-insertion limit and the link-tag requirement limit this to insiders.
- **Crypto is the bottleneck, not airtime.** Encrypt + trial-decrypt takes 12.7 ms per message on the S3 (target was < 5 ms), so a board runs out of CPU at roughly 100 frames/s. Fine at demo traffic.
- **Delivery was 94%, just under the 95% target**, counted from ACKs (a lower bound).
- Keys are pre-provisioned for the demo; there's no in-field key exchange yet.
- Text only, no formal security proofs.

## Future work

- LoRa radios for kilometer-scale range (same protocol, different radio layer)
- Clustered routing with gateway election on hardware
- Store-and-forward to the internet when a node regains connectivity
- Phone app over BLE
- Federated IPS where multiple watchtowers vote before blocking
- Cover traffic to resist timing analysis


## Team

| Role | Focus | Member |
|---|---|---|
| Comp E | Node firmware & hardware | Yunus Hassen |
| Network #1 | Routing & reliability, simulator | Rashad Safir |
| Network #2 | Secure transport, traffic analysis, red team | Jose Perez |
| AI/ML | Intrusion prevention system | Hannan Ahmed |

## License

MIT. See [LICENSE](LICENSE). Bundled Monocypher keeps its own license ([firmware/lib/monocypher](firmware/lib/monocypher)).
