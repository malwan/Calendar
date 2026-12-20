# Calendar Export — Last Run Status

- **Timestamp:** 2026-12-20 03:05:26
- **Sheets processed:** July-Dec 2026, Jan-June 2027, July-Dec 2027, Jan-June 2028, July-Dec 2028
- **Status:** NEW PROVIDER(S) DISCOVERED: Mp-fmlh, Ik-fmlh, Bn-fmlh, Ko-fmlh + 2 LONG CALL WEEKEND ROW ISSUE(S) — see _HEADER_ALERTS.txt

> 🆕 **New provider discovered:** Mp-fmlh — first seen 2027-04-19 ([Jan-June 2027] column 'APP 7 AM'). Calendar `Mp-fmlh.ics` generated de novo. If this is a typo, blocklist it in `provider_registry.json`.
> 🆕 **New provider discovered:** Ik-fmlh — first seen 2027-04-26 ([Jan-June 2027] column 'APP 7 AM'). Calendar `Ik-fmlh.ics` generated de novo. If this is a typo, blocklist it in `provider_registry.json`.
> 🆕 **New provider discovered:** Bn-fmlh — first seen 2027-05-10 ([Jan-June 2027] column 'APP 7 AM'). Calendar `Bn-fmlh.ics` generated de novo. If this is a typo, blocklist it in `provider_registry.json`.
> 🆕 **New provider discovered:** Ko-fmlh — first seen 2027-06-01 ([Jan-June 2027] column 'APP 7 AM'). Calendar `Ko-fmlh.ics` generated de novo. If this is a typo, blocklist it in `provider_registry.json`.

## Header resolution counts

| Status | Count |
|---|---|
| exact | 0 |
| alias (known variant) | 90 |
| fuzzy (similar, used as canonical) | 0 |
| unknown (SKIPPED) | 0 |
| missing (empty header) | 0 |

## Event counts

| Calendar | Events |
|---|---|
| Ab-fmlh | 8 |
| Atzenhoefer | 447 |
| Bn-fmlh | 8 |
| Brochtrup | 272 |
| Fabry | 444 |
| Hanrahan | 420 |
| Ik-fmlh | 8 |
| Iqbal | 488 |
| Janus | 404 |
| Js-fmlh | 8 |
| Kashyap | 487 |
| Ko-fmlh | 3 |
| Kohl | 118 |
| Marin | 1 |
| Marmer | 456 |
| Martin | 382 |
| Mauer | 0 |
| Maurer | 265 |
| Mp-fmlh | 8 |
| Novak | 270 |
| Organ | 80 |
| Ortman | 274 |
| Povlich | 291 |
| Rm-fmlh | 8 |
| Schaeve | 272 |
| **MasterSchedule** | 3569 |

Total leave/vacation events (across all sheets): 157
Total "-OFF- Long Call Weekend" events (across all sheets, deduped): 128

## Long call weekend (LCW) row issues

Week-header rows carrying the `LCW` marker that could not be turned
into an OFF day cleanly. Rows listed as DROPPED produced no event.

| Sheet | Row | Issue | Detail |
|---|---|---|---|
| Jan-June 2027 | 26 | no date in the row below the LCW row | row 27 column B is empty or not a date — OFF day DROPPED |
| Jan-June 2028 | 6 | empty provider cell in column D | week of 2027-12-27 — no OFF event created |

## Dynamic provider roster (provider_registry.json)

Discovered automatically from the schedule; treated like any
hardcoded provider (own .ics + master inclusion).

| Provider | Leave initials | First seen | First context |
|---|---|---|---|
| Ab-fmlh | *(not linked)* | 2027-03-22 | Jan-June 2027 / APP 7 AM |
| Bn-fmlh | *(not linked)* | 2027-05-10 | Jan-June 2027 / APP 7 AM |
| Ik-fmlh | *(not linked)* | 2027-04-26 | Jan-June 2027 / APP 7 AM |
| Js-fmlh | *(not linked)* | 2027-03-29 | Jan-June 2027 / APP 7 AM |
| Ko-fmlh | *(not linked)* | 2027-06-01 | Jan-June 2027 / APP 7 AM |
| Kohl | *(not linked)* | 2027-01-04 | Jan-June 2027 / CMH Clinic APP1 AM |
| Marin | *(not linked)* | 2027-07-01 | July-Dec 2027 / CATH PM |
| Mauer | *(not linked)* | 2027-02-18 | Jan-June 2027 / APP 7 |
| Mp-fmlh | *(not linked)* | 2027-04-19 | Jan-June 2027 / APP 7 AM |
| Rm-fmlh | *(not linked)* | 2027-04-05 | Jan-June 2027 / APP 7 AM |

