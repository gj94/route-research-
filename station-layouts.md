# Station layouts and junction kilometres: Kerala Coast and the three extensions

Research only, 29 November 2026. Nothing in the repository was changed. This is a companion to `kozhikode-extension.md` in the same folder. That file has the route research (Parts 1–5). This one covers platforms, lines, loops, sidings, sheds and the exact km of every junction and divergence, for the existing Kerala Coast stations and the three researched stretches:

- Ernakulam–Kozhikode
- Shoranur–Coimbatore
- Ernakulam–Kottayam–Kayamkulam

## Summary

- **What could be pinned down.**
  - **Platform counts for every station**, from India Rail Info.
  - **A total track count for about 55 stations**, from Wikipedia infoboxes.
  - **Platform use at a few junctions:** Shoranur, Palakkad, Kayamkulam and Kottayam.
  - **The km of almost every junction, cabin and chord.** These come from the official Thiruvananthapuram division map, India Rail Info cabin entries and the NGT ghat report.
  - **The main sheds, pit lines and goods yards.**
- **What could not be found anywhere public: per-station loop counts, line numbering and usable loop lengths.** These are in each station's Station Working Rules (SWR) and yard diagrams. Southern Railway doesn't publish them, and no copy turned up. The only public platform lengths I found are Kottayam's. The Palakkad division system map (2024) wasn't findable either. Only an old 2014 division map PDF is cited, and its host refused my fetch.
- **OpenStreetMap is the practical source for loops and sidings, and the game already has the tooling.** The repo's `station-register.csv` has columns for exactly this, filled from OSM for the 56 existing stations:
  - platform faces and bodies;
  - roads at the station transect;
  - parallel running roads;
  - connected loops;
  - non-loop sidings;
  - crossing-loop alignments.

  Every station is marked "Official current yard counts UNVERIFIED". OSM is blocked from my workspace, so the new stations' columns should be filled by running the same mapping on your PC once the extract is widened. The tables below give the target counts to check it against.
- **Wikipedia's "tracks" figure** usually means every track at the station, loops and sidings included. It is rarely cited, and the repo's register already treats it as unverified. In the tables, "implied extra lines" is that figure minus the two main lines. It's marked as a guess.
- **Two datum facts that matter for the game's chainage:**
  - The official km on the existing route counts from Ernakulam Jn. **South of Kayamkulam it counts via Kottayam, not Alappuzha.** The register's `chainage_datum` says so ("ERS via KTYM then KYJ"), so official km there is 14.32 km more than the coastal route km. For example, Ochira is 120.56 official and 106.24 coastal.
  - The Palakkad line has its own Palakkad-division chainage counting down towards Podanur: SRR 578.67, PGT 534.47. 578.67 − 534.47 = 44.20 km, which matches India Rail Info's 44.2 km exactly.

---

## 1. Junctions, chords, cabins and divergences

"Official" means the Thiruvananthapuram division system map 2024, read as OCR text, so some labels are unreadable. "NGT" means the National Green Tribunal committee report on the Walayar line. "IRI" means India Rail Info all-station timetables. Where the source gives no km, I say so. Guesses are marked.

