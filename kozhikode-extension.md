# Extending the Kerala Coast map: Kozhikode, Palakkad–Coimbatore and the Kottayam line

Research only, 29 November 2026. Nothing in the repository was changed.

Parts 1–2 cover the extension north to Kozhikode. Part 3 adds the line from Shoranur through the Palakkad Gap to Coimbatore, Part 4 the inland Ernakulam–Kottayam–Kayamkulam line, and Part 5 the combined decisions and order of work. Station layouts (platforms, tracks, loops, sidings, sheds) and the exact km of every junction and divergence are in the companion file `station-layouts.md` in this folder.

## Summary

- **Station layouts and junction km** are in `station-layouts.md`, next to this file.
- **The real line.** Ernakulam Junction (ERS) to Kozhikode Main (CLT) is **193.3 km** by India Rail Info's timetables: ERS to Shoranur Junction (SRR) is 107.1 km and SRR to CLT is 86.2 km. The official 2024 Thiruvananthapuram division map puts ERS at **106.85 km** from Shoranur. Ernakulam to Shoranur has been double line since 1986 and electrified since 1996. Shoranur to Kozhikode is double and electrified. India Rail Info lists every station on the stretch as "Double Electric-Line". No source mentions a tunnel.
- **Stations.** There are **34 new passenger stations** from Ernakulam Town to Kozhikode Main: 20 between ERS and SRR, then SRR, then 12 between SRR and CLT, then CLT. That would take the game from 56 mapped stations to about 90. Two halts on the Shoranur side, **Kodumunda** and **Perassannur**, have closed: they show 0 halting trains on India Rail Info, and a May 2025 report lists them as closed. "Cochin Airport" (CIAT) is listed between Chovvara and Angamali, but it has no platforms and no trains. There are also two cabins with codes: Ernakulam C Cabin (ERSC) and Shoranur B Cabin (SRRB).
- **Shoranur is the hard part.** Four lines meet there: Thrissur from the south, Palakkad from the east, Mangaluru from the north-west and Nilambur from the north. The evidence says a train from Thrissur to Kozhikode runs straight through the station and does not reverse (see the Shoranur section below). Thrissur–Palakkad trains bypass the station on a chord at **Shoranur 'B' Cabin**, 1.23 km before SRR on the Thrissur line. Punkunnam (PNQ), just north of Thrissur, is listed as the junction for the Guruvayur branch. Edappally is where the Vallarpadam container line leaves.
- **Speeds are lower than the game's.** In December 2022 Southern Railway's plan put Ernakulam–Shoranur at **80 km/h**, rising to 90 km/h in a first phase. Shoranur–Mangaluru was at **110 km/h**, with 130 km/h targeted by March 2025. I found nothing confirming either upgrade was done. The game runs double line at 130 km/h.
- **Signalling.** In September 2024, automatic block signalling was "progressing" on Ernakulam–Shoranur, a Kavach tender had been floated, and the third-line plans had been finalised. A new 700 m bridge over the Bharathapuzha for that third line had its foundation stone laid. I found no report that ABS has been commissioned.
- **The game.** The route is built from a Geofabrik OSM extract plus SRTM terrain by `tools/maps/kerala_route.py` and some post-processors. That extract already covers all of Kerala. The railway is modelled as **one linear main line** with stations along a chainage. Its only branches are depot leads and the two "portals" at the map ends. The pipeline can mostly be reused once the bounding box, anchor list and terminal codes are widened. What is genuinely new is junctions in the middle of the route (Shoranur above all), an origin and chainage that change, and a timetable that has to be re-authored. About 3.3 GB of prepared timetable data would also need regenerating, because it is tied to the current track graph.
- **Loose ends past Ernakulam.** Both sit on the invented 2 km approach north of ERS, which the extension would replace with real track. The deck beside the down line is recorded in the 29 November progress notes as probably a mapped road culvert, not a railway bridge. R64 removed the long overhead girders beyond ERS, but no note says whether the stray wire run is gone. The causes behind them would recur all along a dense suburban corridor, so check them first.

- **Added later the same day: Shoranur to Coimbatore (Part 3).**
  - **The line.** SRR to Coimbatore Jn is **99.9 km** (Palakkad Jn at 44.2 km). It is double and electrified, with **12 open stations** beyond Shoranur. Palappuram is closed; Bharathapuzha and Chullimada are abandoned.
  - **Shoranur end.** Thrissur–Palakkad trains bypass SRR on the B-cabin chord. The triangle legs at Shoranur are **single for more than 1 km**, a known bottleneck with doubling works under way.
  - **The Walayar ghat.** From Kanjikode to Madukarai the "double line" is really **two single lines on different alignments, up to 2.5 km apart**: the 1861 A line and the 1974 B line, which is about 3 km longer to ease the grade. The line climbs from 78 m at Palakkad to 411 m at Coimbatore. Elephant limits apply in the forest: 45 km/h at night, 65 km/h by day.
  - **Palakkad.** Palakkad Jn is the junction for the single-line Pollachi branch, where trains reverse. The Kerala–Tamil Nadu border is between Walayar and Ettimadai.
- **Added: the inland line via Kottayam (Part 4).** **Confirmed from the repo that the game never goes through Kottayam.** Its route and every timetable pattern run via Alappuzha.
  - **The real inland line.** Ernakulam–Kottayam–Kayamkulam is **114.8 km** against 100.5 km on the coast. It has **17 stations not in the game**, has been fully double since May 2022, and carries most long-distance trains: 136 halting trains at Kottayam against 56 at Alappuzha.
  - **Ernakulam end.** It leaves Ernakulam Jn's south end past the diesel shed to **D Cabin**. A chord from **C Cabin**, just south of Ernakulam Town, also reaches D Cabin, so trains from the north can skip Ernakulam Jn.
  - **Kayamkulam end.** It rejoins at Kayamkulam's north end with no reversal.
  - **Structures.** Kottayam's two 1957 tunnels (84 m and 67 m) are now shunting lines beside a new rock cutting.
- **What ties the three together (Part 5).** All three need the same change: the layout must know several lines with junctions in the middle, not one main line with portals at its ends.
  - **Start with Kottayam.** It needs no new downloads and doesn't move the existing chainage, so it's the cheapest first user of that change.
  - **Then the north and the Gap.** Ernakulam–Shoranur, then the Shoranur junction with Kozhikode and Palakkad–Coimbatore.
  - **Size.** All three together make the map about 2.5 times its current length (about 705 km and about 120 stations). Scenery grows to roughly 435–495 MB.

**Correction to the earlier background:** the latest build on GitHub is now **R68** ("R68 build notes: graphics revamp A-F", commit `da1ed7d`, pushed 29 November 20:51 Singapore time) on `codex/port-indian-rail-assets`, not R63. R64 to R68 are all on GitHub.

**OpenStreetMap:** I couldn't reach OpenStreetMap, Overpass or Geofabrik from my workspace, so this file has no real track geometry. Your PC's pipeline already downloads the Geofabrik southern-zone extract, which covers this whole stretch. Real geometry, bridges, level crossings and yard layouts come from the `extract` and `features` steps there once the bounding box is widened.

---

## Part 1. The real railway, Ernakulam to Kozhikode

### 1.1 Route and length

| Leg | Length | Source |
| --- | ---: | --- |
| ERS – SRR | 107.1 km (IRI) / 106.85 km (official map) | India Rail Info 66320 timetable; TVC division system map 2024 |
| SRR – CLT | 86.2 km | India Rail Info 56602 timetable |
| ERS – CLT | 193.3 km | India Rail Info 16305 timetable (ERS 0.0, SRR 107.1, CLT 193.3) |

Booking sites quote 191 to 193 km (EaseMyTrip 191, ConfirmTkt and Rome2Rio 193). The Wikipedia article on the Shoranur–Cochin Harbour section gives 107 km, and a September 2024 report calls Ernakulam–Shoranur "106 km". The 16305 Intercity covers ERS–CLT in about 3 h 47 min with a 3-minute stop at Shoranur.

The current game route is 278 km, so the extension adds about **70%** more running line. The total would be about 470 km, Kozhikode to Nagercoil.

### 1.2 Stations in order

The columns are:

- **IRI km:** from ERS, as India Rail Info's timetables list it.
- **Official km:** the 2024 Thiruvananthapuram division map's chainage, counted from Shoranur (0.00) southward, so ERS is 106.85. A dash means the label couldn't be read from the PDF.
- **Type, category, platforms, trains, elevation:** from each station's India Rail Info page. Platform counts there are passenger platforms, not tracks. Categories starting "HG" are halt grades. The official map marks Koratti Angadi, Nellayi and Mullurkara "(H)" for halt.

**Ernakulam Junction to Shoranur (Thiruvananthapuram division)**

| # | Code | Station | IRI km | Official km (from SRR) | IRI type / category | Platforms | Halting trains | Elev. | Notes |
|---|---|---|---:|---:|---|---:|---:|---:|---|
| 0 | ERS | Ernakulam Junction | 0.0 | 106.85 | Junction, NSG-2 | 6 | 58 | 1 m | Already in the game |
| – | ERSC | Ernakulam C Cabin | – | – | Cabin | 0 | 0 | | Junction cabin north of ERS |
| 1 | ERN | Ernakulam Town (North) | 2.5 | 104.35 | Regular, NSG-2 | 2 | 143 | 2 m | |
| 2 | IPL | Idappally (Edappally) | 8.6 | – | Regular, NSG-6 | 2 | 17 | | Vallarpadam container line branches near here |
| 3 | KLMR | Kalamassery | 13.3 | 93.59 | Regular, NSG-6 | 2 | 9 | | |
| 4 | AWY | Aluva | 19.5 | 87.43 | Regular, NSG-3 | 3 | 195 | 14 m | Periyar crossing nearby |
| 5 | CWR | Chovvara | 22.7 | 84.21 | Regular, HG-3 | 2 | 8 | 12 m | Map marks (H) |
| – | CIAT | Cochin Airport | – | – | Regular, n/a | 0 | 0 | | Listed, but no platforms or trains. Treat as proposed |
| 6 | AFK | Angamali for Kaladi | 28.6 | 78.31 | Regular, NSG-4 | 3 | 48 | | |
| 7 | KUC | Karukutty | 33.5 | 73.49 | Regular, NSG-6 | 2 | 11 | | |
| 8 | KRAN | Koratti Angadi | 38.0 | 69.04 | Regular, HG-2 | 2 | 8 | | Halt |
| 9 | DINR | Divine Nagar | 41.8 | – | Regular, HG-2 | 2 | 8 | 12 m | Halt |
| 10 | CKI | Chalakudi | 44.1 | 62.88 | Regular, NSG-5 | 3 | 44 | 12 m | Chalakudy river nearby |
| 11 | IJK | Irinjalakuda | 50.2 | 56.65 | Regular, NSG-5 | 2 | 44 | 18 m | |
| 12 | NYI | Nellayi | 56.7 | 50.36 | Regular, HG-2 | 2 | 8 | 13 m | Halt |
| 13 | PUK | Pudukad | 60.5 | 46.51 | Regular, NSG-6 | 2 | 17 | 13 m | |
| 14 | OLR | Ollur | 67.5 | 39.51 | Regular, NSG-6 | 2 | 9 | 16 m | |
| 15 | TCR | Thrissur | 74.0 | 32.81 | Regular, NSG-2 | 4 | 238 | 3 m* | Busiest stop on the stretch |
| 16 | PNQ | Thrissur Punkunnam | 76.4 | 30.80 | **Junction**, NSG-6 | 2 | 24 | | Guruvayur branch (22.63 km from Thrissur on the map) |
| 17 | MGK | Mulankunnathukavu | 83.3 | 23.83 | Regular, NSG-6 | 3 | 10 | 26 m | Wikipedia: 2 platforms, 5 tracks |
| 18 | WKI | Wadakkanchery | 90.8 | 16.34 | Regular, NSG-5 | 2 | 35 | 41 m | |
| 19 | MUC | Mullurkara | 99.1 | 8.07 | Regular, HG-2 | 2 | 7 | 49 m | Halt. Highest listed point |
| 20 | VTK | Vallathol Nagar | 103.1 | 4.11 | Regular, NSG-6 | 4 | 9 | 44 m | Cheruthuruthy, just south of the Bharathapuzha |
| – | SRRB | Shoranur 'B' Cabin | – | 1.23 | Cabin | 0 | 35 passing | | Chord to the Palakkad line |
| 21 | SRR | Shoranur Junction | 107.1 | 0.00 | Junction, NSG-3 | 7 | 128 (13 originating) | 29 m (Wikipedia) | Boundary with Palakkad division |

*Thrissur's 3 m looks low beside 16 m at Ollur and 26 m at Mulankunnathukavu. Treat India Rail Info's elevations as rough.

**Shoranur to Kozhikode (Palakkad division)**