## Work header details

| Sheet | Col | Raw header | Canonical | Status | Notes |
|---|---|---|---|---|---|
| July-Dec 2026 | C | `MD*` | `Inpatient MD` | alias |  |
| July-Dec 2026 | D | `APP 1 Inpatient *` | `Inpatient APP1` | alias |  |
| July-Dec 2026 | E | `APP 4 Inpatient AM` | `Inpatient APP2 AM` | alias |  |
| July-Dec 2026 | F | `APP 4 Inpatient  PM` | `Inpatient APP2 PM` | alias |  |
| July-Dec 2026 | H | `AM` | `CATH AM` | alias |  |
| July-Dec 2026 | I | `PM` | `CATH PM` | alias |  |
| July-Dec 2026 | M | `APP 2 CMH Clinic AM` | `CMH Clinic APP1 AM` | alias |  |
| July-Dec 2026 | N | `APP 2 CMH Clinic PM` | `CMH Clinic APP1 PM` | alias |  |
| July-Dec 2026 | O | `APP 5 CMH Clinic AM` | `CMH Clinic APP2 AM` | alias |  |
| July-Dec 2026 | P | `APP 5 CMH Clinic PM` | `CMH Clinic APP2 PM` | alias |  |
| July-Dec 2026 | S | `APP 3 BRK Clinic AM` | `BRK APP1 (0810-0850)` | alias |  |
| July-Dec 2026 | T | `APP 3 BRK Clinic PM` | `BRK APP1 (1230-1600)` | alias |  |
| July-Dec 2026 | U | `APP 7 AM` | `APP 7 AM` | alias | position drift; schema expected `Cath APP AM` here |
| July-Dec 2026 | V | `APP 7 PM` | `APP 7 PM` | alias | position drift; schema expected `Cath APP PM` here |
| July-Dec 2026 | W | `APP 6 Cath AM*` | `Cath APP AM` | alias | position drift; schema expected `APP 7` here |
| July-Dec 2026 | X | `APP 6 Cath PM*` | `Cath APP PM` | alias | position drift; schema expected `LCW` here |
| July-Dec 2026 | Y | `LCW` | `LCW` | alias | position drift; schema expected `Admin` here |
| July-Dec 2026 | Z | `Admin` | `Admin` | alias | position drift; schema expected `APP 7 AM` here |
| Jan-June 2027 | C | `MD` | `Inpatient MD` | alias |  |
| Jan-June 2027 | D | `APP 1 Inpatient` | `Inpatient APP1` | alias |  |
| Jan-June 2027 | E | `APP 4 Inpatient AM` | `Inpatient APP2 AM` | alias |  |
| Jan-June 2027 | F | `APP 4 Inpatient  PM` | `Inpatient APP2 PM` | alias |  |
| Jan-June 2027 | H | `AM` | `CATH AM` | alias |  |
| Jan-June 2027 | I | `PM` | `CATH PM` | alias |  |
| Jan-June 2027 | M | `APP 2 CMH Clinic AM  *` | `CMH Clinic APP1 AM` | alias |  |
| Jan-June 2027 | N | `APP 2 CMH Clinic PM *` | `CMH Clinic APP1 PM` | alias |  |
| Jan-June 2027 | O | `APP 5 CMH Clinic AM *` | `CMH Clinic APP2 AM` | alias |  |
| Jan-June 2027 | P | `APP 5 CMH Clinic PM *` | `CMH Clinic APP2 PM` | alias |  |
| Jan-June 2027 | S | `APP 3 BRK Clinic *` | `BRK APP1 (0810-0850)` | alias |  |
| Jan-June 2027 | T | `APP 3 BRK Clinic *` | `BRK APP1 (1230-1600)` | alias |  |
| Jan-June 2027 | U | `APP 7 AM` | `APP 7 AM` | alias | position drift; schema expected `Cath APP AM` here |
| Jan-June 2027 | V | `APP 7 PM` | `APP 7 PM` | alias | position drift; schema expected `Cath APP PM` here |
| Jan-June 2027 | W | `Cath APP 6 AM` | `Cath APP AM` | alias | position drift; schema expected `APP 7` here |
| Jan-June 2027 | X | `Cath APP 6 PM` | `Cath APP PM` | alias | position drift; schema expected `LCW` here |
| Jan-June 2027 | Y | `LCW` | `LCW` | alias | position drift; schema expected `Admin` here |
| Jan-June 2027 | Z | `Admin` | `Admin` | alias | position drift; schema expected `APP 7 AM` here |
| July-Dec 2027 | C | `MD` | `Inpatient MD` | alias |  |
| July-Dec 2027 | D | `APP 1 Inpatient` | `Inpatient APP1` | alias |  |
| July-Dec 2027 | E | `APP 4 Inpatient AM` | `Inpatient APP2 AM` | alias |  |
| July-Dec 2027 | F | `APP 4 Inpatient  PM` | `Inpatient APP2 PM` | alias |  |
| July-Dec 2027 | H | `AM` | `CATH AM` | alias |  |
| July-Dec 2027 | I | `PM` | `CATH PM` | alias |  |
| July-Dec 2027 | M | `APP 2 CMH Clinic AM` | `CMH Clinic APP1 AM` | alias |  |
| July-Dec 2027 | N | `APP 2 CMH Clinic PM` | `CMH Clinic APP1 PM` | alias |  |
| July-Dec 2027 | O | `APP 5 CMH Clinic AM` | `CMH Clinic APP2 AM` | alias |  |
| July-Dec 2027 | P | `APP 5 CMH Clinic PM` | `CMH Clinic APP2 PM` | alias |  |
| July-Dec 2027 | S | `APP 3 BRK Clinic` | `BRK APP1 (0810-0850)` | alias |  |
| July-Dec 2027 | T | `APP 3 BRK Clinic` | `BRK APP1 (1230-1600)` | alias |  |
| July-Dec 2027 | U | `APP 7 AM` | `APP 7 AM` | alias | position drift; schema expected `Cath APP AM` here |
| July-Dec 2027 | V | `APP 7 PM` | `APP 7 PM` | alias | position drift; schema expected `Cath APP PM` here |
| July-Dec 2027 | W | `Cath APP 6 AM` | `Cath APP AM` | alias | position drift; schema expected `APP 7` here |
| July-Dec 2027 | X | `Cath APP 6 PM` | `Cath APP PM` | alias | position drift; schema expected `LCW` here |
| July-Dec 2027 | Y | `LCW` | `LCW` | alias | position drift; schema expected `Admin` here |
| July-Dec 2027 | Z | `Admin` | `Admin` | alias | position drift; schema expected `APP 7 AM` here |
| Jan-June 2028 | C | `MD` | `Inpatient MD` | alias |  |
| Jan-June 2028 | D | `APP Inpatient 1` | `Inpatient APP1` | alias |  |
| Jan-June 2028 | E | `APP Inpatient 2 AM` | `Inpatient APP2 AM` | alias |  |
| Jan-June 2028 | F | `APP Inpatient 2 PM` | `Inpatient APP2 PM` | alias |  |
| Jan-June 2028 | H | `AM` | `CATH AM` | alias |  |
| Jan-June 2028 | I | `PM` | `CATH PM` | alias |  |
| Jan-June 2028 | M | `CMH Clinic APP 1 AM` | `CMH Clinic APP1 AM` | alias |  |
| Jan-June 2028 | N | `CMH Clinic APP 1 PM` | `CMH Clinic APP1 PM` | alias |  |
| Jan-June 2028 | O | `CMH Clinic APP 2 AM` | `CMH Clinic APP2 AM` | alias |  |
| Jan-June 2028 | P | `CMH Clinic APP 2 PM` | `CMH Clinic APP2 PM` | alias |  |
| Jan-June 2028 | S | `BRK APP  (0810-0850)` | `BRK APP1 (0810-0850)` | alias |  |
| Jan-June 2028 | T | `BRK APP  (1230-1600)` | `BRK APP1 (1230-1600)` | alias |  |
| Jan-June 2028 | U | `APP 7 AM` | `APP 7 AM` | alias | position drift; schema expected `Cath APP AM` here |
| Jan-June 2028 | V | `APP 7 PM` | `APP 7 PM` | alias | position drift; schema expected `Cath APP PM` here |
| Jan-June 2028 | W | `Cath AM` | `Cath APP AM` | alias | position drift; schema expected `APP 7` here |
| Jan-June 2028 | X | `Cath PM` | `Cath APP PM` | alias | position drift; schema expected `LCW` here |
| Jan-June 2028 | Y | `LCW` | `LCW` | alias | position drift; schema expected `Admin` here |
| Jan-June 2028 | Z | `Admin` | `Admin` | alias | position drift; schema expected `APP 7 AM` here |
| July-Dec 2028 | C | `MD` | `Inpatient MD` | alias |  |
| July-Dec 2028 | D | `APP Inpatient 1` | `Inpatient APP1` | alias |  |
| July-Dec 2028 | E | `APP Inpatient 2 AM` | `Inpatient APP2 AM` | alias |  |
| July-Dec 2028 | F | `APP Inpatient 2 PM` | `Inpatient APP2 PM` | alias |  |
| July-Dec 2028 | H | `AM` | `CATH AM` | alias |  |
| July-Dec 2028 | I | `PM` | `CATH PM` | alias |  |
| July-Dec 2028 | M | `CMH Clinic APP 1 AM` | `CMH Clinic APP1 AM` | alias |  |
| July-Dec 2028 | N | `CMH Clinic APP 1 PM` | `CMH Clinic APP1 PM` | alias |  |
| July-Dec 2028 | O | `CMH Clinic APP 2 AM` | `CMH Clinic APP2 AM` | alias |  |
| July-Dec 2028 | P | `CMH Clinic APP 2 PM` | `CMH Clinic APP2 PM` | alias |  |
| July-Dec 2028 | S | `BRK APP  (0810-0850)` | `BRK APP1 (0810-0850)` | alias |  |
| July-Dec 2028 | T | `BRK APP  (1230-1600)` | `BRK APP1 (1230-1600)` | alias |  |
| July-Dec 2028 | U | `APP 7 AM` | `APP 7 AM` | alias | position drift; schema expected `Cath APP AM` here |
| July-Dec 2028 | V | `APP 7 PM` | `APP 7 PM` | alias | position drift; schema expected `Cath APP PM` here |
| July-Dec 2028 | W | `Cath AM` | `Cath APP AM` | alias | position drift; schema expected `APP 7` here |
| July-Dec 2028 | X | `Cath PM` | `Cath APP PM` | alias | position drift; schema expected `LCW` here |
| July-Dec 2028 | Y | `LCW` | `LCW` | alias | position drift; schema expected `Admin` here |
| July-Dec 2028 | Z | `Admin` | `Admin` | alias | position drift; schema expected `APP 7 AM` here |