| Junction / divergence | Km (and datum) | What leaves, and where it goes | Source |
| --- | --- | --- | --- |
| **Ernakulam Town (ERN)** | Official 104.35 (Shoranur datum). IRI 2.5 km north of ERS | Main line north to Shoranur; south to C Cabin | Official; IRI 16305 |
| **Ernakulam C Cabin (ERSC)** | IRI: 1.0 km south of ERN (12626: ERN 71.5, ERSC 72.5). The map shows an "ERN–ERS C cabin" label of 0.95 – 0.00. **My guess: C Cabin is 0.95 km from ERN** | Splits the line from ERN into the line to ERS (straight on) and the **chord to D Cabin**, which bypasses ERS | IRI 12626; official (partly legible) |
| **Ernakulam Jn (ERS)** north end | Official 106.85 (Shoranur datum) = 0.00 (Ernakulam datum for the coastal and Kottayam lines) | Main line north | Official |
| **ERS south throat** | 0.0 | Three lines: the **coastal line** to Tirunettur (IRI 4.5 km) and Alappuzha; the **Harbour line** to the south-west (Mattancherry 112.27, Cochin Harbour Terminus 114.60, both continuing the Shoranur datum); the **Kottayam leg** east past the diesel shed | Official; IRI 66309 and 66303; Wikipedia |
| **Ernakulam Diesel Loco Shed (DLS-ERS)** | IRI 0.5 km from ERS on the Kottayam leg | Diesel shed | IRI 66303 |
| **Ernakulam D Cabin (ERSD)** | IRI 2.5 km from ERS (66303), 1.7 km from C Cabin (12626) | The ERS leg and the C-cabin chord meet; the Kottayam line runs on to Tripunithura (official 9.73) | IRI |
| **Ernakulam Marshalling Yard / coaching depot** | No km found. It's between Ponnurunni and Kathrikadavu (Construction World). **My guess: it lies along the C–D chord** | About 10 yard lines and 8 coaching-depot lines (news). An electrified pit line. Planned conversion to a coaching terminal | Construction World; search summary |
| **Edappally (IPL)** | Official 98.28 (8.57 km north of ERS) | **Vallarpadam ICTT line**, 8.86 km. It starts at IPL, runs beside the main line for about 3 km to Vaduthala, then crosses on the 4.62 km Vembanad bridge. Freight only | Official; Business Standard; Railway-Technology |
| **Punkunnam (PNQ)** | Official 30.80 (2.01 km north of Thrissur at 32.81) | **Guruvayur spur**, about 23 km (the map labels GUV 22.63). The exact turnout km isn't legible | Official; Wikipedia |
| **Shoranur B Cabin (SRRB)** | Official 1.23 (from SRR on the Thrissur line) | **Chord to the Palakkad line**, bypassing SRR. Chord length not found; **my guess is 1–1.5 km**. The legs here are single for "more than one kilometre" | Official; Kerala Kaumudi 2024; The Hindu |
| **Shoranur Jn (SRR)** | Official 0.00 (Thiruvananthapuram division) = 578.67 (Palakkad division chainage) | Thrissur line south-east; **Kozhikode line** west (Karakad, IRI 5.6); **Palakkad line** east; **Nilambur branch**, 66.1 km single line (Wikipedia table: Vadanamkurissi 4.3, Vallapuzha 10.4 … Nilambur Road 66.1). The side it leaves from isn't stated | Official; IRI; Wikipedia |
| **Shoranur A Cabin (SRRA)** | No km found | The Palakkad-side cabin at SRR | IRI |
| **Palakkad Jn (PGT)** | NGT 534.47; IRI 44.2 from SRR | **Pollachi branch**: Palakkad Town 4.0 km (IRI 66605), Pollachi Jn about 58 km (Wikipedia). Single line, 110 km/h. Trains reverse at PGT. Which end it leaves from isn't stated | NGT; IRI; Wikipedia |
| **Kottekad (KTKU)** | NGT 528.00 | No platforms or trains (IRI). Probably a block station | NGT; IRI |
| **Start of the twin single lines** | NGT: they are separate "twin single lines" from km 534.470 (PGT) to km 485.920. They physically **diverge at Kanjikode (520.83)** | Line A (1861) and line B (1974) | NGT |
| **Chullimada (CLMD)** | NGT 514.97, **A line only** | Abandoned station | NGT; IRI |
| **Walayar (WRA)** | NGT 509.59 | A and B lines meet, then diverge again | NGT |
| **Ettimadai (ETMD)** | NGT 500.52 | A and B lines meet, then diverge again | NGT |
| **Madukarai (MDKI)** | NGT 495.58 | A and B lines rejoin for good | NGT |
| **End of the twin-single-line section** | NGT km 485.920. **My guess:** that's about 1 km before Podanur, which by IRI (94.0 from SRR) works out to about 484.7 | | NGT; derived |
| **Podanur Jn (PTJ)** | IRI 94.0 from SRR | Coimbatore Jn 5.9 km; the Pollachi/Dindigul line (general knowledge, not checked); the Podanur–Irugur line (1873), which lets trains bypass Coimbatore Jn | IRI; Wikipedia |
| **Coimbatore Jn (CBE)** | IRI 99.9 from SRR | Towards Irugur and Erode, and towards Coimbatore North and Mettupalayam (general knowledge, not checked) | IRI |
| **Kottayam tunnels** | Between Kottayam (official 59.70) and Chingavanam (67.92), "near Kottayam station". **My guess is km 60–61**, just south of the platforms | Two tunnels, 84 m and 67 m, built 1957, now shunting lines beside a rock cutting of about 700 m–1 km | Wikipedia; inkl |
| **Kayamkulam Jn (KYJ)** | Official **114.66** via Kottayam, **100.34** via Alappuzha (both from ERS) | Both lines join at the north throat; no cabin listed. The line continues south to Kollam (official chainage carries on via Kottayam: Ochira 120.56) | Official; IRI |
| **Kollam Jn (QLN)** | Official 155.50 (ERS via Kottayam) | Punalur–Sengottai branch (already outside the game) | Official |
| **Nagercoil Jn (NCJ)** | Official 291.03 = 0.00 (Kanniyakumari branch datum) | Kanniyakumari branch 15.51 km; a Nagercoil bypass label of 0.90 | Official |

---

## 2. Station tables: the three new stretches

Columns:

