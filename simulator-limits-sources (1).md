# Radar simulator: sources for target limits and the v3.4 and v3.5 corrections (summary note)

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

Team answers (Dec 2026): radar data sheet confirmed; the radar is a 3-D S-band radar on a naval ship in the Indian Ocean; the ICD's manoeuvre flag is 0/1 with no thresholds; seniors keep boat as a generic class defined by behaviours.

Simulator v3.5 (radar_sim_v3_5_all_in_one, 19 Dec 2026), 40 of 40 data checks pass on the full dataset (seed 7000, 833,688 packets, 5,492 tracks):
- Reported height: pos_z = height from a Kalman tracker fed with the data-sheet accuracies (0.5 deg elevation); true height in truth column true_z. Vessel height error median 13 m within 5 km, 70 m at 20-40 km.
- Vessel reflection height per class (skiff 1-3 m, boat 2-6 m, ship 5-20 m) around IMO MSC.192(79) target heights (2, 4, 5, 10 m). Farthest vessel ranges now skiff 22.1 km, boat 25.3 km, ship 33.7 km. Reported height gives the class 38.5% (chance 33%); true height would give 84.9%.
- Wind = random fraction of the ICAO standard wind (Doc 8168 PANS-OPS, 2h + 47 kt); caps 15/12/12 m/s for light aircraft, small fixed-wing and loitering drones (design choice). Sea current 0-0.6 m/s, 0.6-1.6 m/s for 15% of vessel tracks (Vitale et al. 2017; Wijesekera et al. 2015).
- Fighters capped at Mach 2 (USAF F-16 fact sheet). Civil airspeed changes at most 0.61 m/s^2 and airliner minimum speed 1.3 x stall speed (EUROCONTROL BADA 3.8; A300B4-600 example 151/109/97 kt CAS). v3.4 let airliners hold at 118 kt CAS (1st pct) and fly Mach 0.38 above 9 km.
- Still open: supersonic missile speed near the sea. Design choices: wind caps, 15% strong-current share, ship heights above 10 m, manoeuvre thresholds (1 m/s^2, 1 deg/s), skiff/boat speeds.
- New questions for the team: are ICD positions relative to the moving ship or earth-fixed; how does the real tracker report height for surface tracks.

The 17 documents the team collected were read and mapped to the values they back (table in the full document); all DOIs verified, none retracted.

Gap framing (under-explored, pending systematic search): no documented public radar-track benchmark; few mixed air+surface studies at 2.5 s scan rate; no per-packet deception labels in track-level radar work. Main risk: sim-to-real gap (no noise except in height, no clutter or birds yet).