## Leave header details

| Sheet | Col | Raw | Expected | Status |
|---|---|---|---|---|
| July-Dec 2026 | AA | `MA` | `` | alias |
| July-Dec 2026 | AB | `NF` | `` | alias |
| July-Dec 2026 | AC | `MH` | `FI` | alias |
| July-Dec 2026 | AD | `FI` | `SJ` | alias |
| July-Dec 2026 | AE | `SJ` | `KK` | alias |
| July-Dec 2026 | AF | `KK` | `SM` | alias |
| July-Dec 2026 | AG | `SM` | `JAM` | alias |
| July-Dec 2026 | AH | `JAM` | `AB` | alias |
| July-Dec 2026 | AI | `AB` | `RM` | alias |
| July-Dec 2026 | AJ | `IK` | `BN` | alias |
| July-Dec 2026 | AK | `RM` | `EO` | alias |
| July-Dec 2026 | AL | `BN` | `KO` | alias |
| July-Dec 2026 | AM | `EO` | `MP` | alias |
| July-Dec 2026 | AN | `KO` | `JS` | alias |
| July-Dec 2026 | AO | `MP` | `` | alias |
| July-Dec 2026 | AP | `JS` | `` | alias |
| Jan-June 2027 | AA | `MA` | `` | alias |
| Jan-June 2027 | AB | `NF` | `` | alias |
| Jan-June 2027 | AC | `MH` | `FI` | alias |
| Jan-June 2027 | AD | `FI` | `SJ` | alias |
| Jan-June 2027 | AE | `SJ` | `KK` | alias |
| Jan-June 2027 | AF | `KK` | `SM` | alias |
| Jan-June 2027 | AG | `SM` | `JAM` | alias |
| Jan-June 2027 | AH | `JAM` | `AB` | alias |
| Jan-June 2027 | AI | `AB` | `RM` | alias |
| Jan-June 2027 | AJ | `IK` | `BN` | alias |
| Jan-June 2027 | AK | `RM` | `EO` | alias |
| Jan-June 2027 | AL | `BN` | `KO` | alias |
| Jan-June 2027 | AM | `EO` | `MP` | alias |
| Jan-June 2027 | AN | `KO` | `JS` | alias |
| Jan-June 2027 | AO | `MP` | `` | alias |
| Jan-June 2027 | AP | `JS` | `` | alias |
| July-Dec 2027 | AA | `MA` | `` | alias |
| July-Dec 2027 | AB | `NF` | `` | alias |
| July-Dec 2027 | AC | `MH` | `FI` | alias |
| July-Dec 2027 | AD | `FI` | `SJ` | alias |
| July-Dec 2027 | AE | `SJ` | `KK` | alias |
| July-Dec 2027 | AF | `KK` | `SM` | alias |
| July-Dec 2027 | AG | `SM` | `JAM` | alias |
| July-Dec 2027 | AH | `JAM` | `AB` | alias |
| July-Dec 2027 | AI | `AB` | `RM` | alias |
| July-Dec 2027 | AJ | `IK` | `BN` | alias |
| July-Dec 2027 | AK | `RM` | `EO` | alias |
| July-Dec 2027 | AL | `BN` | `KO` | alias |
| July-Dec 2027 | AM | `EO` | `MP` | alias |
| July-Dec 2027 | AN | `KO` | `JS` | alias |
| July-Dec 2027 | AO | `MP` | `` | alias |
| July-Dec 2027 | AP | `JS` | `` | alias |
| Jan-June 2028 | AA | `MA` | `` | alias |
| Jan-June 2028 | AB | `NF` | `` | alias |
| Jan-June 2028 | AC | `MH` | `FI` | alias |
| Jan-June 2028 | AD | `FI` | `SJ` | alias |
| Jan-June 2028 | AE | `SJ` | `KK` | alias |
| Jan-June 2028 | AF | `KK` | `SM` | alias |
| Jan-June 2028 | AG | `SM` | `JAM` | alias |
| Jan-June 2028 | AH | `JAM` | `AB` | alias |
| Jan-June 2028 | AI | `AB` | `RM` | alias |
| Jan-June 2028 | AJ | `IK` | `BN` | alias |
| Jan-June 2028 | AK | `RM` | `EO` | alias |
| Jan-June 2028 | AL | `BN` | `KO` | alias |
| Jan-June 2028 | AM | `EO` | `MP` | alias |
| Jan-June 2028 | AN | `KO` | `JS` | alias |
| Jan-June 2028 | AO | `MP` | `` | alias |
| Jan-June 2028 | AP | `JS` | `` | alias |
| July-Dec 2028 | AA | `MA` | `` | alias |
| July-Dec 2028 | AB | `NF` | `` | alias |
| July-Dec 2028 | AC | `MH` | `FI` | alias |
| July-Dec 2028 | AD | `FI` | `SJ` | alias |
| July-Dec 2028 | AE | `SJ` | `KK` | alias |
| July-Dec 2028 | AF | `KK` | `SM` | alias |
| July-Dec 2028 | AG | `SM` | `JAM` | alias |
| July-Dec 2028 | AH | `JAM` | `AB` | alias |
| July-Dec 2028 | AI | `AB` | `RM` | alias |
| July-Dec 2028 | AJ | `IK` | `BN` | alias |
| July-Dec 2028 | AK | `RM` | `EO` | alias |
| July-Dec 2028 | AL | `BN` | `KO` | alias |
| July-Dec 2028 | AM | `EO` | `MP` | alias |
| July-Dec 2028 | AN | `KO` | `JS` | alias |
| July-Dec 2028 | AO | `MP` | `` | alias |
| July-Dec 2028 | AP | `JS` | `` | alias |