- **Off. km:** official map km where legible. For Ernakulam–Shoranur it's from SRR. For the Kottayam line it's from ERS. For the Palakkad line it's the NGT chainage. "d" means I derived it as 578.67 − IRI km.
- **IRI km:** India Rail Info timetable km.
- **IRI PF:** platforms from India Rail Info's station page.
- **Wiki PF / tracks:** from the Wikipedia infobox, not independently cited.
- **Implied extra lines:** Wikipedia tracks minus the 2 main lines. **This is a guess at loops plus sidings**, not an official count.

Blank means not found.

### 2.1 Ernakulam – Shoranur – Kozhikode

Official km is from SRR for ERS–SRR. North of SRR only India Rail Info km (from SRR) is available.

| Code | IRI km | Off. km | IRI PF | Wiki PF | Wiki tracks | Implied extra lines (guess) | Notes |
|---|---:|---:|---:|---:|---:|---:|---|
| ERS | 0.0 | 106.85 | 6 |  |  |  | See the existing-station table (section 3) |
| ERSC | – | – | 0 |  |  |  | Cabin. See section 1 |
| ERN | 2.5 | 104.35 | 2 | 2 | 4 | 2 | Plan for a 3rd platform; 3 more tracks planned ERN–ERS for the third line (The Hindu via inkl) |
| IPL | 8.6 | – | 2 | 3 | 7 |  | Vallarpadam line runs parallel about 3 km, which probably explains the 7 tracks (guess) |
| KLMR | 13.3 | 93.59 | 2 |  |  |  |  |
| AWY | 19.5 | 87.43 | 3 | 3 | 6 | 4 | Plus 1 goods platform (Wikipedia) |
| CWR | 22.7 | 84.21 | 2 |  |  |  |  |
| CIAT | – | – | 0 |  |  |  | Listed but no platforms or trains |
| AFK | 28.6 | 78.31 | 3 | 3 | 6 | 4 | Plus 2 goods platforms; full-rake goods yard; FCI and TELK private sidings (Wikipedia) |
| KUC | 33.5 | 73.49 | 2 |  |  |  |  |
| KRAN | 38.0 | 69.04 | 2 | 2 | 2 | 0 | Wikipedia says 2 tracks; if right, platforms are on the main lines with no loops |
| DINR | 41.8 | – | 2 | 2 | 2 | 0 | Halt on the main lines |
| CKI | 44.1 | 62.88 | 3 | 3 | 6 | 4 |  |
| IJK | 50.2 | 56.65 | 2 | 2 | 3 | 1 |  |
| NYI | 56.7 | 50.36 | 2 |  | 2 | 0 | Halt on the main lines |
| PUK | 60.5 | 46.51 | 2 | 2 | 5 | 3 |  |
| OLR | 67.5 | 39.51 | 2 | 1 | 4 | 2 | Wikipedia says 1 platform; IRI says 2. Conflict |
| TCR | 74.0 | 32.81 | 4 | 4 | 6 | 4 | Busiest station on the stretch |
| PNQ | 76.4 | 30.80 | 2 | 2 | 2 | 0 | Guruvayur spur junction, yet Wikipedia gives only 2 tracks, so the turnout is probably outside the platforms (guess) |
| MGK | 83.3 | 23.83 | 3 | 2 | 5 | 3 |  |
| WKI | 90.8 | 16.34 | 2 | 3 | 5 | 3 | IRI says 2 platforms |
| MUC | 99.1 | 8.07 | 2 | 2 |  |  |  |
| VTK | 103.1 | 4.11 | 4 | 2 |  |  | IRI says 4 platforms |
| SRRB | – | 1.23 | 0 |  |  |  | Cabin. See section 1 |
| SRR | 107.1 | 0.00 | 7 | 7 | 14 | (junction: 14 tracks across 4 directions) | PF 1–3 mainly for starting trains, PF 4–7 for long-distance trains; one terminal building on the north side; yard to be remodelled so all 7 platforms can send and receive at once (Wikipedia) |
| **Shoranur → Kozhikode** | from SRR | | | | | | |
| KRKD | 5.6 |  | 2 |  |  |  |  |
| PTB | 11.5 |  | 2 |  |  |  |  |
| KODN | – |  | 2 |  |  |  | Closed (0 trains) |
| PUM | 20.6 |  | 2 |  |  |  |  |
| PEU | – |  | 2 |  |  |  | Closed (0 trains) |
| KTU | 29.9 |  | 2 | 2 | 4 | 2 |  |
| TUA | 36.4 |  | 2 |  |  |  |  |
| TIR | 45.0 |  | 3 | 3 | 4 | 2 | "three platforms and four tracks" (Wikipedia) |
| TA | 53.0 |  | 3 | 3 | 3 | 1 |  |
| PGI | 61.1 |  | 2 | 2 | 3 | 1 |  |
| VLI | 66.1 |  | 2 |  |  |  |  |
| KN | 71.5 |  | 2 |  |  |  |  |
| FK | 76.2 |  | 2 | 2 | 4 | 2 |  |
| KUL | 84.4 |  | 2 |  |  |  |  |
| CLT | 86.2 |  | 4 | 4 | 6 | 4 | "four platforms, two terminals and a total number of six tracks" (Wikipedia) |

