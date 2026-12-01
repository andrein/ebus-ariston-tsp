# Registering as the zone 1 room sensor on a Chaffoteaux Mira C Green

Observed on a Chaffoteaux Mira C Green (Ariston BridgeNet family) with ebusd
built from the `direct -s` telegram-stream fork, an eBUS Adapter Shield, and this
integration.

Everything below is from bus captures on one installation. Where it differs from
the Alteas One Net of [room-thermostat.md](room-thermostat.md), the difference is
called out — the two boilers do **not** behave the same.

Frames are `QQ ZZ PBSB NN data`: source master, destination (`fe` broadcast),
command, length, data. Serial numbers and local addresses are redacted.

## Devices

| Master | Slave | Device |
|--------|-------|--------|
| `37` | `3c` | Boiler (Mira C Green) |
| `70` | `75` | Room unit for zone 1 (wired, bus-powered) |
| `31` | `36` | ebusd |
| `00` | – | Appears only during bus enumeration |

No Ariston Net gateway on this installation. That matters: the Alteas One Net
write-up has a gateway at `7f`/`84` which participates in the handshake and
polices registration, and none of that enforcement exists here.

## What the real room unit does on connect

Times relative to its own bus-reset request.

```
+0.000  70fe203400                                   asks for a bus reset
+0.331  70fe2031 10 "<12-char serial>" 75 020101     its serial
+0.461  37fe2031 10 "<boiler serial>"  3cfe 0100     boiler answers with its own
+1.5-8  00fe203a01xx                                 enumeration, ~123 ms apart
+9.190  70fe2036 05 00b10001 75                      handshake step 1, unit leads
+9.273  37fe2036 05 00b10001 3c                      boiler repeats it, +83 ms
+16.692 70fe2036 05 01010001 75                      handshake step 2
+16.774 37fe2036 05 01010001 3c                      boiler repeats it
+17.4   70fe2001026271                               starts reading zone settings
+23.976 37fe2000 08 7118 7218 7318 7418              boiler queries room temps
+24.038 70fe200f 05 7118 <temp> 00                   unit answers, +62 ms
later   70fe2020 04 7118 <temp>                      casts its reading, ~1/min
```

Three differences from the Alteas One Net write-up:

* **Serial trailer is `020101`**, not the Cube's `020009`.
* **Two handshake steps, not three**, and step 2 is `01010001` rather than
  `00350102`/`01000002`.
* This unit casts its room temperature with `2020`; the Cube uses `2010`. The
  boiler accepts `2010` from a software sensor regardless.

## What a software sensor must do

### 1. The handshake must be REACTIVE, not scheduled

This is the thing that took longest to find. The real unit *leads* the `2036`
steps because nothing else has spoken, and the boiler echoes 83 ms later. But
when a software sensor registers, **the boiler leads** — about 2 s after the
serial — and wants a reply within ~100–200 ms.

Copying the unit's `+9.2 s` / `+16.7 s` timings therefore always fails: the reply
lands two resets late, and the boiler resets roughly every 3 s while it waits.
That produced a reset storm (21 resets in a minute; the component's
`STORM_RESETS` guard is what stopped it).

```
18:40:07.353  37fe20360500b100013c   boiler leads step 1
18:40:07.469  70fe20360500b1000175   reply, +116 ms      -> accepted
18:40:08.252  37fe203605010100013c   boiler leads step 2
18:40:08.372  70fe2036050101000175   reply, +120 ms
18:40:11.239  37fe2000087118721873187418   boiler queries
18:40:11.397  70fe200f057118<temp>00       answer, +158 ms -> registered
```

### 2. NEVER hardcode the handshake payload — it varies

Registering as slave `75`, the boiler led with `00b10001`.
Registering as slave `76`, it led with `00b2 0001`.

So the payload is not a constant. Reply by **echoing the payload the boiler sent,
with your own slave address substituted for its `3c`**:

```python
def handshake_reply(data: bytes, slave: int) -> str:
    """Boiler sends `<payload> <its slave>`; reply `<payload> <our slave>`."""
    return broadcast((0x20, 0x36), data[:-1] + bytes((slave,)))
```

