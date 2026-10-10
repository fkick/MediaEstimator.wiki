<p align="center"><img alt="Media Summary Page" src="images/media-summary-page-edc534d933.png" /></p>

The **Media Summary** tab converts your inputs into planning estimates.

If no camera data has been entered, some sections show "No camera data entered."

## Summary Header
<p align="center"><img alt="Media Summary Header" src="images/media-summary-header-9fdfd919bb.png" /> </p>

The header shows project name, Network/Studio, Line Producer or Production Manager, shoot days, days per week or episode, and episode count when applicable.

When variable shoot phases are enabled, the summary also identifies the phase schedule being estimated.

## Series Overview for Multiple Phase Projects

<p align="center"><img alt="Media Summary - Shoot Phases Totals" src="images/Media_Summary_Shoot_Phase_PJTotal_Light.png" /></p>

When a project uses shoot phases, the Media Summary shows totals for the complete phase schedule at the top of the summary. The **Series Media-Card Pool by Type** reports the required card pool across the full production. When card reuse is enabled, it represents the peak pool after applying the selected reuse window rather than adding every card from every phase.

Storage and LTO estimates remain project-wide totals.

## Shoot Phase Totals

<p align="center"><img alt="Media Summary - Shoot Phases" src="images/Media_Summary_Shoot_Phase_Light.png" /></p>

Below the series overview, Media Estimator replaces the standard fixed-schedule card layout with **Shoot Phase Totals**. Each phase shows its name, day range or episode range, and the estimates for the packages active during that period.

Use these cards to compare changing raw media, copy storage, proxy storage, cards, shuttles, offload time, camera hours, and audio hours as package quantities change.

## Daily Totals by Day Type (Single Phase Projects)
<p align="center"><img alt="Day Totals by Day Type" src="images/day-totals-by-day-type-86a121e68f.png" /></p>

This section breaks down each shoot day type.

For each day type, Media Estimator shows:

- **Daily raw media** in GB/day
- **Raw single copy** in TB/day
- **With copy count** in TB/day, based on Single, Dual, or Triple copy settings
- **Daily shuttles**, based on shuttle capacity and copy count

Use this section to understand which kind of shoot day creates the most media.

## Period Totals (Single Phase Projects)
<p align="center">
<img alt="Weekly Totals" src="images/weekly-totals-0dda08d9c4.png" />
<img alt="Episode Totals" src="images/episode-totals-c0a54122ba.png" />
</p>

The period total is either weekly or per episode, depending on the project setup.

It shows:

- TB per week or episode for a single copy
- TB per week or episode with the chosen copy count
- Cards needed for the period
- Offload hours for the period
- Shuttles needed for the period

When more than one DIT is set for a project, _Elapsed Offload Hours_ will show the number of DITs used to estimate offload times for the given period. 
<p align="center">
<img  alt="Weekly Totals" src="images/weekly-totals-4461764c54.png" />
</p>

When shuttle accumulation or reuse is enabled, the shuttle estimate reflects those settings.
<p align="center"><img alt="Inputs, Multi-day and Allow Shuttle Enabled" src="images/inputs-multi-day-and-allow-shuttle-enabled-48514e678f.png" /> </p>


## Project or Season/Series Totals
<p align="center">
<img alt="Project Totals" src="images/project-totals-2308ab5a07.png" />
<img alt="Season/Series Totals" src="images/season-series-totals-04797dc33b.png" />
</p>

This section shows totals across all shoot days:

- Raw TB for a single copy
- Raw TB with the selected copy count
- Proxy TB for selected proxy codec for offline media (no headroom).

The label changes based on your project type and calculation basis. It may read Project Total, Season Totals, or Series Totals.

For phase-enabled projects, these totals are the sum of the actual phase schedule rather than one fixed weekly or episode pattern repeated across the production.

## Server Storage Estimates
<p align="center"><img alt="Server Storage Estimates" src="images/server-storage-estimates-84e4a9a882.png" /></p>

This section summarizes storage planning:

- **NAS Raw Media** - raw media storage for a single copy.
- **Avid NEXIS Proxy** - proxy storage based on the selected proxy codec, with headroom.

Use this section when planning online/raw storage and editorial proxy storage.

## Media Cards Needed by Type
<p align="center"><img alt="Media Card Needs" src="images/media-card-needs-6c72ffcbc6.png" /></p>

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
<p align="center"><img alt="Estimated DIT Processing Time" src="images/estimated-dit-processing-time-420bd50a01.png" />
<img alt="Estimated DIT Processing Time" src="images/estimated-dit-processing-time-bfec2a7725.png" />
</p>
This section estimates offload hours.

Offload time is affected by:

- Media volume
- Media card read speed
- Shuttle transfer speed
- Number of cards
- Internal storage workflows, where applicable
- Number of DITs/Media Managers assigned to the project.

**NOTE: When multiple DITs/Media Managers or processing computers are set in the Inputs Tab for the project, the _Elapsed Off Hours_ summary assumes work is distributed across all DITs. Actual labor hour estimates for the DITs will be listed under the totals as "Labor DIT-hrs".**

_Use the result as a planning estimate for DIT labor and turnaround, not as a guaranteed transfer duration. Factors such as shuttle or media reader cables, hub speed, drive speeds, RAID performance, network performance, media verification software, file counts, number of copies, computer battery power and temperature, and other factors may affect real world transfer times. Use a conservative transfer speed when planning crew time._

## Camera Totals
<p align="center"><img alt="Camera Media Totals" src="images/camera-media-totals-b5d3cfeea3.png" /></p>

Shows total camera recording hours:

- By shoot day type
- Combined per week or per episode
- Total for the project, season, or series

## Audio Totals
<p align="center"><img alt="Audio Media Totals" src="images/audio-media-totals-9b4fd2ca00.png" /></p>

Shows total audio recording hours:

- By shoot day type
- Combined per week or per episode
- Total for the project, season, or series

## LTO Tape Archive Estimates
<p align="center"><img alt="Estimated LTO Needs" src="images/estimated-lto-needs-7b26e31be2.png" /></p>

This section estimates archive tapes using the selected LTO generation.

It includes single-copy and dual-copy tape counts, and may show reference counts for other LTO generations.

Use this section when planning archive media orders or post-production deliverables.