### 2.2 Shoranur – Palakkad – Coimbatore

Official km is the Palakkad-division chainage from the NGT report, counting down towards Podanur. "d" means derived as 578.67 − IRI km (a guess at the official figure).

| Code | IRI km from SRR | Off. km | IRI PF | Wiki PF | Wiki tracks | Implied extra lines (guess) | Notes |
|---|---:|---:|---:|---:|---:|---:|---|
| SRR | 0.0 | 578.67 | 7 | 7 | 14 | junction | See 2.1 |
| SRRA | – | | 0 | | | | Cabin, Palakkad side |
| BPZA | – | | – | | | | Abandoned halt |
| MNUR | 5.9 | 572.8 d | 2 | | | | |
| OTP | 12.9 | 565.8 d | 2 | 2 | 4 | 2 | |
| PLPM | – | | 2 | 2 | | | Closed (0 trains) |
| LDY | 20.4 | 558.3 d | 2 | 2 | 4 | 2 | Lakkidi level crossing, the last on SRR–PGT |
| MNY | 28.2 | 550.5 d | 2 | | | | Halt grade |
| PLL | 35.6 | 543.1 d | 2 | | | | |
| PGT | 44.2 | 534.47 | 5 | 5 | 13 | junction | **PF 1–3: trains towards Palakkad Town, Shoranur and Thrissur. PF 4–5: mainly towards Chennai** (Wikipedia). MEMU shed, the first in Kerala. Route-relay interlocking being replaced by electronic interlocking. Pollachi branch with reversal |
| PGTN | PGT + 4.0 | | | 4 (1A, 1, 2, 3) | 5 | | Pollachi branch. A pit line for Vande Bharat and Amrit Bharat sets was due by August 2026 (Wikipedia); not confirmed as finished |
| KTKU | – | 528.00 | 0 | | | | No platforms |
| KJKD | 57.8 | 520.83 | 2 | 2 | 4 | 2 | A and B lines diverge here |
| CLMD | – | 514.97 (A line) | – | | | | Abandoned |
| WRA | 70.2 | 509.59 | 2 | 2 | 4 | 2 | A and B lines meet |
| ETMD | 78.9 | 500.52 | 2 | 2 | 2 | 0 | A and B lines meet. Wikipedia's 2 tracks fits two one-way running lines with a platform on each (guess) |
| MDKI | 84.1 | 495.58 | 3 | 2 | | | A and B lines rejoin. IRI says 3 platforms |
| PTJ | 94.0 | about 484.7 d | 5 | 5 | 8 | junction | Proposed coaching terminal: 2 pit lines, 4 stabling lines, 2 sick lines, ₹98 crore (search summary; a proposal) |
| CBE | 99.9 | | 6 | 6 | 15 | junction | Wikipedia infobox says side platforms. 2 pit lines taking 24-coach rakes; the coaching complex is "congested" (search summary). Yard works sometimes short-terminate trains at Podanur, Coimbatore North or Irugur |

### 2.3 Ernakulam – Kottayam – Kayamkulam

Official km is from ERS (Thiruvananthapuram division map). IRI km is from ERS, derived from the 66303 timetable.

