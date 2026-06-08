# Reading the Media Summary
<p align="center"><img alt="14 Media_Summary_light_v3" src="https://github.com/user-attachments/assets/43edb3db-c0d1-491e-a69c-4d8b54a4913f" /></p>

The **Media Summary** tab converts your inputs into planning estimates.

If no camera data has been entered, some sections show "No camera data entered."

## Summary Header
<p align="center"><img alt="15 Summary_header" src="https://github.com/user-attachments/assets/709bb5a4-8861-4eca-9b14-dd694660de5b" /> </p>

The header shows project name, Network/Studio, Line Producer or Production Manager, shoot days, days per week or episode, and episode count when applicable.

## Daily Totals by Day Type
<p align="center"><img alt="16  Day Totals_light_v2" src="https://github.com/user-attachments/assets/17362222-11ab-4b7d-9820-28f4f5f721c6" /></p>

This section breaks down each shoot day type.

For each day type, MediaEstimator shows:

- **Daily raw media** in GB/day
- **Raw single copy** in TB/day
- **With copy count** in TB/day, based on Single, Dual, or Triple copy settings
- **Daily shuttles**, based on shuttle capacity and copy count

Use this section to understand which kind of shoot day creates the most media.

## Period Totals
<p align="center">
<img alt="17  Period_totals_wk_light_v2" src="https://github.com/user-attachments/assets/dfc19585-02ce-49cf-bd5b-7ada509de618" />
<img alt="18  Period_totals_ep_light_v2" src="https://github.com/user-attachments/assets/14b3db21-09e8-4724-873c-fdcc3cffae8b" />
</p>

The period total is either weekly or per episode, depending on the project setup.

It shows:

- TB per week or episode for a single copy
- TB per week or episode with the chosen copy count
- Cards needed for the period
- Offload hours for the period
- Shuttles needed for the period

When shuttle accumulation or reuse is enabled, the shuttle estimate reflects those settings.

## Project or Season/Series Totals
<p align="center">
<img alt="19  Project_totals_wk_light_v2" src="https://github.com/user-attachments/assets/ccdefe80-6ff6-4a5d-86a6-e154b66d58a5" />
<img alt="20 Season_totals_wk_light_v2" src="https://github.com/user-attachments/assets/5c0415fe-7006-43ef-8ac2-562a9d4dc0a3" />
</p>

This section shows totals across all shoot days:

- Raw TB for a single copy
- Raw TB with the selected copy count
- Proxy TB for selected proxy codec for offline media (no headroom).

The label changes based on your project type and calculation basis. It may read Project Total, Season Totals, or Series Totals.

## Server Storage Estimates
<p align="center"><img alt="21  Server_Storage_Est" src="https://github.com/user-attachments/assets/90c557e8-3f30-4904-bc82-35d25930c59e" /></p>

This section summarizes storage planning:

- **NAS raw media** - raw media storage for a single copy.
- **Avid NEXIS proxy** - proxy storage based on the selected proxy codec, with headroom.

Use this section when planning online/raw storage and editorial proxy storage.

## Media Cards Needed by Type
<p align="center"><img alt="22  Media_Card_Needs_type" src="https://github.com/user-attachments/assets/6890f098-9b3a-471d-a8aa-5058ff8d88e6" /></p>

This table groups required cards by card type and capacity.

It shows:

- Card type
- Capacity
- Daily counts by shoot day type
- Period total
- Project/season/series total

If **Allow Media Card Reuse** is enabled, the section title indicates the reuse window.

The table also includes shuttle counts for the configured shuttle type.

## DIT Processing Time
<p align="center"><img alt="23  DIT_Time_Light" src="https://github.com/user-attachments/assets/55956ed2-f935-40ce-9be4-1d0a33617c83" /></p>

This section estimates offload hours.

Offload time is affected by:

- Media volume
- Media card read speed
- Shuttle transfer speed
- Number of cards
- Internal storage workflows, where applicable

_Use the result as a planning estimate for DIT labor and turnaround, not as a guaranteed transfer duration. Factors such as shuttle or media reader cables, hub speed, drive speeds, RAID performance, network performance, media verification software, file counts, number of copies, computer battery power and temperature, and other factors may affect real world transfer times. Use a conservative transfer speed when planning crew time._

## Camera Totals
<p align="center"><img alt="24  Camera_Totals_light_v2" src="https://github.com/user-attachments/assets/6d81c7cb-ed3d-42f4-84eb-155fc83d8066" /></p>

Shows total camera recording hours:

- By shoot day type
- Combined per week or per episode
- Total for the project, season, or series

## Audio Totals
<p align="center"><img alt="25  Audio_Totals_light_v2" src="https://github.com/user-attachments/assets/67ae80e1-3dcc-4be4-bad2-c0d054669463" /></p>

Shows total audio recording hours:

- By shoot day type
- Combined per week or per episode
- Total for the project, season, or series

## LTO Tape Archive Estimates
<p align="center"><img alt="26  LTO_totals_light_v2" src="https://github.com/user-attachments/assets/8b0bcd30-6735-46f0-b4f2-ebfe1d926118" /></p>

This section estimates archive tapes using the selected LTO generation.

It includes single-copy and dual-copy tape counts, and may show reference counts for other LTO generations.

Use this section when planning archive media orders or post-production deliverables.
