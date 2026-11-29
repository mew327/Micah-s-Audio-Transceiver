# Transmitter prototype preparation — 2026-11-28

CAD and manufacturing outputs are prepared for a prototype quote and DFM review. Final ordering remains conditional on actual battery polarity/fit and fabricator acceptance. The user confirmed that physical checks have not been done.

The installed circuit remains the same Draft A electrical design. This revision adds exact purchasing fields to both schematic sheets and PCB, sets J2 to Samtec's recommended 1.02 mm holes, and moves R12 to (175.6,118.6) with its local routes/ground via. This clears its courtyard from the nominal battery reservation. All other 74 placements, antenna geometry, profile and zone boundaries are retained. Five local track/via objects change and one short TIP segment is added; 631 existing track/via geometries are identical.

Validation: KiCad10.0.7 refilled native DRC has zero violations, zero unconnected items and zero parity issues; schematic ERC has zero errors/warnings. Checks retain existing project settings: the native reports list the ignored categories. Independent checks validate289 numbered pad nets, the77x66 mm profile, the full-width all-four-layer rectangle, special C25/Y2 bottom-ground returns, antenna attachment and25 exposed-pad filled/capped holes. BOM and CPL agree on72 fitted components /48 unique MPNs; C27/C28 are DNP and AE1 is printed copper. Eight generated copper/mask/paste/profile layers and input detail were rendered and visually inspected. This establishes CAD consistency, not RF/audio/charging performance.

## Parts and electrical review

U5 OPA320AIDBVR is the5-pin SOT23 buffer: OUT1/GND2/+IN3/-IN4/V+5. D3 BAV199,215 is the series dual diode with A1=1, K2=2 and common K1/A2=3, matching the ground/supply/input clamp wiring. D2 PESD5V0U1BA,115 is bidirectional. Primary TI and Nexperia documents support the mappings; BOM source links record exact specifications.

C32 WIMA MKS2C031001A00KSSD is100nF,63V,10%,PET film,5mm pitch,0.50mm leads,7.2x2.5x6.5mm nominal body. Its existing5mm footprint/0.80mm holes are retained. Samtec TSW-102-07-G-S uses0.64mm square posts and recommended1.02mm holes; its reviewed local library accompanies the source. Harwin M20-1060200 housing with two M20-1180046 contacts is specified separately. Switchcraft11 is the offboard mono panel jack. Enclosure height, contact crimping, cable length and final panel position require physical verification.

The nominal midband input is10M parallel with(1.1M+4.7k), approximately995k ohm.100nF input coupling gives approximately1.44Hz first-order corner;1uF into a configured40k codec input gives approximately3.98Hz. The47k/47k divider gives1.65V bias; its nominal22uF time constant is0.517s before ceramic DC-bias/tolerance effects. Firmware must wait for bias/codec settling, mute startup and explicitly configure ADC single-ended IN1P/40k operation. This is separate from the receiver DAC configuration.

The unity buffer and1Vrms ADC full scale require checking the largest actual guitar transient against available3V3 headroom and configured ADC gain. Clamp leakage/capacitance, noise, RF pickup, startup pops and powered-off input behavior need bench tests. Exact MPN selection does not establish those measurements. Runtime and3ms latency targets remain unverified; no new firmware or power measurements are claimed.

## Unresolved release gates

- Measure actual battery plug polarity against J3 nets before plugging in. Do not rely on wire colors alone.
- Check nominal62x34x5mm battery, leads, insulation/retention and enclosure clearances. The CAD reservation has no tolerance/cable allowance. Check USB/switch/debug/header,6.5mm film-capacitor height, mated guitar-cable header/wire bend and panel-jack/plug envelope.
- Obtain fabricator acceptance of the requested90um outer dielectric model,50ohm feed,25 resin-filled/copper-capped EP holes, finished-hole tolerances and custom USB/mask/stencil process. No automatic CAM alteration of RF copper is authorized.
- After assembly, verify power/charging and clocks, then controlled input/headroom/audio, RF matching/range, latency and runtime. No board has been built or bench-tested through this work.

No supplier inquiry, order, commit, push or flashing was performed. See PCBWay_Order_Specification.txt for the concrete unsent quote requirements; native reports and source/output hashes accompany the package.