| Code | IRI km | Off. km | IRI PF | Wiki PF | Wiki tracks | Implied extra lines (guess) | Notes |
|---|---:|---:|---:|---:|---:|---:|---|
| ERS | 0.0 | 0.00 | 6 | 6 | 10 | junction | See section 3 |
| DLS-ERS | 0.5 | | 0 | | | | Diesel loco shed |
| ERSD | 2.5 | | 0 | | | | Cabin; chord from C Cabin joins |
| TRTR | 9.7 | 9.73 | 2 | 2 | 4 | 2 | Passenger groups want a 3rd platform |
| KFE | 13.6 | 13.73 | 2 | 2 | 2 | 0 | Halt on the main lines |
| MNTT | 17.3 | 17.37 | 2 | | | | |
| KPTM | 22.3 | 22.25 | 2 | | | | Halt. Proposed Aroor link would join here |
| PVRD | 28.7 | 28.62 | 3 | 4 | 4 | 2 | Wikipedia says 4 platforms; IRI says 3 |
| VARD | 34.8 | 34.84 | 3 | 3 | 4 | 2 | |
| KDTY | 38.3 | 38.23 | 2 | | | | Halt |
| KRPP | 41.5 | 41.38 | 2 | | | | |
| ETM | 49.3 | 49.24 | 3 | 3 | 4 | 2 | The yard was upgraded for the doubling (inkl) |
| KFQ | 56.4 | 56.26 | 2 | | | | Halt |
| KTYM | 59.7 | 59.70 | 6 | 6 | 9 | 7 (incl. terminal roads) | **2 through platforms (PF 1 and 2) and 4 terminal platforms (3, 4, 5 and 1A)**. 1A takes MEMUs up to 13 cars; the others take 24 coaches (Wikipedia). **Lengths:** a redevelopment plan says PF 1 goes from **546 m to 760 m**, PF 2 to **627 m**, a 4th platform goes in the goods-shed area, and a separate **327 m** MEMU platform is added (inkl, undated). The goods shed was demolished in 2019. Tunnels south of the station are now shunting lines |
| CGV | 68.0 | 67.92 | 3 | | | | The yard was upgraded for the doubling. A 2018 plan gave it an island platform |
| CGY | 77.5 | 77.33 | 3 | 4 (3 passenger, 1 goods) | 4 | 2 | A 2018 plan gave it an island platform |
| TRVL | 85.5 | 85.27 | 4 | 4 (3 passenger + 1) | 4 | 2 | "four platforms and four tracks" (Wikipedia), so the platforms are on all four lines |
| CNGR | 94.7 | | 3 | 3 | 5 | 3 | Sabarimala railhead |
| CYN | 100.9 | | 2 | | | | Halt |
| MVLK | 107.1 | | 3 | 3 | 5 | 3 | |
| KYJ | 114.8 | 114.66 | 5 | 5 | 6 | junction | Wikipedia's platform use: PF 1 coastal and PF 2 Kottayam line in one direction; PF 3 and 4 the same in the other; PF 5 for trains starting at KYJ; a 6th goods track. In the game: 5 mapped roads (see section 3) |


---

## 3. Existing Kerala Coast stations: what the repo's register already records

`data/routes/kerala_coast/station-register.csv` (R68) already has an OSM-derived layout for every existing station, separate from the reported counts.

- The mapped columns come from OSM geometry observed on 8 October 2026: platform faces and bodies, roads at the station transect, parallel running roads, connected loops, non-loop sidings, crossing-loop alignments, plus way ids and evidence notes. The register says these are **"NOT current operational certification"**.
- The reported columns come from Wikipedia and India Rail Info, each with revision ids and dates.
- The `*_verified` columns (platform faces, running lines, loops, sidings) are **empty for all 56 stations**. Every station's `topology_status` reads "Official current yard counts UNVERIFIED".

So the register records much of what you asked for, but as mapped observations, not verified facts. I found no public source that would verify them. The table is copied from the register; a dash means the register leaves it blank. "Roads at transect" counts every rail road crossing a line through the station marker. "Parallel running", "Loops" and "Sidings" are only filled for stations the mapping could classify.

