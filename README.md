# Victron Node-RED — Shelly Balcony Power Plant (BKW)

> Creates a virtual PV Inverter in Victron via Node-RED, fed by a Shelly power meter — with correct phase assignment for single-phase installations.

![Flow Overview](flow-overview-de.png)

---

## Background

Single-phase balcony power plants (BKW / Balkonkraftwerk) are typically fed into a single phase — yet most Victron integrations map them to L1 by default, regardless of the actual wiring. This leads to incorrect power flow visualisation in the Victron dashboard.

This flow solves that: the Shelly power meter can be assigned to **any phase (L1, L2 or L3)** to match the real installation. L2 is used in this example. The other two phases are initialised with neutral default values at startup so Victron sees a clean three-phase virtual device.

**Key advantages:**
- Flexible phase assignment — no hardcoded L1 assumption
- Fully visible and maintainable in Node-RED — no scripts, no black boxes
- Uses the Shelly local API (polling every 5 s) — no cloud dependency
- Deadband filter prevents unnecessary D-Bus writes on unchanged values

---

## How it works

1. **Shelly polling** — Node-RED polls the Shelly PM (e.g. 1PM Mini Gen3) every 5 seconds via its local HTTP API
2. **Deadband filter** — small fluctuations are suppressed to avoid flooding the D-Bus
3. **L1 & L3 defaults** — at startup, L1 and L3 are initialised with neutral values (0 W, valid voltage/frequency) so Victron accepts the virtual device
4. **Virtual D-Bus device** — the flow registers a `com.victronenergy.pvinverter` service on Venus OS, making the Shelly-measured power visible as a proper PV Inverter in the Victron dashboard

---

## Flow Structure

| Group | Purpose |
|-------|---------|
| **Live Data** | Shelly polling every 5 s, deadband filter, L2 D-Bus write |
| **Init** | L1 & L3 default values written once at startup (+3 s delay) |
| **Virtual D-Bus Device** | Registers the PV Inverter service on Venus OS |

---

## Configuration

| Setting | Location | Description |
|---------|----------|-------------|
| Shelly IP address | HTTP request node | Local IP of the Shelly device |
| Phase assignment | D-Bus path in output nodes | Change `/Ac/L2/...` to `/Ac/L1/...` or `/Ac/L3/...` |
| Poll interval | Inject node | Default 5 s — adjust as needed |
| D-Bus service instance | Virtual device node | Default 103 — change if multiple PV inverters are used |

---

## Requirements

- Victron system with Venus OS and **Node-RED** installed
- **Shelly PM** (e.g. 1PM Mini Gen3) connected to the same network
- `node-red-contrib-victron` package installed
- `node-red-contrib-shelly` package installed (for Shelly nodes)
- Shelly reachable via local HTTP API (no cloud account needed)

---

## Installation

1. Download the flow:
   - **[`BKW_Shelly_English.json`](flow/BKW_Shelly_English.json)** (English)
   - **[`BKW_Shelly_German.json`](flow/BKW_Shelly_German.json)** (Deutsch)
2. Open **Node-RED** in your browser
3. Hamburger menu → **Import** → select the downloaded `.json` file
4. Click **Deploy**
5. Set the correct Shelly IP address in the HTTP request node
6. Adjust the phase assignment if your inverter is not on L2

---

## License

MIT — free to use, modify and share.

---

---

## Hintergrund

![Flow Übersicht](flow-overview-de.png)

Einphasige Balkonkraftwerke werden typischerweise in eine bestimmte Phase eingespeist — im Victron-System aber standardmäßig immer auf L1 abgebildet, unabhängig von der tatsächlichen Verkabelung. Das führt zu einer falschen Darstellung im Victron-Dashboard.

Dieser Flow löst das: Der Shelly-Stromzähler kann **jeder Phase (L1, L2 oder L3)** zugewiesen werden, passend zur realen Installation. Im Beispiel wird L2 verwendet. Die anderen beiden Phasen werden beim Start mit neutralen Standardwerten initialisiert, damit Victron ein sauberes dreiphasiges virtuelles Gerät sieht.

**Wesentliche Vorteile:**
- Flexible Phasenzuweisung — keine starre L1-Annahme
- Vollständig sichtbar und wartbar in Node-RED — keine Skripte, keine Black Boxes
- Nutzt die lokale Shelly-API (Polling alle 5 s) — keine Cloud-Abhängigkeit
- Deadband-Filter verhindert unnötige D-Bus-Schreibvorgänge bei unveränderlichen Werten

## Funktionsweise

1. **Shelly-Polling** — Node-RED fragt den Shelly PM alle 5 Sekunden über die lokale HTTP-API ab
2. **Deadband-Filter** — kleine Schwankungen werden unterdrückt, um den D-Bus nicht zu überlasten
3. **L1 & L3 Defaults** — beim Start werden L1 und L3 mit neutralen Werten (0 W, gültige Spannung/Frequenz) initialisiert
4. **Virtuelles D-Bus-Gerät** — der Flow registriert einen `com.victronenergy.pvinverter`-Service auf Venus OS

## Voraussetzungen

- Victron-System mit Venus OS und **Node-RED**
- **Shelly PM** (z.B. 1PM Mini Gen3) im selben Netzwerk
- `node-red-contrib-victron` installiert
- `node-red-contrib-shelly` installiert (für die Shelly-Nodes)

## Installation

1. Flow herunterladen:
   - **[`BKW_Shelly_English.json`](flow/BKW_Shelly_English.json)** (English)
   - **[`BKW_Shelly_German.json`](flow/BKW_Shelly_German.json)** (Deutsch)
2. **Node-RED** im Browser öffnen
3. Hamburger-Menü → **Import** → Datei auswählen
4. **Deploy** klicken
5. IP-Adresse des Shelly im HTTP-Request-Node eintragen
6. Phasenzuweisung anpassen, falls das BKW nicht auf L2 liegt

## Lizenz

MIT