| # | Code | Station | IRI km from SRR | IRI km from ERS | IRI type / category | Platforms | Halting trains | Elev. | Notes |
|---|---|---|---:|---:|---|---:|---:|---:|---|
| 22 | KRKD | Karakad | 5.6 | 112.7 | Regular, NSG-6 | 2 | 4 | 31 m | |
| 23 | PTB | Pattambi | 11.5 | 118.6 | Regular, NSG-5 | 2 | 36 | 24 m | |
| – | KODN | Kodumunda | – | – | Regular, n/a | 2 | **0** | 19 m | **Closed** |
| 24 | PUM | Pallippuram | 20.6 | 127.7 | Regular, NSG-6 | 2 | 10 | 17 m | Line crosses the Thoothapuzha near here |
| – | PEU | Perassannur | – | – | Regular, n/a | 2 | **0** | 16 m | **Closed** |
| 25 | KTU | Kuttippuram | 29.9 | 137.0 | Regular, NSG-4 | 2 | 43 | 17 m | |
| 26 | TUA | Tirunavaya | 36.4 | 143.5 | Regular, NSG-6 | 2 | 12 | | |
| 27 | TIR | Tirur | 45.0 | 152.1 | Regular, NSG-3 | 3 | 107 | 9 m | Kerala's oldest line (1861) |
| 28 | TA | Tanur | 53.0 | 160.1 | Regular, NSG-5 | 3 | 28 | 11 m | |
| 29 | PGI | Parappanangadi | 61.1 | 168.2 | Regular, NSG-5 | 2 | 43 | 10 m | |
| 30 | VLI | Vallikunnu | 66.1 | 173.2 | Regular, NSG-6 | 2 | 18 | 13 m | |
| 31 | KN | Kadalundi | 71.5 | 178.6 | Regular, NSG-6 | 2 | 12 | 9 m | Kadalundi river bridge (2001 accident) |
| 32 | FK | Feroke | 76.2 | 183.3 | Regular, NSG-4 | 2 | 32 | 15 m | Chaliyar river bridge |
| 33 | KUL | Kallayi | 84.4 | 191.5 | Regular, NSG-6 | 2 | 10 | 12 m | Kallai river |
| 34 | CLT | Kozhikode Main | 86.2 | 193.3 | Regular, NSG-2 | 4 | 127 | 4 m | New northern terminal for the game |

**Where sources disagree:**

- **Kodumunda and Perassannur.** The closure report names "Kodunda" and Perassannur among 13 Palakkad-division stations closed "in recent years". erail.in still lists both. India Rail Info shows both with platforms but no trains, so I've treated them as closed. Their exact km isn't in the current timetables; they sit between Pattambi and Pallippuram, and between Pallippuram and Kuttippuram.
- **Kilometres.** India Rail Info and the official map differ by up to about 0.4 km (Mullurkara 99.1 vs 98.78, Vallathol Nagar 103.1 vs 102.74). Ernakulam Town agrees exactly. For train running, the game uses its own measured track geometry and keeps official km as data, as it does today with `register_km`.
- **Platform counts.** These can differ from Wikipedia's figures. The existing station register already treats India Rail Info counts as one of several sources, and the same audit approach should carry over.

### 1.3 Track, electrification, speed and signalling

| Item | Ernakulam–Shoranur | Shoranur–Kozhikode | Source |
| --- | --- | --- | --- |
| Tracks | Double, completed 1986 | Double. Whole Shoranur–Mangaluru line by 2014; Feroke bridge rebuilt for doubling in 2002 | Wikipedia (both section articles); search summary for Feroke |
| Electrified | Yes, 1996 | Yes. Whole section by 2017 | Wikipedia; India Rail Info lists every station as Double Electric-Line |
| Line speed (Dec 2022) | 80 km/h, first phase to 90, later 130–160 | 110 km/h, 130 targeted by March 2025 | Onmanorama, 1 Dec 2022, citing Southern Railway. Not confirmed as done. Wikipedia still says 110 |
| Signalling | ABS installation "progressing", to finish "within two years"; Kavach tender floated (Sept 2024). Shoranur yard to be remodelled so all 7 platforms can send and receive at once | No report found | Construction World, 12 Sept 2024; Wikipedia, Shoranur Jn |
| Capacity | "120% capacity" (passenger association); about 110 trains a day (60 passenger, 35 goods) | No figure found | Construction World 2024; Wikipedia |
| Third line | Plans finalised; a 700 m two-track bridge across the Bharathapuzha next to the existing one (foundation stone laid Sept 2024) | No plan found | India Rail Info news; Wikipedia |

What this means for the game: the whole extension is double line, so the single-line crossing logic won't be needed north of Ernakulam. The current Ernakulam–Thirunettur section stays single, since that doubling is still under construction. The game's 1 km automatic blocks are a game design, as `kerala-coast.md` already says. The real line probably still uses absolute block, at least on the Shoranur side.

### 1.4 The Shoranur junction

What the sources establish:

- Four lines meet at Shoranur: Thrissur from the south, Palakkad from the east, Mangaluru from the north-west and Nilambur from the north (Wikipedia). The station has 7 platforms and 14 tracks. Platforms 1–3 mainly handle trains starting there, and 4–7 handle long-distance trains. There is "a single terminal on the northern side".
- Thrissur–Palakkad trains can avoid the station by running via **Shoranur 'B' Cabin**:
  - In April 2019, five pairs of long-distance trains moved to this route "bypassing Shoranur Junction" and gained stops at Wadakkanchery (Thrissur line) and Ottapalam (Palakkad line).
  - From January 2024, the Sabari Express got the same change: "Wadakkanchery after Thrissur… The next stop after Wadakkanchery would be Ottapalam".
  - The official map puts SRRB 1.23 km south of SRR on the Thrissur line.
  - Wikipedia mentions a long-standing demand for an island station 1 km east to serve "link-line" trains.
- Ernakulam–Kozhikode trains run through SRR. The 16305 Intercity stops at Shoranur for 3 minutes and its distances simply add up (107.1 + 86.2 = 193.3). A reversal would normally take much longer than 3 minutes.

**My inference (not stated outright by any source):**

- The Thrissur line joins the station at its **east end**, beside the Palakkad line. A Thrissur→Kozhikode train therefore runs straight through westwards.
- A Thrissur→Palakkad train would have to reverse in the station unless it uses the B-cabin chord.
- The Nilambur branch, 66 km and single line, leaves from the north side.

Check this against the OSM geometry on your PC before you design the yard.

Other notes:

- The old Cochin Bridge over the Bharathapuzha linked Shoranur and Cheruthuruthy. It now carries only road traffic, and the current rail bridge was built beside it (Wikipedia).
- The Nilambur–Shoranur branch is single line and electrified. Shoranur–Palakkad and Thrissur–Shoranur are double (Wikipedia).
- Wikipedia's Shoranur infobox lists "Closed: 2nd September 2022, Rebuilt: 31st March 2025". This probably refers to the Amrit Bharat redevelopment of the station building (a ₹13 crore budget, due before October 2025). The text doesn't explain it.

### 1.5 Other junctions and branches on the stretch