| Code | Station | Official km | Coastal route km | Mapped faces | Roads at transect | Parallel running | Loops | Sidings | Wiki PF/tracks | IRI PF |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---:|
| ERS | Ernakulam Junction | 0.00 | 0.00 | 6 | 10 | – | – | – | 6/10 | – |
| TNU | Tirunettur | – | – | – | 1 | – | – | – | –/– | 1 |
| KUMM | Kumbalam | 7.71 | 7.71 | – | 3 | – | – | – | –/– | 1 |
| AROR | Aroor | 12.81 | 12.81 | – | 1 | – | – | – | –/– | 1 |
| EZP | Ezhupunna | 18.23 | 18.23 | – | 1 | – | – | – | –/– | 1 |
| TUVR | Turavur | 23.30 | 23.30 | – | 3 | – | – | – | 2/3 | – |
| VAY | Vayalar | 26.97 | 26.97 | – | 1 | – | – | – | –/– | 1 |
| SRTL | Cherthala | 33.31 | 33.31 | – | 4 | – | – | – | 3/5 | – |
| TRVZ | Tiruvizha | 39.13 | 39.13 | – | 1 | – | – | – | –/– | 1 |
| MAKM | Mararikulam | 44.23 | 44.23 | 1 | 3 | – | – | – | 2/2 | 2 |
| KAVR | Kalavur | 47.58 | 47.58 | – | 1 | – | – | – | –/– | 1 |
| TMPY | Tumboli | 53.00 | 53.00 | – | 1 | – | – | – | –/– | 1 |
| ALLP | Alappuzha | 57.00 | 57.00 | 3 | 6 | – | – | – | 3/6 | – |
| PNPR | Punnapra | 64.07 | 64.07 | – | 1 | – | – | – | –/– | 1 |
| AMPA | Ambalappuzha | 69.16 | 69.16 | 3 | 4 | – | – | – | 3/5 | – |
| TZH | Takazhi | 74.84 | 74.84 | 2 | 2 | – | – | – | 1/2 | – |
| KVTA | Karuvatta | 81.49 | 81.49 | 2 | 2 | – | – | – | –/– | 2 |
| HAD | Haripad | 87.30 | 87.30 | – | 4 | – | – | – | 2/4 | 2 |
| CHPD | Cheppad | 92.58 | 92.58 | – | 4 | – | – | – | –/– | 3 |
| KYJ | Kayamkulam Junction | 100.34 | 100.34 | 5 | 6 | – | – | – | 5/6 | – |
| OCR | Ochira | 120.56 | 106.24 | – | – | 4 | 2 | 1 | 2/4 | – |
| KPY | Karunagapalli | 128.25 | 113.93 | – | – | 4 | 2 | – | 3/5 | – |
| STKT | Sasthankotta | 135.91 | 121.59 | – | – | 4 | 2 | 0 | 2/4 | – |
| MQO | Munroturuttu | 140.43 | 126.11 | 2 | – | 2 | 0 | 0 | 2/2 | – |
| PRND | Perinad | 146.31 | 131.99 | – | – | 4 | 2 | 0 | 2/4 | – |
| QLN | Kollam Junction | 155.50 | 141.18 | – | – | – | – | – | 6/17 | – |
| IRP | Iravipuram | 159.92 | 145.60 | 2 | – | 2 | 0 | 0 | 2/2 | – |
| MYY | Mayyanad | 164.25 | 149.93 | – | – | 2 | 0 | 0 | 2/2 | – |
| PVU | Paravur | 167.82 | 153.50 | – | – | 4 | 2 | – | 3/5 | – |
| KFI | Kappil | 172.35 | 158.03 | – | – | 2 | 0 | 0 | 2/2 | – |
| EVA | Edavai | 175.20 | 160.88 | – | – | 2 | 0 | 0 | –/– | 2 |
| VAK | Varkala Sivagiri | 178.98 | 164.66 | – | – | 4 | 2 | – | 3/5 | – |
| AMY | Akathumuri | 185.43 | 171.11 | – | – | 2 | 0 | 0 | 2/2 | – |
| KVU | Kadakavur | 188.19 | 173.87 | – | – | 4 | 2 | – | 3/4 | – |
| CRY | Chirayinkeezh | 191.25 | 176.93 | – | – | 2 | 0 | 0 | 2/2 | – |
| PGZ | Perunguzhi | 195.29 | 180.97 | – | – | 2 | 0 | 0 | –/– | 2 |
| MQU | Murukkampuzha | 198.70 | 184.38 | 2 | – | 3 | 1 | 1 | –/– | 2 |
| KXP | Kaniyapuram | 202.59 | 188.27 | – | – | 2 | 0 | 0 | 2/– | – |
| KZK | Kazhakuttam | 206.61 | 192.29 | – | – | 4 | 2 | – | 3/4 | 3 |
| VELI | Veli | 210.80 | 196.48 | – | – | 2 | 0 | 0 | 3/4 | 1 |
| TVCN | Thiruvananthapuram North | 213.74 | 199.42 | 6 | – | – | – | – | 6/13 | – |
| TVP | Thiruvananthapuram Pettah | 217.49 | 203.17 | 2 | – | 2 | 0 | 0 | 2/2 | – |
| TVC | Thiruvananthapuram Central | 219.98 | 205.66 | 5 | – | – | – | – | 5/16 | – |
| TVCS | Thiruvananthapuram South | 227.70 | 213.38 | – | 2 | – | – | – | 2/3 | – |
| BRAM | Balaramapuram | 233.21 | 218.89 | 1 | 1 | – | – | – | 1/– | 1 |
| NYY | Neyyattinkara | 237.08 | 222.76 | – | 2 | – | – | – | 2/2 | – |
| AMVA | Amaravila | 240.00 | 225.68 | – | 1 | – | – | – | –/– | 1 |
| DAVM | Dhanuvachapuram | 243.50 | 229.18 | – | 1 | – | – | – | –/– | 2 |
| PASA | Parassala | 249.56 | 235.24 | – | 2 | – | – | – | 2/2 | – |
| KZTW | Kulitturai West | 254.73 | 240.41 | – | 1 | – | – | – | –/– | 1 |
| KZT | Kulitturai | 257.87 | 243.55 | – | 2 | – | – | – | 2/2 | 2 |
| PYD | Palliyadi | 264.11 | 249.79 | – | 1 | – | – | – | –/– | 1 |
| ERL | Eraniel | 272.62 | 258.30 | 2 | 2 | – | – | – | 2/2 | – |
| VRLR | Viranialur | 280.07 | 265.75 | – | 1 | – | – | – | 1/1 | – |
| NJT | Nagercoil Town | 285.99 | 271.67 | – | 1 | – | – | – | 3/3 | – |
| NCJ | Nagercoil Junction | 291.03 | 276.71 | 4 | 13 | – | – | – | 4/12 | – |
Highlights from the register's own notes (paraphrased):