This reproduces the real unit's frames byte for byte and survives payload
variation. A hardcoded list fails the moment the address changes.

Prior art: ysard's issue #3 already tabulates these payloads per device and
annotates the trailing byte as the slave address. What is added here is that the
varying part must be echoed rather than built, and that the boiler leads.

### 3. Gate the handshake on having a room temperature

The boiler's first query went unanswered when the integration had been running
4 s and its source sensor was still `unknown`. An unanswered query is a plausible
storm trigger. Don't engage the boiler before you can serve it.

### 4. Watch ebusd's send latency

`serial_latency_ms` (bus reset → serial on the bus) must land near the real
unit's ~331 ms. Measured on a modest ARM host:

| configuration | latency |
|---|---|
| `--pollinterval=10`, `SERIAL_DELAY=0.3` | 790 ms — far outside the window |
| `--pollinterval=60`, `SERIAL_DELAY=0.3` | 577 ms |
| `--pollinterval=60`, `SERIAL_DELAY=0.0` | **287 ms** |

ebusd sends only when it is done with the bus, so its own poll load competes.
With a slow host, the deliberate Cube-mimicking delay must be removed — the send
overhead replaces it.

## Negative findings

* **Broadcast replay cannot register.** Casting the room temperature, the `2031`
  serial, the `200f` register announcement, the `2036` pair and the `2070`/`2034`
  periodic broadcasts were each tried from the unit's own address and all failed.
  Only the reactive handshake above works.
* **The serial is not checked.** `000000000000` registers and controls, from a
  genuine cold start. (Agrees with the Alteas One Net finding.)
* **The zone comes from the register id, not the sender's address.** Registering
  as slave `76`/master `71` while naming `7118` still makes you zone 1's sensor.
  The per-zone address convention in the CSVs (z1 `70`, z2 `f0`, z3 `01`) is
  convention, not constraint.
* **The outdoor temperature cannot be injected.** `ext_temp` (`7647`) was written
  with both `fe,2020,7647` and `fe,2010,7647`; the register stayed at 3276.7
  (`0x7FFF`, "probe not fitted"). Thermoregulation modes 3 and 4 need a physical
  probe.
* **`registrations` / `queries_answered` are unreliable success indicators.** One
  cold start registered and controlled without the boiler ever sending a query.

## Timeout behaviour

With no room sensor casting, the boiler **resets `z1_room_temp` to 20.0 after
~26–30 minutes** and reverts to heating unconditionally from the `TA1` contact —
**with no fault raised**. Writes to the register still land but are ignored.

Consequences:

* A dead or unplugged room sensor degrades **silently**. Worth an alarm: the
  register not changing for 20 min means nothing is feeding it.
* Any software sensor must cast at least every ~60 s, as the real unit does.
* Enabling `sra_status` with no registered zone probe raises fault **410**
  (shown as 411 on the panel) within seconds. It clears when SRA goes off.

## Testing control, properly

A single `boiler_status` sample is not a control test. Checking it 55 s after
dropping the setpoint showed `heating` — a burst finishing, with pump overrun and
anti-cycling in play — and looked like a failure when control was in fact working.

Set `z1_day_temp` below the reported room temperature and read
`heat_request_status_1` over two or three samples ~45 s apart. `off;off;off;off`
with `standby` is the only reliable confirmation.

## Not specific to this integration

* **`boiler_status` value 6 is missing from the enum.** `_templates.csv` maps
  1,2,3,4,5,18,23,24,51,52,65. The boiler reports **6** during and after hot-water
  work, and Home Assistant then logs `Ignoring invalid option ... got '6'` and
  freezes the sensor at its previous value — 730 dropped updates in 24 h here,
  all inside the periods when the boiler was working hardest. Observed behaviour
  suggests **hot water post-circulation**: it follows `heating hot water`
  directly, with flow and return both at 58–59 °C and under 1 K between them, for
  periods from a few seconds to several minutes.
* `heating_flame` never reported `on` here across days of confirmed burner
  activity. Use the departure-minus-return delta instead: a cool return with a
  large delta is central heating; both sides hot with ~1 K between them is
  domestic hot water.