| Where | Branch | Notes |
| --- | --- | --- |
| Ernakulam Jn / C Cabin (corrected in 4.4: the Harbour line leaves ERS's south-west side; C Cabin is between ERN and ERS) | Kochi Harbour Terminus line | South of ERS, already partly in the game's yard model. CHTS is at 114.60 on the official map |
| Edappally (IPL) | Vallarpadam container terminal line | Includes the 4.62 km Vembanad rail bridge. India Rail Info classes IPL as "Regular", not junction |
| Punkunnam (PNQ) | Thrissur–Guruvayur, 23 km, opened 1994 | India Rail Info classes PNQ as Junction. Wikipedia mentions a planned extension to Tanur via Kuttippuram |
| Shoranur B Cabin (SRRB) | Chord to the Palakkad line | Used by Thrissur–Palakkad through trains |
| Shoranur (SRR) | Palakkad (Jolarpettai–Shoranur line), Nilambur branch | See 1.4 |

### 1.6 Bridges and rivers

Sources for bridge dimensions are thin. OSM `bridge=*` ways from the PBF will be the practical source, as they are for the current route.

| Crossing | Between | What I found |
| --- | --- | --- |
| Periyar | Near Aluva (AWY) | No railway-bridge dimensions found. The Aluva road bridges (Marthanda Varma, Mangalapuzha) appear in results but aren't the rail bridge. OSM will show whether the line crosses one channel or two |
| Chalakudy river | Near Chalakudi (CKI) | No dimensions found |
| **Bharathapuzha** | Vallathol Nagar – Shoranur | First built 1901–02 for metre gauge and converted 1930. A railway blog says "approximately 750 metres… 14-span metal bridge". A PWD-cited site says 322.5 m and 15 spans, but that may be the old road bridge. A 700 m third-line bridge is being added beside the existing one. **The sources disagree; the OSM bridge way will settle the length** |
| Thoothapuzha (Bharathapuzha tributary) | Near Pallippuram | The 1862 line was laid along the Bharathapuzha's north bank "so it never had to cross the Bharathapuzha", except this tributary (railway blog) |
| Tirur–Ponnani river | Around Tirur / Tirunavaya | Not checked |
| Kadalundi river | Vallikunnu – Kadalundi | "Bridge 924". Its pier sank in 2001, derailing the Mangalore–Chennai Mail. About 140 years old then. What replaced it is not in the article |
| **Chaliyar** | Kadalundi – Feroke | Old bridge built 1883 or 1888 (sources differ). A new rail bridge was commissioned in 2002 for doubling (search summaries only) |
| Kallai river | Kallayi – Kozhikode | Not checked |

### 1.7 Tunnels, cuttings, gradients, curves and level crossings

- **Tunnels:** no source mentions any. `tools/maps/extract_tunnels.py` will confirm against OSM.
- **Gradients:** India Rail Info's elevations suggest a low summit between Thrissur and Shoranur: Mulankunnathukavu 26 m, Wadakkanchery 41 m, Mullurkara 49 m, Vallathol Nagar 44 m. Shoranur is 29 m, and the line falls to 9–17 m along the river and coast to Kozhikode (4 m). That is gentle, roughly 1 in 500 on average, well within the game's 1.25% profile limit.

  SRTM picks up canopy and roofs on this wooded laterite stretch. Consider pinning the smoothed rail profile to these station elevations, or to FABDEM, which `distant-hills.md` already plans.
- **Cuttings:** the Mulankunnathukavu–Vallathol Nagar hills are laterite country, where cuttings are likely. I found no source naming specific cuttings. The game's earthworks system already cuts and fills to SRTM, so they'll appear where the terrain needs them.
- **Curves:** no published list found. The game computes curve limits from the alignment (`curve_zones()`, 4.18√R), so OSM geometry is enough.
- **Level crossings:**
  - A 2003 Lok Sabha answer said all ten level crossings between Kuttippuram and Feroke were manned, and four were sanctioned for road overbridges. That is old, and I saw it only as a search summary.
  - In 2025, Palakkad division had fitted sliding booms at 10 gates, with 50 more identified.
  - No current count was found for Ernakulam–Shoranur. The OSM `railway=level_crossing` nodes in the PBF are the practical source. The current pipeline doesn't extract them yet; it only keeps `highway` ways near the line.

### 1.8 Landmarks, terrain and scenery

From the sources:

- The Bharathapuzha runs beside the line from Shoranur to Tirunavaya ("the railway continues to hug the river").
- The Cochin Bridge at Shoranur.
- Tirur–Beypore was Kerala's first railway (12 March 1861).
- Kadalundi river bridge.
- Feroke railway bridge.

From general knowledge (I haven't checked these one by one, so treat them as leads):

- **Ernakulam to Aluva:** Kochi suburbs. The Kochi Metro runs along the national highway near the line around Aluva–Kalamassery–Edappally. The Periyar at Aluva (Aluva Manappuram).
- **Chovvara to Angamali:** close to Cochin airport.
- **Angamali to Ollur:** coconut, paddy and rubber, and the Chalakudy river.
- **Around Thrissur:** a dense town, with the Kole wetlands to the west.
- **Mulankunnathukavu to Vallathol Nagar:** laterite hills and cuttings. Kerala Kalamandalam is at Cheruthuruthy.
- **Shoranur:** the wide, sandy Bharathapuzha bed.
- **Along the north bank to Kuttippuram and Tirunavaya:** the river is beside the line. Tirunavaya was the Mamankam festival ground.
- **Tirur:** a town on the Tirur river.
- **Tanur to Parappanangadi:** the line runs close to the sea, with fishing villages.
- **Kadalundi:** an estuary with a bird sanctuary.
- **Feroke:** the Chaliyar river and old tile works, with Beypore nearby.
- **Kallai:** the river and timber yards.
- **Kozhikode:** the city.
- **Distant hills:** the Western Ghats (Wayanad and Nilambur) rise 30–50 km inland of Kozhikode and Tirur. The Palakkad Gap is east of Shoranur.

---

## Part 2. The game: what extending to Kozhikode takes

Read from `gj94/Train-Game`, branch `codex/port-indian-rail-assets` at `da1ed7d` (R68).

### 2.1 How the current route is built

**Source data** (`docs/kerala-coast.md`, `data/routes/kerala_coast/README.md`):

- Geofabrik southern-zone PBF dated 6 October 2026 (558 MB). This already covers Kerala north of Ernakulam.
- Four SRTM GL1 tiles: N08E076, N08E077, N09E076, N09E077.
- Coordinates are in UTM 43N with a fixed origin (642000 E, 1102000 N). Game X = easting − origin, Z = origin − northing.

**Pipeline** (`tools/maps/`, run on your PC with the cache in `.local/kerala-route/`):

| Step | Script / function | What it does | Kerala Coast assumptions inside |
| --- | --- | --- | --- |
| extract | `kerala_route.py extract` | All `railway=rail/construction/platform` ways and `station/halt` nodes in `BBOX` | `BBOX = (76.15, 8.10, 77.60, 10.05)`: stops just north of ERS |
| plan | `kerala_route.py plan` | Dijkstra along non-service rails between anchor stations (service tracks cost ×5). Trims 700 m beyond the terminals, smooths, attaches stations within 120 m, records OSM spans (bridges) | `refs=['ERN','ERS',…,'NCJ','SUCH']`. Terminals `['ERS','NCJ']` must have "Junction" in their name. A special 450 m snap for TVCN |
| terrain | `kerala_route.py terrain` | SRTM rail profile (25th percentile, smoothed, 1.25% cap), 4096 m elevation tiles out to 11 km, chainage and station heights | Needs the SRTM tiles present |
| sections | `kerala_route.py sections` | Single or double between stations, from parallel mapped running lines; halt and major flags | `major` list is hard-coded |
| features | `kerala_route.py features` | Buildings, land, water, roads, streams, rails, coastline within 1.8 km of the line | Slowest step |
| tiles | `kerala_route.py tiles` | 512 m scenery tiles (mask plus features) within 1.7 km | |
| ops | `station_operations.py`, `station_corrections.py`, `apply_station_register.py` | Operating roads per station from OSM cross-sections. Dated corrections (e.g. NCJ doubling). Your 56-row CSV register for platform counts and names | Per-station dictionaries keyed by code (FACES etc.) |
| geometry | `rail_geometry.py` | Continuous-curve smoothing (≤4.9 m), running-side normalisation. Idempotent; run last | |
| structures | `railway_structures.py` | Bridge envelopes from OSM bridge spans and water crossings | |
| horizon | `build_horizon.py` | Distant terrain from the cached SRTM tiles (`data/terrain/horizon/`) | No source tile north of 10°N; that strip is faked |

**Runtime** (`sim/layouts/kerala_coast.gd`, 689 lines):

- `route.json` holds 55,617 alignment samples at 5 m and 56 stations.
- `_build()` makes station yards (ladders, crossovers at double-line stations), 1 km automatic blocks, single-line groups, depot leads at `DEPOT_STATIONS = ERS, ALLP, KYJ, QLN, TVCN, TVC, NCJ`, curve and works speed zones (`WORKS` is a list of hard-coded chainages), and a **boundary portal** at each end.
- The model is linear: one chainage axis, and sections only between consecutive stations. Only the two terminals get portals: `_boundary()` builds a 2 km `*_END` approach and a 1.2 km `*_PORTAL` road with entry and exit timing points.
- `sim/boundary_services.gd` checks that portal stops only appear at the ends of a working.

**Traffic:**

- `sim/timetables/kerala_network.gd` (208 services) and the shipped Coastal Overtakes day (190 services, authored in `tools/timetables/kerala_overtakes.gd`).
- Off-map journeys use `NORTH` and `SOUTH` city lists. Every northern train, whether Mangaluru, Chennai, Bengaluru or Delhi, currently enters at the ERS north portal. Example from the progress notes: "V003 (Shoranur–Tuticorin, enters beyond Ernakulam about 13:40)".

**Prepared data tied to the track graph:**

| Folder | Size |
| --- | ---: |
| `data/timetables` | 2.8 GB |
| `data/railway_times` | 546 MB |
| `data/service_starts` | 170 MB |

`docs/overtakes-day.md` says prepared timetables fingerprint every file under `sim/`. `map-corrections.md` says saves and service files are refused when the geometry signature changes.

**Sizes now** (`data/routes/kerala_coast`, 195 MB):

| Item | Count | Size |
| --- | ---: | ---: |
| Scenery tiles | 4,305 | 178 MB |
| Elevation tiles | 464 | 15 MB |
| `route.json` | | 2.3 MB |
| Buildings | 336,756 | |
| Roads | 50,424 | |

### 2.2 Where the new section joins

- The alignment starts **744 m north of ERS** (chainage 0). `plan()` already routes from ERN to ERS, then trims to ERS − 700 m. So the OSM main line towards Ernakulam Town is already identified in the cache.
- North of chainage 0, the game builds an invented straight: `ERS_END_D/U` (2 km), then `ERS_PORTAL_D/U` (1.2 km to `ERS_NETWORK_*`). In R63 the terrain had to be graded to these roads because they lie outside the mapped route.
- With the extension, the ERS north portal disappears. ERS becomes a through station, and its north throat connects to the real double line through Ernakulam C Cabin to Ernakulam Town.
- ERS's 6 operating roads in `operations.json` stay as they are. Its north-end yard ladder and crossovers need checking against the real throat, which the current yard model only approximates.

### 2.3 Loose ends past Ernakulam: fix or understand first

1. **The deck beside the down line.** R63 noted "beyond Ernakulam a bridge deck sits beside the down line instead of under it". The R64 progress entry adds: "The deck with railings beside ERS_END_D is not a railway bridge (no spans at negative chainage); probably a mapped road culvert. Not fixed."

   The extension removes the invented track, so this spot goes away. But the cause, a road bridge or culvert rendered with railings near the track, would repeat at the many road and stream crossings through Kochi and Thrissur. Find out which feature it is and how it's drawn before adding 190 km of dense suburb.
2. **The overhead wire run across the grass.** R63 noted it. R64 changed OHE support planning per group of tracks (`GROUP_GAP` 20 m), which removed "the ~100 m portal girders across fields beyond ERS". No note confirms the stray wire run is also gone. Check it in R68 before extending, because depot leads and diverging approaches like these will appear at every new junction (Edappally, Punkunnam, Shoranur).
3. **Terrain beyond the mapped ends** (fixed in R63 by indexing edges beyond the mapped ends). The same trick will be needed at the new Kozhikode portal.
4. **Known harness failures** to clear or record before a big change: `check_scenery_playable` fails because there's no `scenery_plan` on the default route, and `check_walking_playable --kerala` has 3 checks failing. Both are older problems and not caused by this, but they muddy a regression check.

### 2.4 Data to gather

| Data | How | Notes |
| --- | --- | --- |
| OSM rails, stations, platforms, bridges, roads, buildings, water, coastline | The same Geofabrik southern-zone PBF. Widen `BBOX` to about `(75.70, 8.10, 77.60, 11.35)` | Decide whether to keep the 6 Oct snapshot (consistent with the current south) or take a fresh one (see decisions) |
| Level crossings | Add `railway=level_crossing` / `crossing` nodes to `extract` | New. Gates, booms and lodges are scenery the coast line doesn't have now |
| SRTM GL1 | N10E075, N10E076, N11E075, plus N11E076 for the Wayanad/Nilambur hills on the horizon | Same OpenTopography archive and checksums as today. Also fills the faked strip north of 10°N on the horizon |
| Bare-earth DEM (optional) | FABDEM, already planned in `distant-hills.md` | Helps on the wooded laterite section |
| Station register | A new CSV in the existing 56-column format for the 34 new stations | The tables in 1.2 are a starting point (India Rail Info codes, km, categories, platforms, elevations). Add Wikipedia and OSM counts as the current register does |
| Station reference photos | For authored frontages (Thrissur, Shoranur, Kozhikode at least) | As for ERS, TVC and NCJ |
| Official km | Thiruvananthapuram division map (south of SRR, legible above). Palakkad division map for SRR–CLT | I couldn't find the Palakkad map. India Rail Info km is the fallback |

### 2.5 What can be reused, and what's new

**Reusable as is, or with constants widened:**

- All OSM and SRTM conversion code: extract, features, terrain, tiles, structures, rail geometry, road network and finishes.
- Station operations from OSM cross-sections, and station correction and audit tooling.
- The runtime streaming of 512 m tiles and 4096 m elevation tiles. It is chunked and spatial, so length alone isn't a problem.
- Double-line stations with crossovers (R60), 1 km automatic blocks, curve speed zones from geometry, OHE, km posts, signal boxes, mast plates, station lighting and boards, crowds, homesteads.
- The coastal station model family for the many small stations.

**Needs changing:**

| Area | Change |
| --- | --- |
| `kerala_route.py` | `BBOX`. Anchor list prefixed with the northern stations (CLT, FK, TIR, KTU, PTB, SRR, TCR, AWY, ERN…). Terminals: CLT has no "Junction" in its name, so the `'Junction' in name` filter fails for it. `major` list. Possibly a smaller snap radius in dense Kochi |
| Chainage | Every chainage-keyed thing must move together: `WORKS`, bridge intervals in `structures.json`, `sections`, `chainage`, station `s`, km posts. See decision 3 |
| `kerala_coast.gd` | `DEPOT_STATIONS` (add CLT, SRR, probably TCR). `x_min` (Kozhikode is about 57 km west and 142 km north of the origin, so X reaches about −60 km). New mid-route portals (below). Route `name` |
| `apply_station_register.py` / `station_corrections.py` | Per-code dictionaries for the new stations, e.g. SRR's 7 platforms and CLT's 4 |
| `build_horizon.py` | New tiles |
| `kerala_network.gd` / `kerala_overtakes.gd` | Split the `NORTH` families by portal (below). Re-author the day |
| Tests and tools | `test_kerala_route.gd`, `check_kerala_geography.gd`, captures, and everything that hard-codes `"ERS"` as the northern end (about 30 files) |

**Genuinely new:**

1. **Junctions in the middle of the route.** The layout only knows one main line, with portals at the ends. Shoranur needs, as a minimum:
   - an exit/entry portal pair towards **Palakkad** from the SRR east end;
   - a portal pair for the **B-cabin chord** on the Thrissur line, so Ernakulam–Palakkad trains can bypass SRR as they really do;
   - a single-line portal towards **Nilambur**.

   Optionally, add a single-line portal for **Guruvayur** at Punkunnam and the Vallarpadam line at Edappally (freight only, could be scenery). `_boundary()` and `boundary_services.gd` assume portals only at the two terminals ("Boundary timing points belong only at the ends of a working"). Mid-route portals keep that rule for each working, but need a junction built off the main line instead of at the end of the chainage.
2. **Shoranur yard.** 7 platforms, 14 tracks, a terminal side for starting trains (Nilambur, Palakkad and Kozhikode MEMUs), and a through route from the east end to the west end. It's the biggest yard after ERS and the first with lines leaving it in three directions. It needs its own authored frontage.
3. **Long bridges.**
   - The Bharathapuzha girder bridge at Shoranur. Its length is disputed, and it may have a parallel third-line bridge under construction if you choose to show current works.
   - The Periyar at Aluva.
   - The Chaliyar at Feroke.
   - Kadalundi.

   `railway_structures.py` builds envelopes from OSM spans plus water. The existing rendering covers long bridges (the Aroor backwater bridge). Through-girder truss types like Shoranur's would be a new bridge style if you want them recognisable.
4. **Kozhikode terminal and its north portal.** It mirrors NCJ: CLT becomes the northern end, with a 2 km `CLT_END` and portal towards West Hill. Northern long-distance trains (Mangaluru, Kannur, Mumbai, Delhi via Konkan) enter there.
5. **Timetable families.** Today every "NORTH" train enters at ERS. After the extension:
   - Kozhikode portal: Mangaluru, Kannur, Mumbai, Pune, Delhi via Konkan and similar.
   - Palakkad portal or B-cabin chord: Chennai, Bengaluru, Hyderabad, Patna, Guwahati and similar.
   - Nilambur and Guruvayur portals: locals.

   On top of that come locals and MEMUs on ERS–TCR, ERS–SRR and SRR–CLT. Ernakulam–Shoranur is the busiest stretch in Kerala (120% capacity), so the operating day gets denser where traffic is heaviest.

### 2.6 Performance and size

These are estimates scaled from the current 278 km route. The extension adds about 193 km.

| Item | Now | Added (estimate) | Note |
| --- | ---: | ---: | --- |
| Alignment samples (5 m) | 55,617 | about +38,700 | `route.json` about 2.3 MB → about 4 MB. Parsed whole at start-up |
| Scenery tiles (512 m) | 4,305 / 178 MB | about +3,000 / +125–160 MB | More if building density is higher. Kochi suburbs, Thrissur and Malappuram's coastal towns are dense |
| Buildings | 336,756 | likely +250k to +400k | My guess from settlement density, not measured |
| Elevation tiles (4096 m) | 464 / 15 MB | about +320 / +10 MB | |
| Stations | 56 | +34 | Station lighting, boards and crowds are per station chunk, streamed |
| Prepared timetables and snapshots | about 3.5 GB | likely 1.5–2× after re-authoring | Plus the authoring runs: the R62 full-day run took about 95 min and the delayed run about 55 min, single-threaded. Expect roughly 1.7× longer or more with more services |
| Simulation | 190 services | more services over 470 km | The whole railway simulates all the time. Dispatcher cost grows with trains and blocks. Profile the planner before adding junction traffic |

**Precision:** the floating render origin and edge-local coordinates were designed for routes 200 km across. Kozhikode lies about 150 km from the origin, comparable to Nagercoil today, so I don't expect a new precision problem. Keep the fixed UTM origin, because zone 43N covers 72–78°E.

**Loading:** there's a single `route.json` and the per-station operations JSON. Neither is a concern at twice the size. The streamed tiles scale with the distance you can see, not the route length.

### 2.7 Decisions you'd need to make

_Superseded by Part 5 where they differ, now that Palakkad–Coimbatore and the Kottayam loop are in scope. Kept for the Kozhikode-only detail._

1. **Scope and phasing.** Build ERS–CLT in one go, or in two phases? Phase 1 would be ERS–Shoranur, 107 km of busy double line with Thrissur. Phase 2 would be Shoranur–Kozhikode, with the junction and the coast. I'd do two phases, with Shoranur as the end of phase 1 using simple portals. That gets the busiest section playable first and leaves the junction design to phase 2.
2. **How much of the Shoranur junction to model.** Either keep everything except the main line as portals (Palakkad, B-cabin chord, Nilambur), or model real branch track some distance beyond the station. Portals fit the current architecture. I recommend portals.
3. **Chainage.**
   - **Option A:** rebase, with chainage 0 near Kozhikode. Every stored chainage shifts once. The pipeline does this naturally when the anchor list starts at CLT.
   - **Option B:** keep ERS at 744 m and run the new section into negative chainage. The runtime clamps chainage to ≥ 0 and treats negative values as off-route ("no spans at negative chainage"), so this fights the code.

   I recommend A. Saves and timetables break either way.
4. **Line speeds.** Keep the game's 130 km/h double-line limit, or use the real limits: Ernakulam–Shoranur 80 (maybe 90 now), Shoranur–Kozhikode 110 (maybe 130). Real limits change the feel a lot on the extension.
5. **Signalling.** Keep 1 km automatic blocks everywhere (a game design, as today), or show absolute block with fewer signals on the Shoranur–Kozhikode side.
6. **Extend in place or add a new route.** Extending `kerala_coast` invalidates current saves, service files and the shipped Coastal Overtakes day. A separate route id (e.g. a Kozhikode–Nagercoil route) keeps the old one playable but doubles the data shipped.
7. **OSM snapshot.** Reuse 6 October 2026 for consistency, or take a fresh extract. A fresh one changes the existing south too, so the current station audits would need re-running.
8. **Closed and proposed stations.** Show Kodumunda and Perassannur as disused platforms, or leave them out? Leave out the "Cochin Airport" listing, which has no trains?
9. **The third line and works in progress.** Show the third-line Bharathapuzha bridge works and ABS works as scenery, or stay with the line as built.
10. **The timetable.** How many services, and which real train families to represent (Kozhikode–Ernakulam intercity, Thrissur and Shoranur MEMUs, Chennai and Bengaluru trains via the Palakkad portal, Konkan trains via the Kozhikode portal). The progress notes say only one operating day ships.

### 2.8 Sensible order of work

_Superseded by Part 5 where they differ, now that Palakkad–Coimbatore and the Kottayam loop are in scope. Kept for the Kozhikode-only detail._

1. **Clean up first.** Identify and fix the deck beside the down line (how road culverts and bridges near the track are drawn) and confirm the stray wire run is gone in R68. Clear or document the three walking-harness failures and the `check_scenery_playable` failure.
2. **Decide** points 1–6 above.
3. **Data on the PC.**
   - Download the four extra SRTM tiles.
   - Widen `BBOX` and extract. Add level-crossing nodes.
   - Run `plan` with the extended anchors and check the path through Shoranur. The Dijkstra could pick the B-cabin chord or a yard road if the anchors don't include SRR.
   - Check the Shoranur layout against the inference in 1.4.
4. **Pipeline generalisation.** Remove the ERS/NCJ "Junction" terminal assumption and other hard-coded codes. Move `WORKS` to data keyed by chainage. Rerun the pipeline end to end: terrain, sections, features, tiles, operations, register, geometry, structures, horizon.
5. **Station register** for the 34 new stations, starting from the 1.2 tables, with an audit like the current one.
6. **Runtime layout.** Remove the ERS north portal. Add the CLT north portal. Generalise portals to mid-route junctions (Shoranur ×3, optionally Punkunnam). Build the SRR yard. Update depot stations. Update tests that assume ERS is the northern end.
7. **Scenery and structures.** Bridge envelopes (Bharathapuzha, Periyar, Chaliyar, Kadalundi). Authored frontages for Thrissur, Shoranur and Kozhikode. Level-crossing gates. Check homestead infill and road finishing in dense towns (TUVR was already the slowest view).
8. **Performance pass.** Run F10 runs at Thrissur, Aluva and Kozhikode against TUVR. Check streaming at Shoranur, where three lines meet, and on the Bharathapuzha bridge.
9. **Timetable.** Re-author network families by portal. Re-author the operating day and run the full-day and delayed audits. Regenerate the prepared timetables, snapshots and service starts.
10. **Build, then playtest**: Ernakulam to Thrissur, then Thrissur to Shoranur, then Shoranur to Kozhikode.

---

## Part 3. Shoranur to Coimbatore through the Palakkad Gap

Added 29 November 2026 after the follow-up "also research the Shoranur line towards TN, since both merge here". Real railway first (3.1–3.9), then the game (3.10–3.14).

### 3.1 Route and length

| Leg | Length | Source |
| --- | ---: | --- |
| SRR – PGT (Palakkad Jn) | 44.2 km | India Rail Info, 56604 Shoranur–Coimbatore passenger (all stations, updated 2 Jan) |
| PGT – PTJ (Podanur Jn) | 49.8 km | same |
| PTJ – CBE (Coimbatore Jn) | 5.9 km | same; 66605 gives the same 5.9 km |
| **SRR – CBE** | **99.9 km** | same |
| PGT – PGTN (Palakkad Town, Pollachi branch) | 4.0 km | India Rail Info, 66605 Coimbatore–Palakkad Town MEMU |

- The line is the western end of the old Madras Railway main line (Wikipedia, Jolarpettai–Shoranur line). Its 1862 extension through the Palghat Gap joined the 1861 Tirur–Beypore line, so SRR–Palakkad is as old as the coast line.
- Onmanorama (2022) quotes "the 92.75-km Pothanur-Shoranur route" for the speed plan. That is close to India Rail Info's 94.0 km for SRR–PTJ.
- Electrified: Coimbatore end 1995–96, Shoranur end 1996–97 (Wikipedia).
- Indian Railways' own chainage on this line counts down towards Podanur. The NGT report gives Palakkad Jn as km 534.47 and Madukarai as km 495.58.

### 3.2 Stations in order

Columns as in 1.2. "IR km" is the official chainage from the NGT committee report, where it gives one. Type, category, platforms, halting trains and elevation come from each station's India Rail Info page.

| # | Code | Station | IRI km from SRR | IR km | IRI type / category | Platforms | Halting trains | Elev. | Notes |
|---|---|---|---:|---:|---|---:|---:|---:|---|
| 0 | SRR | Shoranur Junction | 0.0 | | Junction, NSG-3 | 7 | 128 (13 originating) | 29 m (Wikipedia) | Already in Part 1 |
| – | SRRA | Shoranur 'A' Cabin | – | | Cabin | 0 | 0 | | Palakkad-side cabin at SRR |
| – | BPZA | Bharathapuzha | – | | **Abandoned** halt | – | – | 27 m | Leave out, or show as a disused platform |
| 1 | MNUR | Mannanur | 5.9 | | Regular, NSG-6 | 2 | 8 | 32 m | |
| 2 | OTP | Ottappalam | 12.9 | | Regular, NSG-3 | 2 | 56 | 33 m | Gets B-cabin chord trains (see 3.4) |
| – | PLPM | Palappuram | – | | Regular, HG-3 | 2 | **0** | | **Closed**; also on the 2025 Onmanorama closure list |
| 3 | LDY | Lakkiti | 20.4 | | Regular, NSG-6 | 2 | 10 | 44 m | Lakkidi: the only level crossing still open on SRR–PGT (July 2025) |
| 4 | MNY | Mankara | 28.2 | | Regular, HG-3 | 2 | 8 | 56 m | Halt grade |
| 5 | PLL | Parli | 35.6 | | Regular, NSG-6 | 2 | 10 | 63 m | |
| 6 | PGT | Palakkad Junction (Olavakkode) | 44.2 | 534.47 | Junction, NSG-2 | 5 | 182 (7 originating) | 78 m | Division HQ, MEMU shed, Pollachi branch |
| 6a | PGTN | Palakkad Town | (PGT + 4.0) | | | | | 84 m | First station on the Pollachi branch |
| – | KTKU | Kottekad | – | 528.00 | Regular | 0 | 0 | 98 m | No platforms or trains; a block station at most |
| 7 | KJKD | Kanjikode | 57.8 | 520.83 | Regular, NSG-6 | 2 | 14 | | Twin single lines start here (3.6) |
| – | CLMD | Chullimada | – | 514.97 (A line) | **Abandoned** | – | – | 178 m | On the A line only |
| 8 | WRA | Walayar | 70.2 | 509.59 | Regular, NSG-6 | 2 | 14 | 214 m | Last station in Kerala |
| 9 | ETMD | Ettimadai | 78.9 | 500.52 | Regular, NSG-6 | 2 | 14 | 313 m | First station in Tamil Nadu |
| 10 | MDKI | Madukarai | 84.1 | 495.58 | Regular, NSG-6 | 3 | 14 | | Twin single lines rejoin here |
| 11 | PTJ | Podanur Junction | 94.0 | | Junction, NSG-4 | 5 | 101 (6 originating) | | |
| 12 | CBE | Coimbatore Junction | 99.9 | | Junction, NSG-2 | 6 | 115 (36 originating) | 411 m | Possible eastern end of the map |

India Rail Info lists every station here as "Double Electric-Line".

So there are **12 open stations beyond SRR**, plus Palakkad Town if the Pollachi branch gets a short stub. Palappuram, Bharathapuzha and Chullimada are closed or abandoned. Kottekad has no platforms.

**Where sources disagree:**

- India Rail Info km and the NGT chainage differ by up to about 1 km between stations. For example, Kanjikode–Walayar is 12.4 km on India Rail Info but 11.24 km (A line) or 12.24 km (B line) in the report. India Rail Info probably mixes the two lines.
- Elevations are India Rail Info's own and rough, as in Part 1. They still show the climb clearly: 78 m at Palakkad, 214 m at Walayar, 313 m at Ettimadai, 411 m at Coimbatore.

### 3.3 Track, electrification, speed and signalling

| Item | Shoranur – Palakkad | Palakkad – Walayar – Madukarai (the ghat) | Madukarai – Coimbatore | Source |
| --- | --- | --- | --- | --- |
| Tracks | Double, except the single legs at Shoranur (3.4) | Two **separate single lines** on different alignments (3.6) | Double | India Rail Info; NGT report; Kerala Kaumudi 2024 |
| Electrified | Yes (1996–97) | Yes | Yes (1995–96) | Wikipedia |
| Line speed | "Group B", up to 130 km/h (Wikipedia). The 2022 plan aimed for 130 km/h on Podanur–Shoranur in its first phase. A search summary says 110→130 by March 2026. **Not confirmed as done.** | Elephant limits: **45 km/h at night** (18:00–06:00) over 13.9 km of the A line and 19.41 km of the B line. **65 km/h by day** for passenger trains. Goods trains are lower (the report gives 25 km/h on A and 35 km/h on B) | As the main line | Wikipedia; Onmanorama 2022; NGT report |
| Level crossings | Lakkidi is "the only level cross that remains operational in the 44 kilometre stretch", and all are to close by 2026 (July 2025) | LC No. 154 has a "bee-sound" elephant alarm | Not checked | Onmanorama 2025; NGT report |
| Signalling | No source found | No source found | No source found | |

A Madras High Court report (search summary only) says Southern Railway called a limit below 45 km/h in the ghat "not feasible" because of the gradient. It also says routing trains via Pollachi instead (97.68 km of single line) would add about 143 minutes, and that at least 24 elephants were killed between Walayar and Kanjikode in 18 years.

### 3.4 The Shoranur end: A cabin, B cabin and the single legs

What the sources establish:

- **Shoranur A Cabin (SRRA)** is India Rail Info's cabin on the Palakkad side of SRR. **Shoranur B Cabin (SRRB)** is on the Thrissur line, 1.23 km from SRR (official map, Part 1).
- **The chord.** Thrissur–Palakkad through trains run between B cabin and the Palakkad line without entering SRR. The five train pairs moved in 2019 and the Sabari Express from January 2024 gained stops at Wadakkanchery and Ottapalam this way (Part 1.4).
- **The triangle legs are single.** Kerala Kaumudi (August 2024): the "Thrissur-Shoranur route and Palakkad-Shoranur route is single lane for more than one kilometre", and trains are held between Shoranur and Vallathol Nagar. The Hindu (via inkl) says the same: about 1 km of single track runs out of Shoranur towards both Thrissur and Palakkad.
- **Works.**
  - A DPR for doubling "the one-km triangle that connects Vallathol Nagar with Shoranur" was sent to the Railway Board (inkl, undated).
  - ₹67.39 crore was awarded to an Ernakulam contractor, bridge first, yard remodelling included (Kerala Kaumudi). The completion date it gives is unclear, February 2025 or 2027.
  - The Hindu says doubling needs electronic interlocking, Shoranur yard remodelling, a new Bharathapuzha bridge, and tying in with the Ernakulam–Shoranur third line.

**My inference** (consistent with Part 1.4; check against OSM):

- SRR faces east–west. The Palakkad line and the Thrissur line both reach it from the east, and the Kozhikode line leaves west.
- **Kozhikode ↔ Palakkad** trains (for example Mangaluru–Chennai) run straight through SRR without reversing.
- **Ernakulam ↔ Palakkad** trains either use the B-cabin chord (most long-distance trains) or would reverse in SRR.
- The single stretches are the legs of the triangle where the Thrissur line, the chord and the Palakkad line meet near the Bharathapuzha bridge.

### 3.5 Palakkad Junction and the Pollachi branch

- PGT, also called Olavakkode, is the junction and divisional headquarters, with 5 platforms and 182 halting trains (India Rail Info). Palakkad has a MEMU shed (Wikipedia).
- **Palakkad–Pollachi line** (Wikipedia):
  - 58 km, single line, electrified, 110 km/h.
  - Opened as metre gauge on 1 April 1932. Closed for gauge conversion from 10 December 2008 to 25 October 2015, with passenger trains back from 16 November 2015.
  - Stations: PGT, Palakkad Town, Pudunagaram, Vadakannikapuram, Kollengode, Muthalamada, Meenakshipuram, Annamalai Road, Pollachi Jn.
  - With no bypass, trains need a loco reversal at Palakkad Jn, "often cited as major bottleneck". PGT–PGTN was dual gauge before conversion.
- The 66605 MEMU runs CBE → PGT (3-minute stop) → PGTN, 4 km in 15 minutes.

**Which end the branch leaves PGT from isn't stated.** The reversal note plus that short stop suggest that trains from Coimbatore run straight on to Palakkad Town and trains from Shoranur reverse. But a MEMU can change ends in 3 minutes, so check OSM.

### 3.6 The Walayar ghat: two single lines on two alignments

From the NGT committee report (data to 1 September 2021, site visit 4 September 2021):

- **Line A** was laid in 1861 and is described as the Down line, 48.26 km. **Line B** was built in 1974 and is described as the Up line, 52.56 km. Between Palakkad Jn and Madukarai, A is 39.05 km and B is 42.046 km. B includes about 3 km of extra length to ease the gradient.
- They run as "twin single lines" between km 485/920 and km 534/470:

| Stretch | Line A | Line B | How far apart |
| --- | ---: | ---: | --- |
| Kanjikode – Walayar | 11.24 km | 12.24 km | 500 m to 2.5 km |
| Walayar – Ettimadai | 9.07 km | 10.70 km | 200 m to 1.7 km |
| Ettimadai – Madukarai | 4.92 km | (diverge again after Ettimadai, rejoin at Madukarai) | |

- The lines diverge at Kanjikode, rejoin at Walayar, diverge again and rejoin at Ettimadai, then diverge once more and rejoin at Madukarai. So the stations are where the two tracks meet. Between stations each track carries one direction only.
- The A line is the steeper one towards Podanur.
- Between Kanjikode and Madukarai the line runs through reserve forest. There are elephant ramps and underpasses (proposed, unfunded) at km 505–506, and solar lights at the cuttings at km 510.9–511.2 and km 512.2–512.4.

**Gradient** from India Rail Info elevations, averaged and rough:

- PGT → WRA: 136 m over 26 km, about **1 in 190**.
- WRA → ETMD: 99 m over 8.7–10.7 km, about **1 in 90 to 1 in 110**. This is the steepest part.
- ETMD → CBE: about 98 m over 21 km, about 1 in 215.

I found no published ruling gradient.

**Directions.** In Southern Railway usage "Down" usually means away from Chennai, which here is towards Shoranur. That would make the old A line the Shoranur-bound track and the eased B line the Coimbatore-bound, uphill track. That's my inference, not stated in the report. Check it against OSM direction tags or ask before building.

### 3.7 Bridges and rivers

- **The Bharathapuzha.** The 1862 line follows the river from near Palakkad towards Shoranur without crossing it (Platform7 blog). So SRR–PGT runs along the river valley, not over it. The only big Bharathapuzha bridge in this area is the Thrissur line's at Shoranur (Part 1.6). Its planned doubling is tied to the triangle works.
- **Tributaries near Palakkad.** The Kalpathipuzha and Kannadipuzha join the Bharathapuzha around Parli and Palakkad. I didn't confirm which ones the railway crosses. OSM will show.
- **In the ghat:** streams, cuttings and forest. No bridge dimensions found. Walayar has a reservoir nearby (general knowledge, not checked).

### 3.8 The Kerala – Tamil Nadu border and the division boundary

- Walayar is in Kerala (Palakkad district) and Ettimadai is in Tamil Nadu (Coimbatore district). The NGT report puts the Ettimadai–Walayar elephant ramps "in Tamil Nadu". So the border crosses the line somewhere between Walayar and Ettimadai, probably close to Walayar. I didn't find the exact point. The OSM state boundary relation in the PBF will give it.
- Palakkad division runs the ghat (NGT report). Salem division, formed in 2007, took over the Jolarpettai–Podanur stretch. I didn't confirm which division Coimbatore Jn sits in.
- In the game this matters only for scenery: Kerala- or Tamil Nadu-style station boards, signs in Malayalam or Tamil, and roadside detail.

### 3.9 Terrain and scenery

From the sources:

- Shoranur to Palakkad runs along the Bharathapuzha valley.
- From Kanjikode to Madukarai the line runs through reserve forest, with elephants, night speed limits, cuttings and solar-lit cuttings.
- The line climbs from 78 m at Palakkad to 411 m at Coimbatore.

From general knowledge (leads, not checked one by one):

- **Ottapalam to Parli:** paddy, coconut and river scenery.
- **Palakkad plain:** wide paddy fields and palmyra palms, with the Nelliampathy hills to the south and the Attappadi/Nilgiri side to the north. The Gap is roughly 30–40 km wide.
- **Kanjikode:** an industrial area.
- **Walayar:** a forest checkpost town on the state border.
- **Madukarai:** limestone and cement works.
- **Coimbatore:** a large city on the drier Tamil Nadu plateau.

The horizon is the selling point. The Western Ghats close in on both sides of the Gap, which the current coast route never shows.

### 3.10 How this fits with the Kozhikode extension

Part 2 treated everything at Shoranur except the main line as **portals** (Palakkad, the B-cabin chord, Nilambur). Building the Palakkad line for real changes that:

- **SRR becomes a real three-way junction** on the map: Thrissur/Ernakulam to the south-east, Kozhikode to the west, Palakkad to the east. Nilambur stays a portal.
- **The B-cabin chord becomes real track**, about 1.5 km by inference. It joins the Thrissur line at SRRB to the Palakkad line east of SRR. The single-track legs from 3.4 come with it, and they are the real bottleneck.
- **There is now a second line with its own chainage.** The current layout knows one chainage axis with portals only at its two ends (Part 2.1). The cleanest change is a small set of **lines**, each a linear chainage axis with its own stations, sections, blocks and curve zones, joined at **junction nodes**. The Kozhikode main line would be one line. Shoranur–Coimbatore would be another, with chainage 0 at SRR. The chord would be a third, short one. This is not a fully general track graph. It is the same Kerala model, repeated per line. The Kottayam loop (Part 4) needs exactly the same thing, so it's worth doing once.
- **`boundary_services.gd`'s rule** ("Boundary timing points belong only at the ends of a working") still holds per working. Portals just move to the ends of lines: CBE, Pollachi at PGT, Nilambur at SRR, and CLT.

### 3.11 What's genuinely new for the game

1. **The ghat as two directional single lines.** `sections()` decides single or double from parallel mapped running lines. Here it would see one single line, and `plan()`'s Dijkstra would follow only one of the two alignments.
   - The runtime's double-line model puts the D and U tracks at fixed offsets beside each other (see ERS's `roads` offsets in `operations.json`).
   - The ghat needs a **split double line**: two one-way single lines on their own geometry, up to 2.5 km apart, meeting at Kanjikode, Walayar, Ettimadai and Madukarai.
   - This is new geometry, new block logic (one-way lines) and a wider scenery band.
2. **Time-of-day speed limits.** The elephant limits (45 km/h at night, 65 km/h by day, lower for goods) are speed zones that change with the clock and the train type. `WORKS` today is a fixed list of chainages with one speed. This needs a zone with times and categories, and the dispatcher and prepared timetables have to know about it.
3. **Gradient.** `terrain()` caps the rail profile at 1.25%. The ghat averages about 1.0–1.1% on the steepest stretch, so the cap probably won't distort it. But it's the first real climb in the game, so check train performance on it, heavy goods above all.
4. **Palakkad Jn yard.** 5 platforms, MEMU shed, a reversing branch to Pollachi. It's the first junction where trains reverse.
5. **Eastern end.** CBE as the terminal with a portal towards Erode and Chennai (and Mettupalayam). Or stop at PTJ with portals to Coimbatore and to the Pollachi/Dindigul line. From general knowledge, PTJ is the junction for the Pollachi line and CBE for Mettupalayam and Irugur; India Rail Info classes both as Junction. Podanur–Irugur (1873) also lets some trains bypass Coimbatore Jn. **Check the OSM layout** before choosing.
6. **New station styles.** Tamil Nadu boards and fittings east of Walayar.

### 3.12 Timetable families

- **Coimbatore portal:** Chennai, Bengaluru, Hyderabad, Patna, Guwahati and other "NORTH" families in `kerala_network.gd` that really come through the Gap. Today they all enter at the ERS north portal.
  - Those running to Ernakulam and the south use the B-cabin chord and skip SRR.
  - Those to Kozhikode and Mangaluru run through SRR.
- **Locals:** Palakkad and Coimbatore MEMUs, Shoranur–Coimbatore passengers like 56604, Palakkad Town–Coimbatore MEMUs like 66605, Pollachi trains reversing at PGT, and Nilambur trains at SRR.
- **Freight:** Kanjikode industry and Madukarai cement are leads, not checked. The night elephant limits push freight onto slow night paths.

### 3.13 Size and cost

These are estimates scaled from the current route, as in 2.6.

| Item | Added (estimate) | Note |
| --- | ---: | --- |
| Running line | about 100 km, plus about 25 km of separate second alignment in the ghat | SRR–CBE 99.9 km |
| Alignment samples (5 m) | about +20,000 main, +5,000 ghat second line | |
| Scenery tiles (512 m) | about +1,500 to +1,800 / +65–80 MB | The band is wider where the ghat lines are far apart. The forest is sparse, but Palakkad and Coimbatore are dense |
| Elevation tiles | about +170 / +5 MB | |
| Buildings | likely +90k to +130k | My guess |
| Stations | +12 (+1 for Palakkad Town) | |
| SRTM | N10E076, N11E076 | Already in the Kozhikode list. Add N10E077 and N11E077 if the horizon should show the Anamalai and Nilgiri side east of 77°E |
| BBOX | Kozhikode's widened box (2.4) already reaches 11.35°N and 77.60°E | No extra widening |
| Game coordinates | PGT about X +38 km, Z −90 km. CBE about X +72 km, Z −114 km | Inside the current `x_max` (130 km) |

### 3.14 Order of work for this part

This is merged into the combined order in Part 5.

1. With the Kozhikode data on the PC, run `plan` for SRR→CBE and look at what it picks through the ghat.
2. Map both alignments and the station meeting points.
3. Settle the SRR triangle geometry (B cabin, the chord, the single legs) against OSM.
4. Then: build the lines and junctions in the layout, PGT yard and the Pollachi portal, the CBE (or PTJ) portal, time-of-day speed zones, and Tamil Nadu scenery.

---

## Part 4. The inland line: Ernakulam – Kottayam – Kayamkulam

Added 29 November 2026 after the follow-up "also need to cover the route via Kottayam". Real railway first (4.1–4.8), then the game (4.9–4.14).

### 4.1 The game never goes through Kottayam (confirmed)

The current Kerala Coast route uses the **coastal line via Alappuzha** between Ernakulam and Kayamkulam. I read this from the repo at R68:

- `tools/maps/kerala_route.py` `plan()` anchors: `'ERN','ERS','TNU','KUMM','AROR','EZP','TUVR','SRTL','ALLP','AMPA','HAD','KYJ',…`. There is no Kottayam-line station in the list.
- `sim/timetables/kerala_network.gd` stopping patterns all call at Alappuzha: `MAIL` (`ERS, SRTL, ALLP, AMPA, HAD, KYJ…`), `SUPERFAST` (`ERS, ALLP, KYJ…`) and `VB` (`ERS, ALLP, QLN…`).
- In `operations.json`, KYJ has 5 operating roads with `register_km` 100.34. India Rail Info's coastal timetable gives 100.5 km. The station's mapped cross-section may already include the Kottayam-line platform roads, but there is no Kottayam-line track beyond the throat.

So every train in the game, including Vande Bharat, superfasts and the Chennai and Bengaluru families, runs over the coastal line. In reality **most long-distance trains use the Kottayam line**. India Rail Info counts 136 halting trains at Kottayam, 140 at Chengannur and 132 at Tiruvalla, against **56 at Alappuzha**. The Kottayam line is fully double. The coastal line is still single from Ernakulam to Ambalappuzha, and Alappuzha's India Rail Info entry reads "Construction - Electric-Line Doubling". The game's busy coastal day is therefore much busier than the real coast line, because it carries the Kottayam line's traffic too.

### 4.2 Route and length

| Leg | Via Kottayam | Via Alappuzha (in the game) | Source |
| --- | ---: | ---: | --- |
| ERS – KYJ | **114.8 km** | 100.5 km | India Rail Info, 66303 Kollam–Ernakulam MEMU via Kottayam (all stations, updated 3 January) and 66309 via Alappuzha |
| ERS – QLN | 155.7 km | 141.4 km | same |
| ERN – TRTR (via C and D cabins, skipping ERS) | 9.9 km (ERS – TRTR is 9.7 km) | – | India Rail Info, 12626 Kerala Express (all stations) |

- The Kottayam route is **14.3 km longer**. India Rail Info's 66303 page notes the shortest ERS–QLN route is "14 km (9%) shorter". Reports call it the "115-km Ernakulam–Kottayam–Kayamkulam section" (Onmanorama 2022) or "the 114-km Kayamkulam Junction–Ernakulam section" (inkl).
- **History:**
  - The metre-gauge line opened from Ernakulam to Kottayam in 1956 and reached Kollam on 6 January 1958 (Wikipedia, Kottayam station and line articles). An IRFCA photo caption dates the inaugural run to 17 October 1956, and the station article says it was inaugurated in October 1956.
  - The IRFCA caption says it was converted to broad gauge in 1975 and electrified in 2006. That is a search summary only. The line article confirms "fully electrified" but gives no date.
  - Doubling was sanctioned in 2001. The last piece, **Ettumanur–Chingavanam (16.7 km), was commissioned on 29 May 2022**. Kayamkulam–Kollam was doubled in 1996.
  - Dated stages I could pin down: Tiruvalla–Chengannur (9.6 km) was dedicated in September 2016 (Deccan Chronicle, search summary). Piravom Road–Kuruppanthara (12–13 km) opened later than planned (date not found).

### 4.3 Stations in order (Ernakulam to Kayamkulam)

"km from ERS" is worked out from India Rail Info's 66303 all-stations timetable (QLN 0 to ERS 155.7, so km from ERS = 155.7 − listed km). Type, category, platforms, halting trains and elevation come from each station's India Rail Info page. All are "Double Electric-Line".

| # | Code | Station | km from ERS | IRI type / category | Platforms | Halting trains | Elev. | Notes |
|---|---|---|---:|---|---:|---:|---:|---|
| 0 | ERS | Ernakulam Junction | 0.0 | Junction, NSG-2 | 6 | 58 (44 originating) | 1 m | Already in the game |
| – | DLS-ERS | Ernakulam Diesel Loco Shed | 0.5 | Shed | 0 | 0 | | On the Kottayam leg |
| – | ERSD | **Ernakulam D Cabin** | 2.5 | Cabin | 0 | 0 | | Junction with the chord from C cabin (4.4) |
| 1 | TRTR | Thrippunithura | 9.7 | Regular, NSG-4 | 2 | 33 | | |
| 2 | KFE | Chottanikkara Road (Kurikad) | 13.6 | Regular, HG-2 | 2 | 7 | | Halt |
| 3 | MNTT | Mulanturutti | 17.3 | Regular, NSG-6 | 2 | 19 | | |
| 4 | KPTM | Kanjiramittam | 22.3 | Regular, HG-2 | 2 | 8 | | Halt. Proposed link to Aroor (4.7) |
| 5 | PVRD | Piravom Road | 28.7 | Regular, NSG-5 | 3 | 30 | 16 m | |
| 6 | VARD | Vaikom Road | 34.8 | Regular, NSG-6 | 3 | 21 | | |
| 7 | KDTY | Kaduturutti Halt | 38.3 | Regular, HG-3 | 2 | 7 | | Halt |
| 8 | KRPP | Kuruppanthara | 41.5 | Regular, NSG-6 | 2 | 17 | | |
| 9 | ETM | Ettumanur | 49.3 | Regular, NSG-5 | 3 | 21 | | Wikipedia: 4 platforms |
| 10 | KFQ | Kumaranallur | 56.4 | Regular, HG-3 | 2 | 7 | | Halt |
| 11 | KTYM | Kottayam | 59.7 | Regular, NSG-3 | 6 | 136 | 4 m | 2 through and 4 terminal platforms (1A for MEMUs up to 13 cars) |
| 12 | CGV | Chingavanam | 68.0 | Regular, NSG-6 | 3 | 9 | | |
| 13 | CGY | Changanassery | 77.5 | Regular, NSG-4 | 3 | 109 | | |
| 14 | TRVL | Tiruvalla | 85.5 | Regular, NSG-3 | 4 | 132 | | |
| 15 | CNGR | Chengannur | 94.7 | Regular, NSG-3 | 3 | 140 | 9 m | Main Sabarimala railhead |
| 16 | CYN | Cheriyanad | 100.9 | Regular, HG-2 | 2 | 17 | | Halt |
| 17 | MVLK | Mavelikara | 107.1 | Regular, NSG-5 | 3 | 111 | | |
| 18 | KYJ | Kayamkulam Junction | 114.8 | Junction, NSG-3 | 5 | 176 | 9 m | Already in the game |

There are **17 new stations**, none of them closed. Wikipedia's 25-station list for the whole Ernakulam Town–Kollam line matches India Rail Info's codes and order. Elevations are sparse on India Rail Info. The line is low: 1–16 m at the stations, with laterite hills between Ettumanur and Changanassery around Kottayam (4.6).

### 4.4 The Ernakulam end: where the Kottayam line leaves

From India Rail Info's all-station timetables:

| Train | Path, km |
| --- | --- |
| 66303 MEMU (to ERS) | … TRTR 146.0 → **ERSD 153.2** → **DLS-ERS 155.2** → **ERS 155.7** |
| 66309 MEMU (coastal, from ERS) | ERS 0.0 → TNU 4.5 → KUMM 7.7 … No cabin listed |
| 12626 Kerala Express (from Thrissur) | ERN 71.5 → **ERSC 72.5** → **ERSD 74.2** → TRTR 81.4. **Does not enter ERS** |

What this shows:

- **There's a triangle around Ernakulam Junction.**
  - Ernakulam Town (ERN) → **C Cabin** (ERSC, 1.0 km south of ERN) → ERS is the main line into the junction.
  - C Cabin → **D Cabin** (ERSD), 1.7 km, is a chord that bypasses ERS.
  - ERS → past the diesel shed → D Cabin, 2.5 km, is the Kottayam leg out of ERS's south end.
  - From D Cabin the Kottayam line runs east, 7.2 km to Tripunithura.
- **Trains from the north to Kottayam can skip ERS** and call at Ernakulam Town instead, as the Kerala Express does. In May 2026, during track renewal in the ERS yard, several coastal trains were sent "via Kottayam between Ernakulam Town and Kayamkulam Junction" with extra stops at Ernakulam Town, Kottayam, Changanassery, Tiruvalla and Chengannur (Onmanorama, 9 May 2026). That is the chord in use.
- **The coastal and Kottayam lines separate at ERS's south throat.** The coastal MEMU lists no cabin between ERS and Tirunettur. The Kottayam MEMU passes the diesel shed 0.5 km out. So the split is at or just beyond the platform ends. Wikipedia's Ernakulam Junction article describes the station's lines as north (to Thrissur), south (coastal), south-west (Harbour line) and east (Kottayam).

**Correction to Part 1:** table 1.5 lists "Ernakulam Jn / C Cabin" for the Harbour Terminus line "south of ERS". C Cabin is actually about 1 km south of Ernakulam Town, between ERN and ERS, where the chord to D Cabin leaves. The Harbour line leaves from ERS's south-west side. The 1.2 table placing ERSC between ERS and ERN is right.

**My inference:** the chord from C cabin to D cabin is double, since India Rail Info lists both cabins as "Double Electric-Line". Check against OSM.

### 4.5 The Kayamkulam end: where it rejoins

- Kayamkulam is "at the junction of three lines": the coastal line from the north-west, the Kottayam line from the north-east, and the line to Kollam southward (Wikipedia, Kayamkulam Junction).
- **No reversal for either line.** Both arrive from the north and continue south to Kollam. A train can switch between them only by reversing in KYJ.
- Wikipedia gives **5 platforms and 6 tracks**:
  - PF1 for trains via the coastal line and PF2 for trains via Kottayam in one direction.
  - PF3 and PF4 for the same two lines in the other direction.
  - PF5 for trains starting at Kayamkulam.
  - A sixth goods track.

  The article's wording is muddled, so treat the platform allocation as indicative.
- India Rail Info lists no cabin at KYJ on either line. The junction is in the station throat.
- In the game, KYJ already has 5 roads in `operations.json` from the OSM cross-section, with "throat geometry reconstructed". The north throat would need rebuilding as a real double junction.

### 4.6 Track, electrification, speed, signalling and structures

| Item | What I found | Source |
| --- | --- | --- |
| Tracks | Double throughout since 29 May 2022 | Wikipedia; Onmanorama 30 May 2022 |
| Electrification | 25 kV AC, whole line. Date given as 2006 in an IRFCA caption (search summary) | Wikipedia; IRFCA |
| Line speed | Operating speed 110 km/h (Wikipedia infobox). The new Chingavanam–Ettumanur track was built for 110 km/h, with an expected first operating limit of 90 km/h (2022). A 2022 study covered 130–160 km/h on both the Kottayam and Alappuzha routes. Nothing found confirming 130 on the Kottayam line | Wikipedia; search summaries; Onmanorama 2022 |
| For comparison, the coastal line | Raised to 110 km/h in April 2024, but with **13 speed-restricted spots**. Trains can hold 110 only on 15–20 km of the 100 km | Onmanorama, 7 April 2024 |
| Signalling | No source found | |
| **Kottayam tunnels** | Two tunnels, **84 m and 67 m, built 1957**, between Kottayam and Chingavanam (Wikipedia list of rail tunnels in Kerala, search summary). E. Sreedharan worked on them, and six workers died in a wall collapse. **Since 2022 they're used only as shunting lines.** Passenger trains run on a new double line in a rock cutting beside them | Wikipedia line article; search summaries |
| Kottayam cutting | About 700 m of rock cutting (inkl). Wikipedia describes the new double track as cut "about one kilometre" beside the tunnels, with road overbridges over it (KK Road ROB complete; ROBs at the station and at Pakkil under construction at the time) | inkl, rock cutting; Wikipedia |
| Bridges | The doubling added four major bridges (three Kottayam–Ettumanur, one Ettumanur–Chingavanam) and six viaducts on Ettumanur–Kottayam–Chingavanam. An MP's petition names the **Meenachil and Kodoor** bridges at Kottayam. No dimensions found | inkl; search summary |
| Other rivers | From geography, not checked: the Muvattupuzha (around Piravom Road and Vaikom Road), the Manimala and Pamba (Changanassery–Tiruvalla–Chengannur), and the Achankovil (Chengannur–Mavelikara). OSM bridge spans will confirm | |
| Level crossings | No count found | |

### 4.7 Works and proposals

- **Kottayam platform 1.** At the May 2022 opening, the link from platform 1 to the new main line wasn't finished, so platforms 2–5 handled traffic (Onmanorama). The station is also getting a second entrance (Wikipedia). I didn't find whether the link has since been done.
- **Aroor – Kanjiramittam link** (proposed). It would connect the coastal and Kottayam lines south of Kochi for a circular suburban service and to decongest Ernakulam yard (Wikipedia, coastal line). No length, cost or approval found.
- **Coastal doubling.** Ernakulam–Kumbalam (7.71 km) started in 2025. Kumbalam–Thuravoor had land acquisition in its final stage in September 2024. Thuravoor–Ambalappuzha (50 km) had no approval as of then (Wikipedia). This is on the existing map: the game's ERS–TNU single line stays correct until the Kumbalam doubling opens.
- **Chengannur – Pamba** (Sabarimala) line was awaiting approval in September 2024. It would have 22 bridges and 20 tunnels (Onmanorama, search summary). It would make Chengannur a junction, but it's not built.

### 4.8 Terrain and scenery

From the sources:

- Kottayam's tunnels and cutting.
- Chengannur, Tiruvalla and Kottayam are the Sabarimala railheads (Wikipedia). This means seasonal pilgrim crowds, from November to January.

From general knowledge (leads, not checked one by one):

- **Tripunithura to Piravom Road:** Kochi suburbs, then paddy and coconut.
- **Vaikom Road to Kaduthuruthy:** low wetland country on the east side of Vembanad Lake. The lake itself is several km west of the line.
- **Kuruppanthara to Changanassery:** the midland laterite hills, with rubber plantations, churches and the Meenachil river around Kottayam town.
- **Tiruvalla to Chengannur:** the Pamba and Manimala river country and the edge of Kuttanad's paddy.
- **Mavelikara to Kayamkulam:** back down to the coastal plain.

This is visibly different from the coastal line's backwaters and sea, and it adds inland hills. The horizon sees the Western Ghats about 30–40 km east.

### 4.9 What adding it means in the game: a parallel loop

- **Two junctions in the middle of the route.**
  - **ERS south throat:** the coastal line and the Kottayam leg separate.
  - **KYJ north throat:** they rejoin.
  - Plus **D Cabin** on the Kottayam leg, where the C-cabin chord joins, if the chord is modelled.
- **A second path between the same two stations.** ERS→KYJ is 100.5 km on the coast or 114.8 km inland. Each service must have its route fixed. Today a service is a list of station calls on one chainage axis. With the loop, a service's path must also say which line it uses between ERS and KYJ.
- **Chainage on the loop.** The same "lines" idea as 3.10: the Kottayam line is its own linear axis, chainage 0 at the ERS split and 114.8 km at KYJ, joining the coastal main line at two junction nodes. The coastal main line keeps its chainage, so `WORKS`, `structures.json`, sections and km posts on the coast don't move. This is the one extension that needs **no rebasing** of the existing chainage.
- **The C-cabin chord only matters once Ernakulam Town is on the map.**
  - With the Kozhikode extension (Part 2), ERN and C Cabin become real, and the chord lets north–Kottayam trains skip ERS, as the Kerala Express does.
  - Without it, the north portal is at ERS. Kottayam-line trains from the north would then run through ERS. Alternatively, add a second north portal entering at D Cabin, the same idea as the B-cabin chord portal in Part 2.
- **Dispatching.** All double line, so no new single-line crossing logic. But a dispatcher that sees two routes could start rerouting. Recommend fixed routes per service, with authored diversions only (as in the real May 2026 diversion). Prepared timetables are tied to the track graph, so they regenerate anyway.

### 4.10 Which trains use which line

Based on the halting counts and the services Wikipedia lists for the Kottayam line:

- **Via Kottayam:** most long-distance and northern trains. Wikipedia lists the Thiruvananthapuram–Kasaragod Vande Bharat, the Kerala, Vivek, Himsagar, Kanyakumari–Pune, Amritha, Palaruvi, Malabar, Parasuram, Rajya Rani, Venad, Kochuveli Garib Rath and Humsafar services, the Thiruvananthapuram–Kannur Jan Shatabdi and others. Also Kottayam-route MEMUs and passengers such as 66303.
- **Via Alappuzha:** fewer trains. These include Alappuzha-starting trains, coastal MEMUs like 66309, and some long-distance trains. The May 2026 diversion list names the Maveli Express, the Chennai–Thiruvananthapuram AC Superfast and the Kochuveli–Mangaluru Antyodaya. I didn't check which Vande Bharat or Jan Shatabdi variants use the coastal line.
- **The game today** has no such split. Re-authoring would move most `NORTH` long-distance families and many `SUPERFAST` and `VB` services to the Kottayam line. That **thins out the coastal single line**, which is the core of the current Coastal Overtakes day. Decide whether the coast keeps its invented density or becomes realistic (decision 9 in Part 5).

### 4.11 What changes in data and code

| Area | Change |
| --- | --- |
| OSM extract | **No change.** The current `BBOX (76.15, 8.10, 77.60, 10.05)` already contains the whole Kottayam line, and the 6 October 2026 PBF covers it |
| SRTM | **No new tiles.** N09E076 covers Ernakulam–Kayamkulam inland (Kottayam is about 76.52°E 9.59°N) |
| `plan()` | A second anchor list (ERS, TRTR, PVRD, ETM, KTYM, CGY, TRVL, CNGR, MVLK, KYJ) producing a second alignment, with service tracks penalised as now. The Kottayam tunnels are now shunting lines and the passenger route uses the cutting, so check the Dijkstra doesn't take the tunnel roads |
| terrain / sections / features / tiles | Run per line. The scenery bands of the two lines don't overlap except near ERS and KYJ (the lines are 10–20 km apart) |
| Station register | 17 new rows from 4.3 |
| `operations` | ERS's south throat and KYJ's north throat rebuilt as real junctions |
| Structures | The **first tunnels in the game**: Kottayam's two 1957 tunnels as shunting lines beside a deep rock cutting with ROBs. `extract_tunnels.py` exists. The Meenachil and Kodoor bridges and others from OSM spans |
| Layout | Lines and junctions (3.10). Depot leads at Kottayam, which has terminal platforms and starts trains |
| Timetable | Split families by line (4.10). Re-author the day |

### 4.12 Size and cost

These are estimates scaled from the current route.

| Item | Added (estimate) | Note |
| --- | ---: | --- |
| Running line | about 112 km of new track (the first 0.5–2.5 km near ERS and the KYJ throat overlap the existing corridor) | |
| Alignment samples | about +23,000 | Own `route` file or a second alignment block |
| Scenery tiles | about +1,600 to +1,800 / +65–75 MB | A new band. Kottayam, Changanassery, Tiruvalla and Chengannur are dense towns |
| Elevation tiles | about +100 to +150 / +4 MB | Partly already covered by the existing 11 km elevation band near ERS and KYJ |
| Buildings | likely +120k to +160k | My guess |
| Stations | +17 | |
| Prepared timetables | regenerate | As for any track change |

It's the cheapest of the three extensions in data terms. No new downloads are needed, and the existing chainage doesn't move. In code it's the same "lines and junctions" work as Shoranur.

### 4.13 Decisions specific to the Kottayam loop

These are merged into Part 5.

- Model the C-cabin chord now (only possible with Ernakulam Town on the map) or later.
- Show Kottayam's tunnels as working shunting lines, or as scenery only.
- Real traffic split between the lines, or keep the coastal line artificially busy for gameplay.
- Real line speeds (110 on both, with the coastal line's 13 restrictions) or the game's 130/110.

### 4.14 Order of work for this part

This is merged into Part 5. In short:

1. Lines and junctions in the layout.
2. `plan` for the Kottayam alignment.
3. The per-line pipeline.
4. The 17-station register.
5. The ERS south and KYJ north junctions.
6. Tunnels, cutting and bridges.
7. Timetable split.
8. Regenerate prepared data.
9. Playtest ERS–KTYM–KYJ.

---

## Part 5. All three together: decisions and order of work

This part covers Kozhikode (Parts 1–2), Palakkad–Coimbatore (Part 3) and the Kottayam loop (Part 4). It supersedes 2.7 and 2.8 where they differ. Those two sections are kept for the Kozhikode-only detail.

### 5.1 The combined picture

```
                         Kozhikode (CLT)  [north portal]
                               |
                 Nilambur ---- Shoranur (SRR) ==== Palakkad (PGT) ---- Pollachi [portal]
                  [portal]     |  \__ B-cabin chord __/  |
                               |                      Walayar ghat (two single lines)
                            Thrissur                     |
                               |                   Coimbatore (CBE) [east portal]
                     Ernakulam Town (ERN)
                        C cabin  \__ chord __
                               |             \
                        Ernakulam Jn (ERS) -- D cabin -- Kottayam line --+
                               |                                         |
                        coastal line via Alappuzha (in the game today)   |
                               |                                         |
                        Kayamkulam Jn (KYJ) ----------------------------+
                               |
                      Kollam - Thiruvananthapuram - Nagercoil (in the game today)
```

| | Now | + Kozhikode | + Palakkad–CBE | + Kottayam | All three |
| --- | ---: | ---: | ---: | ---: | ---: |
| Running line | 278 km | +193 km | +100 km (+25 km second ghat line) | +112 km | about 705 km (×2.5) |
| Stations | 56 | +34 | +12 (+1) | +17 | about 120 |
| Scenery tiles | 4,305 / 178 MB | +3,000 / +125–160 MB | +1,500–1,800 / +65–80 MB | +1,600–1,800 / +65–75 MB | about 10,500–11,000 / 435–495 MB |
| Buildings | 337k | +250–400k | +90–130k | +120–160k | roughly 0.8–1.0 million |
| New SRTM tiles | – | N10E075, N10E076, N11E075, N11E076 | none extra (N10E077 and N11E077 optional for horizon) | none | 4–6 |
| BBOX change | – | north to 11.35°N, west to 75.70°E | covered by Kozhikode's | none | |
| Existing chainage moves? | – | yes if rebased (option A) | no | **no** | depends on 5.2 decision 3 |
| Prepared timetables | about 3.5 GB | regenerate | regenerate | regenerate | likely 2–3× after re-authoring (my guess) |

Scenery, building and prepared-data figures are my estimates, scaled from the current route.

The key point: **all three extensions need the same new thing**. The layout has to know more than one line, with junctions in the middle, a service path that says which line it takes, and portals at the ends of lines rather than only at the two ends of the map. Do that once, then each extension is mostly data.

### 5.2 Decisions

1. **What to build, and in what order.**
   - I'd start with the **Kottayam loop**. It needs no downloads (inside the current box and SRTM tiles), doesn't move the existing chainage, and is the cleanest first user of the "lines and junctions" change. It also fixes the biggest realism gap on the current map.
   - Then **Ernakulam–Shoranur** (Kozhikode phase 1), then the **Shoranur junction with Kozhikode and Palakkad–Coimbatore**.
   - If the north matters more to you, Kozhikode first still works. It just means building the lines change on top of a bigger rebuild.
2. **Track model.** Either generalise to a small set of linear lines joined at junction nodes (recommended), or keep one main line and fake everything else with portals (Part 2's original plan). A full arbitrary track graph is more than any of this needs.
3. **Chainage.**
   - With lines, each line has its own axis.
   - For Kozhikode, there's now a third option besides 2.7's A (rebase to CLT) and B (negative chainage). **Option C:** make Ernakulam–Kozhikode its own line starting at ERS, so the coast keeps today's chainage.
   - I'd pick C. Saves and timetables break anyway, but `WORKS`, structures and km posts on the existing route stay put.
4. **The Walayar ghat.** Model the two single lines on their real alignments, up to 2.5 km apart (recommended, since everything else follows OSM), or as an ordinary double line, which is simpler but wrong where they separate.
5. **Elephant speed limits.** Model the time-of-day limits (45 km/h at night, 65 km/h by day, lower for goods), or ignore them.
6. **The Shoranur triangle.** Show the single legs as they are now (the real bottleneck), or the planned doubled state.
7. **Line speeds.** Real, or the game's 130/110. The real limits are:
   - Ernakulam–Shoranur: 80–90 km/h.
   - Shoranur–Kozhikode and Shoranur–Podanur: 110 km/h, 130 targeted.
   - Kottayam line: 110 km/h.
   - Coastal line: 110 km/h with 13 restrictions.
8. **Map ends.** CLT north. CBE or PTJ east. Portals for Pollachi (at PGT), Nilambur (at SRR), and optionally Guruvayur (at Punkunnam). Whether to model the C-cabin chord at Ernakulam.
9. **Traffic.** Realistic routing (most long-distance trains via Kottayam, Chennai and Bengaluru trains via the Palakkad Gap, the B-cabin chord), or keep the coast artificially busy for gameplay. Real routing thins the coastal single line, which is the heart of today's Coastal Overtakes day. One way to keep that day: keep it as a "diversion day" scenario, like the real May 2026 diversions.
10. **Extend in place or ship a new route id.** As in 2.7.6, but the case for a new id is stronger now. The map would be 2.5× the size, and the current route and its shipped day could stay playable.
11. **OSM snapshot.** Keep 6 October 2026 for consistency, or take a fresh extract (2.7.7).
12. **Closed and odd stations.**
    - Show or leave out the closed ones: Kodumunda, Perassannur, Palappuram, and the abandoned Bharathapuzha and Chullimada.
    - Kottekad has no platforms.
    - The "Cochin Airport" listing has no trains.
13. **Works in progress.** Which to show:
    - the third line and new Bharathapuzha bridge;
    - Shoranur triangle doubling;
    - coastal doubling Ernakulam–Kumbalam (started 2025, on the existing map);
    - Kottayam's platform 1 link.
14. **Signalling.** Keep 1 km automatic blocks everywhere as a game design (2.7.5), and decide how one-way ghat lines are signalled.

### 5.3 Order of work

1. **Clean up first** (2.8.1): the deck beside the down line, the stray wire run in R68, the walking-harness failures and `check_scenery_playable`.
2. **Decide** 5.2 points 1–4 and 10 at least.
3. **Lines and junctions in the layout, with no new track yet.**
   - Turn `kerala_coast.gd`'s single main line into "line 0".
   - Add junction nodes, per-line sections, blocks and curve zones, and portals at line ends.
   - Add a per-service line path in the timetable model.
   - Move `WORKS` into data keyed by line and chainage, with optional times and train categories (needed for the elephant limits later).
   - The existing route should behave exactly as before. The tests and the Coastal Overtakes audits prove it.
4. **Kottayam loop** (all data already on the PC).
   - `plan` the second alignment.
   - Per-line terrain, sections, features and tiles.
   - The 17-station register.
   - ERS south and KYJ north junctions.
   - Kottayam tunnels and cutting, bridges.
   - Kottayam depot leads.
   - Split the timetable families by line, re-run the day audits, and regenerate prepared data once.
   - Playtest. This is a shippable milestone.
5. **Northern data on the PC.**
   - SRTM N10E075, N10E076, N11E075, N11E076 (plus N10E077 and N11E077 for the horizon if wanted).
   - Widen `BBOX` and extract, with level crossings.
   - `plan` ERS→SRR→CLT and SRR→CBE, and look at Shoranur and the ghat.
   - Settle the SRR triangle (B cabin, the chord, single legs) and the ghat line directions against OSM.
6. **Ernakulam–Shoranur** (Kozhikode phase 1) as its own line from ERS, with ERN and C Cabin. Add the C–D chord for Kottayam-line trains from the north. Temporary portals at Shoranur.
7. **Shoranur junction.** The SRR yard (7 platforms, 14 tracks), the B-cabin chord with its single legs, and the Nilambur portal.
8. **Shoranur–Kozhikode** (Kozhikode phase 2), with the CLT north portal.
9. **Shoranur–Coimbatore.**
   - PGT yard with the Pollachi portal and reversal.
   - The two one-way ghat lines.
   - Elephant time-of-day zones.
   - The CBE (or PTJ) east portal.
   - Tamil Nadu station styles.
10. **Scenery and structures across all of it.**
    - Bridges: Bharathapuzha, Periyar, Chaliyar, Kadalundi, Meenachil and others.
    - Authored frontages: Kottayam, Chengannur, Thrissur, Shoranur, Palakkad, Coimbatore, Kozhikode.
    - Level-crossing gates.
    - The Western Ghats horizon on both sides of the Gap.
11. **Performance pass.** F10 runs at Thrissur, Aluva, Kottayam, Palakkad, Coimbatore and Kozhikode against TUVR. Streaming at Shoranur and on the ghat, where the scenery band is widest.
12. **Timetable.** Re-author the whole network once: Kottayam/Alappuzha split, Gap trains via the chord or SRR, Konkan trains via CLT, locals on every line. Then full-day and delayed audits, then regenerate the prepared timetables, snapshots and service starts. Regenerate the multi-GB prepared data only at shipped milestones (after step 4, and at the end), not after every step.
13. **Playtest** line by line: Kottayam loop, Ernakulam–Thrissur, Thrissur–Shoranur, Shoranur–Kozhikode, Shoranur–Coimbatore.

---

## Sources

### Read in full (page opened)

- India Rail Info, 66320 Ernakulam Jn – Shoranur MEMU, full timetable (km, codes, elevations; updated 3 Jan): https://indiarailinfo.com/train/timetable/all/31632/52/44
- India Rail Info, 56602 Shoranur – Kozhikode Passenger, full timetable (updated 2 Jan): https://indiarailinfo.com/train/timetable/all/5096/44/1242
- India Rail Info, 16305 Ernakulam – Kannur Intercity, full timetable (updated 2 Jan): https://indiarailinfo.com/train/timetable/all/739/52/1242
- India Rail Info station pages (type, category, track, platforms, halting trains, elevation), e.g. https://indiarailinfo.com/station/map/cochin-airport-ciat/13252. The others were reached from the two timetables above.
- India Rail Info news, "3rd railway line in Kerala: Foundation stone laid for new bridge across Bharathapuzha": https://indiarailinfo.com/news/post/3rd-railway-line-in-kerala-foundation-stone-laid-for-new-bridge-across-bharathapuzha-news/568958
- Indian Railways, Thiruvananthapuram Division system map 2024 (PDF; read as text, so some labels are illegible): https://indianrailways.gov.in/railwayboard/uploads/directorate/civil_engg/SystemMaps/2024/SR%20TVC%20Divn%20Map%202024.pdf
- Wikipedia, Shoranur–Mangalore section: https://en.wikipedia.org/wiki/Shoranur%E2%80%93Mangalore_section
- Wikipedia, Shoranur–Cochin Harbour section: https://en.wikipedia.org/wiki/Shoranur%E2%80%93Cochin_Harbour_section
- Wikipedia, Shoranur Junction railway station: https://en.wikipedia.org/wiki/Shoranur_Junction_railway_station
- Wikipedia, Kadalundi train derailment: https://en.wikipedia.org/wiki/Kadalundi_train_derailment
- Wikipedia, Mulankunnathukavu railway station: https://en.wikipedia.org/wiki/Mulankunnathukavu_railway_station
- Onmanorama, 24 May 2025, Chirakkal and Vellarakkad stations to close (lists 13 closed Palakkad-division stations): https://www.onmanorama.com/news/kerala/2025/05/24/chirakkal-vellarakkad-stations-closed.html
- Onmanorama, 1 Dec 2022, Railway study to increase speed of trains in Kerala: https://www.onmanorama.com/news/kerala/2022/12/01/railway-study-launched-to-increase-speed-of-trains-in-kerala.html
- Onmanorama, 18 Sep 2023, Sabari Express to bypass Shoranur: https://www.onmanorama.com/travel/travel-news/2023/09/18/sabari-express-shoranur-station-no-stop-january-2024.html
- Construction World, 12 Sep 2024, Ernakulam-Shoranur corridor to receive Kavach: https://www.constructionworld.in/transport-infrastructure/metro-rail-and-railways-infrastructure/ernakulam-shoranur-rail-corridor-to-receive-kavach-in-three-years/62297
- Kerala Rail News, 30 Mar 2019, Five trains to bypass Shoranur Jn: https://keralarailnews.com/677/five-trains-to-bypass-shoranur-jn-additional-stops-at-wadakancheri-ottapalam
- Platform7 (railway blog), 2009, Bharathapuzha and the Railways: http://www.platform7.in/2009/07/bharathapuzha-and-railways.html

### Seen only as search summaries (pages not opened, so weaker)

- Southern Railway release on speed raising (wouldn't open): https://sr.indianrailways.gov.in/view_detail.jsp?lang=0&dcd=13072&id=0,4,268
- Wikipedia, Cochin Bridge (Palakkad), 15 spans: https://en.wikipedia.org/wiki/Cochin_Bridge_(Palakkad,_India)
- Markazhi, Cochin Bridge at Shoranur, 322.5 m / 15 spans (PWD): https://www.markazhi.com/cochin-bridge-at-shoranur
- Wikimapia, Feroke Railway Bridge (new bridge 2002): http://wikimapia.org/13513067/Feroke-Railway-Bridge
- Lok Sabha answer (2003), level crossings Kuttippuram–Feroke: https://eparlib.sansad.in/bitstream/123456789/459764/1/72193.pdf
- Sliding booms at Kozhikode level crossings: https://www.inkl.com/news/sliding-booms-installed-at-three-level-crossings-in-kozhikode
- erail.in route listing SRR–FK (still lists Kodumunda and Perassannur): https://erail.in/route-details/SRR-FK
- EaseMyTrip Ernakulam–Kozhikode distance (191 km): https://www.easemytrip.com/railways/ernakulam-to-kozhikkode-train-distance
- ConfirmTkt Ernakulam–Kozhikode (193 km): https://www.confirmtkt.com/trains/ernakulam-to-kozhikode-train-tickets

### Repository (read)

- `docs/kerala-coast.md`, `docs/progress.md` (entries of 28–29 Nov), `docs/r63`–`r68-release-notes.md`, `docs/distant-hills.md`, `docs/map-corrections.md`, `docs/overtakes-day.md`
- `tools/maps/kerala_route.py`, `tools/maps/railway_structures.py`
- `sim/layouts/kerala_coast.gd`, `sim/boundary_services.gd`, `sim/timetables/kerala_network.gd`
- `data/routes/kerala_coast/README.md`, `sources.json`, `route.json`, `operations.json`, `structures.json`

### Added for Parts 3 and 4: read in full (page opened)

- India Rail Info, 56604 Shoranur – Coimbatore passenger, full timetable (km, codes, elevations; updated 2 Jan): https://indiarailinfo.com/train/timetable/all/2690/44/41
- India Rail Info, 66605 Coimbatore – Palakkad Town MEMU, timetable (updated 2 Jan): https://indiarailinfo.com/train/timetable/7060
- India Rail Info, 66303 Kollam – Ernakulam Jn MEMU via Kottayam, full timetable (updated 3 Jan): https://indiarailinfo.com/train/timetable/all/17142/58/52
- India Rail Info, 66309 Ernakulam Jn – Kollam MEMU via Alappuzha, full timetable: https://indiarailinfo.com/train/timetable/all/22125/52/58
- India Rail Info, 12626 Kerala Express, full timetable (Ernakulam Town – C Cabin – D Cabin – Tripunithura): https://indiarailinfo.com/train/timetable/all/936/46/575
- India Rail Info station pages, e.g. https://indiarailinfo.com/station/map/palakkad-junction-palghat-pgt/42, https://indiarailinfo.com/station/map/ernakulam-d-cabin-ersd/10078, https://indiarailinfo.com/station/map/kottayam-ktym/575, https://indiarailinfo.com/station/map/alappuzha-allp/54. The others were reached from the timetables above.
- National Green Tribunal, joint committee report on elephant deaths, Palakkad–Podanur line (data to 1 Sept 2021): https://www.greentribunal.gov.in/sites/default/files/news_updates/15720_3.pdf
- Wikipedia, Jolarpettai–Shoranur line: https://en.wikipedia.org/wiki/Jolarpettai%E2%80%93Shoranur_line
- Wikipedia, Palakkad–Pollachi line: https://en.wikipedia.org/wiki/Palakkad%E2%80%93Pollachi_line
- Onmanorama, 26 Jul 2025, Lakkidi level crossing and railway overbridge: https://www.onmanorama.com/news/kerala/2025/07/26/mp-lakkidi-build-railway-overbridge.amp.html
- The Hindu via inkl, Bottlenecks from Shoranur holding up trains: https://inkl.com/news/bottlenecks-from-shoranur-holding-up-trains
- Kerala Kaumudi, Aug 2024, Shoranur triangle single line and doubling contract: https://keralakaumudi.com/web-news/en/2024/08/NMAN0520312/1.html
- inkl, DPR for 3rd and 4th tracks in the Ernakulam–Shoranur corridor: https://inkl.com/news/dpr-for-3rd-and-4th-rail-tracks-in-ernakulam-shoranur-corridor-to-be-finalised-in-november
- Wikipedia, Ernakulam–Kollam line (via Kottayam and Kayamkulam): https://en.wikipedia.org/wiki/Ernakulam%E2%80%93Kollam_line_(via_Kottayam_and_Kayamkulam)
- Wikipedia, Ernakulam–Kayamkulam coastal line: https://en.wikipedia.org/wiki/Ernakulam%E2%80%93Kayamkulam_coastal_line
- Wikipedia, Ernakulam Junction railway station: https://en.wikipedia.org/wiki/Ernakulam_Junction_railway_station
- Wikipedia, Kayamkulam Junction railway station: https://en.wikipedia.org/wiki/Kayamkulam_Junction_railway_station
- Wikipedia, Kottayam railway station: https://en.wikipedia.org/wiki/Kottayam_railway_station
- Onmanorama, 30 May 2022, Chingavanam–Ettumanoor second line opens: https://onmanorama.com/news/kerala/2022/05/30/chingavanam-ettumanoor-second-line-opens-kottayam-rail-doubling-complete.html
- Onmanorama, 7 Apr 2024, Kayamkulam–Ernakulam (via Alappuzha) speed raised to 110: https://onmanorama.com/travel/travel-news/2024/04/07/kayamkulam-ernakulam-indian-railways-train-speed-increased.html
- Onmanorama, 9 May 2026, trains through Ernakulam Junction diverted via Kottayam: https://www.onmanorama.com/travel/travel-news/2026/05/09/train-services-through-ernakulam-junction-diverted-due-to-track-works-temporary-stops-announced.amp.html
- inkl, Rock cutting for Kottayam–Chingavanam doubling: https://www.inkl.com/news/rock-cutting-for-kottayam-chingavanam-doubling-apace

### Added for Parts 3 and 4: seen only as search summaries

- Madras High Court / elephant deaths on the Walayar line (45 km/h "not feasible", Pollachi alternative 97.68 km and about 143 min, 24 elephants in 18 years). I didn't keep the page's address. Treat these figures as unconfirmed.
- Podanur–Shoranur 110→130 km/h by March 2026 (search summary; not confirmed).
- Wikipedia, List of rail tunnels in Kerala (Kottayam tunnels 84 m and 67 m, 1957): https://en.wikipedia.org/wiki/List_of_rail_tunnels_in_Kerala
- inkl, Kottayam twin tunnels become part of history: https://www.inkl.com/news/railway-track-doubling-kottayam-twin-tunnels-become-part-of-history
- IRFCA gallery, ERS–Kottayam inaugural run 1966 caption (BG 1975, electrified 2006): https://irfca.org/gallery/Steam/metregaugesteam/preindependencemg/ERS+-+Ktym+Inaugural+run+1966.jpg.html
- Deccan Chronicle, 26 Sep 2016, Tiruvalla–Chengannur 9.6 km double line: https://www.deccanchronicle.com/nation/in-other-news/260916/kerala-railway-minister-suresh-prabhu-to-dedicate-new-line.html
- Onmanorama, 16 Sep 2024, Chengannur–Pampa line awaiting nod: https://www.onmanorama.com/travel/travel-news/2024/09/16/chengannur-pampa-railway-line-centre-railways-alappuzha-sabarimala.amp.html
- inkl, Railways to expedite track doubling in Kottayam (Meenachil and Kodoor bridges): https://www.inkl.com/news/railways-to-expedite-track-doubling-in-kottayam

### Repository (read for Parts 3 and 4)

- `tools/maps/kerala_route.py` (`plan()` anchors, `major` list), `sim/timetables/kerala_network.gd` (`MAIL`, `SUPERFAST`, `VB`, `NORTH`), `data/routes/kerala_coast/operations.json` (ERS and KYJ roads), on `codex/port-indian-rail-assets`

### Couldn't reach from my workspace

OpenStreetMap API, Overpass API and Geofabrik downloads are blocked by my network policy. Real geometry comes from your PC's existing pipeline. India Rail Info pages wouldn't open in my own browser, so they were read in your Chrome.