- **ERS:** four platform bodies (1; 2/3; 4/5; 6). Ten rail roads cross the station transect within 180 m: six alongside platform faces and four in between. A large depot fan to the north-east extends beyond the transect, so the full yard total isn't established.
- **ALLP:** a side platform (1) and an island (2/3). Three platform roads plus three service-yard roads on the west. A long service neck to the south.
- **KYJ:** a side platform and two islands give 5 faces, but OSM's platform numbering is muddled. Six parallel station roads.
- **QLN:** a complex junction and service yard. Platforms 1/1A, 2/3 and 4/5 on three bodies. Goods roads, a MEMU-side yard and FCI spurs.
- **TVCN, TVC, NCJ:** yards, stabling and pit roads are present, but the exact inventory is unresolved.
- **Small double-line stations south of KYJ** (Ochira, Karunagappalli, Sasthamkotta, Perinad, Paravur, Varkala and others): typically 2 main lines plus 2 loops at the transect, and 0 or 1 sidings.

Facts from outside the register for existing stations (from this session):

- **Kollam Jn:** Wikipedia gives 17 tracks. The **Kollam MEMU shed**, the largest in Kerala, sits near PF 1A, with two lines through the shed.
- **Thiruvananthapuram North (Kochuveli):** 6 platforms, 13 tracks (Wikipedia). A sick-line complex and two pit lines were due by May 2025 (Wikipedia; not confirmed as done).
- **Nagercoil Jn:** "4 platforms, 3 pit lines, 4 stabling lines and 2 sick lines at the depot" (Wikipedia).
- **Thiruvananthapuram Central:** 5 platforms, 16 tracks (Wikipedia).

## 4. Sheds, depots, pit lines and goods facilities

| Place | Facility | Source |
| --- | --- | --- |
| Ernakulam (DLS-ERS) | Diesel loco shed, 0.5 km from ERS on the Kottayam leg | IRI |
| Ernakulam Marshalling Yard | About 10 yard lines; coaching depot about 8 lines; an electrified pit line. On 110 acres between Ponnurunni and Kathrikadavu. Plans for a coaching terminal with 3–10 pit lines (figures differ) | Construction World; search summaries |
| Ernakulam Goods (ERG) | Goods station shown on the official map; km not legible | Official map |
| Aluva | 1 goods platform | Wikipedia |
| Angamaly | 2 goods platforms, full-rake goods yard, FCI and TELK private sidings | Wikipedia |
| Palakkad Jn | MEMU shed (the first in Kerala) | Wikipedia |
| Palakkad Town | Pit line for Vande Bharat and Amrit Bharat sets (due August 2026) | Wikipedia |
| Coimbatore Jn | 2 pit lines (24 coaches) | Search summary |
| Podanur Jn | Proposed: 2 pit lines, 4 stabling, 2 sick lines | Search summary |
| Kottayam | Tunnels used as shunting lines; goods shed demolished in 2019 | Wikipedia |
| Changanassery | 1 goods platform | Wikipedia |
| Kayamkulam | 1 goods track | Wikipedia |
| Kollam Jn | MEMU shed | Wikipedia |
| Kochuveli | Pit lines and sick lines | Wikipedia |
| Nagercoil Jn | 3 pit lines, 4 stabling, 2 sick lines | Wikipedia |
| Erode (off the map) | Electric loco shed. General knowledge, not checked; matters only for where locos come from | |

## 5. What I couldn't find

- **Loop counts, line numbering and usable loop lengths for any station.** These are in Station Working Rules and yard diagrams, which aren't published. Searches found no copy for any Thiruvananthapuram, Palakkad or Salem division station.
- **Platform lengths**, except Kottayam's (546 m to 760 m planned on PF 1, 627 m on PF 2, a 327 m MEMU platform).
- **The Palakkad division system map 2024.** It isn't findable. The 2014 division map PDF cited by Wikipedia (sr.indianrailways.gov.in) refused my fetch, so the Kozhikode-side and Palakkad-side official km are missing, apart from the NGT ghat chainages.
- **Unreadable labels on the Thiruvananthapuram map:** official km for Chengannur, Cheriyanad and Mavelikara; the km of C Cabin and D Cabin (beyond the 0.95 label); the Vallarpadam turnout; and Ernakulam Goods.
- **Which end** the Pollachi branch leaves Palakkad from; **which side** the Nilambur branch leaves Shoranur from; the **length of the B-cabin chord**; the exact **Kerala–Tamil Nadu border km**; and **A Cabin's km**.
- **Wikipedia counts for about 20 smaller stations** (Kalamassery, Chovvara, Karukutty, Karakad, Pattambi, Pallippuram, Tirunavaya, Vallikunnu, Kadalundi, Kallayi, Mannanur, Mankara, Parli, Mulanthuruthy, Kanjiramittam, Kaduthuruthy, Kuruppanthara, Kumaranallur, Chingavanam, Cheriyanad). These have no article or no infobox figure.
- **OpenStreetMap** (the real source for loops and sidings) is blocked from my workspace. I didn't try mirrors or copies.

