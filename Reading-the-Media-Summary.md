# Reading the Media Summary

The **Media Summary** tab converts your inputs into planning estimates.

If no camera data has been entered, some sections show "No camera data entered."

## Summary Header

The header shows project name, Network/Studio, Line Producer or Production Manager, shoot days, days per week or episode, and episode count when applicable.

## Daily Totals by Day Type

This section breaks down each shoot day type.

For each day type, MediaEstimator shows:

- **Daily raw media** in GB/day
- **Raw single copy** in TB/day
- **With copy count** in TB/day, based on Single, Dual, or Triple copy settings
- **Daily shuttles**, based on shuttle capacity and copy count

Use this section to understand which kind of shoot day creates the most media.

## Period Totals

The period total is either weekly or per episode, depending on the project setup.

It shows:

- TB per week or episode for a single copy
- TB per week or episode with the chosen copy count
- Cards needed for the period
- Offload hours for the period
- Shuttles needed for the period

When shuttle accumulation or reuse is enabled, the shuttle estimate reflects those settings.

## Project, Season, or Series Totals

This section shows totals across all shoot days:

- Raw TB for a single copy
- Raw TB with the selected copy count
- Proxy TB for selected proxy codec for offline media (no headroom).

The label changes based on your project type and calculation basis. It may read Project Total, Season Totals, or Series Totals.

## Server Storage Estimates

This section summarizes storage planning:

- **NAS raw media** - raw media storage for a single copy.
- **Avid NEXIS proxy** - proxy storage based on the selected proxy codec, with headroom.

Use this section when planning online/raw storage and editorial proxy storage.

## Media Cards Needed by Type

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

This section estimates offload hours.

Offload time is affected by:

- Media volume
- Media card read speed
- Shuttle transfer speed
- Number of cards
- Internal storage workflows, where applicable

_Use the result as a planning estimate for DIT labor and turnaround, not as a guaranteed transfer duration. Factors such as shuttle or media reader cables, hub speed, drive speeds, RAID performance, network performance, media verification software, file counts, number of copies, computer battery power and temperature, and other factors may affect real world transfer times. Use a conservative transfer speed when planning crew time._

## Camera Totals

Shows total camera recording hours:

- By shoot day type
- Combined per week or per episode
- Total for the project, season, or series

## Audio Totals

Shows total audio recording hours:

- By shoot day type
- Combined per week or per episode
- Total for the project, season, or series

## LTO Tape Archive Estimates

This section estimates archive tapes using the selected LTO generation.

It includes single-copy and dual-copy tape counts, and may show reference counts for other LTO generations.

Use this section when planning archive media orders or post-production deliverables.
