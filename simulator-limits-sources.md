# Radar simulator: sources for target limits and the v3.4 corrections (summary note)

Full document: https://claude.ai/artifact/W1y6AihZWJdBuGZZPACTXi (Dec 2026)

Every kinematic limit in radar_sim_v3_3_all_in_one was mapped to a source (regulation/standard, paper, official manufacturer or USAF/US Navy data) or marked as a design choice. Measured on a regenerated sample (seed 7000, 815,428 packets, 4,722 tracks).

Six settings in v3.3 exceeded what sources support:
1. Airliner final approach 152-234 kt EAS (median 173) vs ICAO Cat C 115-160 kt.
2. Airliner holding below 14,000 ft above ICAO 230 kt.
3. Fighters at 3-6 km reach Mach 2.34; 14.6% of packets above 800 kt EAS.
4. Subsonic surface missiles reach Mach 1.10 at 3-9 km (fixed 340 m/s).
5. Supersonic surface missile Mach 2.85 at 10-120 m vs CSIS Mach 2.0-2.8 by altitude.
6. Skiff dashes to 62 kt, boat to 71 kt; skiff turns up to 1.2 g.

Motion-model review (Dec 2026): fw = 3-D point-mass coordinated-turn model, vec = tilt-limited velocity model; both standard. Found a climb bug (speed control ignored gravity, so 28% of airliner / 66% turboprop / 47% light-aircraft climb packets sat at minimum speed) and that civil speeds were set in true airspeed (85% of airliner packets below 10,000 ft above 250 kt).

Simulator v3.4 (radar_sim_v3_4_all_in_one, Dec 2026) fixes: climb bug (autothrottle), civil limits in indicated airspeed (250 kt below 10,000 ft, ICAO holding speeds, VMO 350 kt, final approach in ICAO categories), vessel turning by minimum radius + lateral-g limit (Nomoto-style), fighter EAS cap 800 kt (working value), subsonic missile Mach 0.9, wind-gradient term in accelerations. 35 of 35 data checks pass. Still open pending the radar team: supersonic missile low-level speed (SUPERSONIC_CRUISE_MACH_CAP = None), skiff/boat speeds (v3.3 values), fighter EAS cap value, vessel lateral-g values.

Gap framing (under-explored, pending systematic search): no documented public radar-track benchmark; few mixed air+surface studies at 2.5 s scan rate; no per-packet deception labels in track-level radar work. Main risk: sim-to-real gap (no noise, clutter, birds yet).