**How to close the gap:** run the same register mapping the repo already uses (`mapped_*` columns) over the widened OSM extract on your PC for the new stations. Then compare the result with the platform and track counts here, flagging any station where OSM and the reported figures disagree, as the existing register does.

## 6. Sources

Read in full or queried directly:

- Thiruvananthapuram division system map 2024 (OCR text): https://indianrailways.gov.in/railwayboard/uploads/directorate/civil_engg/SystemMaps/2024/SR%20TVC%20Divn%20Map%202024.pdf
- National Green Tribunal committee report, Palakkad–Podanur line: https://www.greentribunal.gov.in/sites/default/files/news_updates/15720_3.pdf
- India Rail Info all-station timetables: 66303 https://indiarailinfo.com/train/timetable/all/17142/58/52, 66309 https://indiarailinfo.com/train/timetable/all/22125/52/58, 12626 https://indiarailinfo.com/train/timetable/all/936/46/575, 56604 https://indiarailinfo.com/train/timetable/all/2690/44/41, 66605 https://indiarailinfo.com/train/timetable/7060, 16305 https://indiarailinfo.com/train/timetable/all/739/52/1242
- India Rail Info station pages (platforms, type), e.g. https://indiarailinfo.com/station/map/shoranur-junction-srr/44 and https://indiarailinfo.com/station/map/ernakulam-d-cabin-ersd/10078. The station pages and blog have no layout or loop details.
- Wikipedia station articles, read through the Wikipedia API in your Chrome (infobox platforms and tracks, and text). For example: https://en.wikipedia.org/wiki/Shoranur_Junction_railway_station, https://en.wikipedia.org/wiki/Palakkad_Junction_railway_station, https://en.wikipedia.org/wiki/Kottayam_railway_station, https://en.wikipedia.org/wiki/Kayamkulam_Junction_railway_station, https://en.wikipedia.org/wiki/Kozhikode_railway_station, https://en.wikipedia.org/wiki/Coimbatore_Junction_railway_station, https://en.wikipedia.org/wiki/Podanur_Junction_railway_station, https://en.wikipedia.org/wiki/Punkunnam_railway_station, https://en.wikipedia.org/wiki/Kollam_Junction_railway_station, https://en.wikipedia.org/wiki/Nagercoil_Junction_railway_station
- Wikipedia, Nilambur–Shoranur line: https://en.wikipedia.org/wiki/Nilambur%E2%80%93Shoranur_line
- Wikipedia, Palakkad railway division (cites the 2014 division map PDF): https://en.wikipedia.org/wiki/Palakkad_railway_division
- Construction World, Ernakulam Junction capacity upgrade by 2030: https://www.constructionworld.in/amp/transport-infrastructure/metro-rail-and-railways-infrastructure/ernakulam-junction-set-for-major-capacity-upgrade-by-2030/84069
- The Hindu via inkl, Ernakulam Town could get one more platform: https://www.inkl.com/news/ernakulam-town-station-could-get-one-more-platform
- Repository: `data/routes/kerala_coast/station-register.csv` and `operations.json` (R68, `codex/port-indian-rail-assets`)

Search summaries only (pages not opened):

- Business Standard, rail link to ICTT (8.86 km, 4.62 km bridge, about 3 km parallel to Vaduthala): https://www.business-standard.com/article/companies/rail-link-to-ictt-complete-110040100087_1.html
- Railway-Technology, Vallarpadam rail link: https://www.railway-technology.com/projects/vallarpardamrailwayl/
- inkl, Kottayam station to get major facelift (platform lengths): https://www.inkl.com/news/kottayam-railway-station-to-get-major-facelift
- Onmanorama 2018, Changanassery station makeover (island platforms): https://onmanorama.com/travel/travel-news/2018/06/30/changanassery-railway-station-gets-a-modern-makeover.html
- Salem railway division (Coimbatore pit lines, Podanur terminal proposal): https://en.wikipedia.org/wiki/Salem_railway_division
- Scribd copy of "PGT DVN MAP as on 22.12.2020" (not opened): https://www.scribd.com/document/891505679/1608707880051-PGT-DVN-MAP-as-on-22-12-2020

Couldn't reach: the Palakkad division map on sr.indianrailways.gov.in (its robots file wouldn't answer), and OpenStreetMap, Overpass and Geofabrik (blocked by my network policy). en.wikipedia.org is blocked from my shell, so I read it through your Chrome.
