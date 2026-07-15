The **Inputs** tab contains the assumptions used to calculate the estimate.

## Project Information
<p align="center"><img alt="Project Information Inputs" src="https://github.com/user-attachments/assets/0cfeee98-a0ae-4082-8aec-ea1d800cd656" /></p>

Use this section to define the production schedule.

### Project Name

The name shown in the sidebar, summary headers, printed output, and exported PDFs.

### Network / Studio

Optional client, studio, platform, or network name.

### Line Producer / Production Manager

Optional production contact shown in summary headers.

### Project Type

Choose **TV** or **Film**.

TV projects can calculate totals by week or by episode. Film projects use project-style totals.

### Number of Episodes

Available for TV projects. Enter the total number of episodes when calculating series or season totals.

### Calculate Totals By

For TV projects:

- **Per Week** estimates weekly activity and season totals.
- **Per Episode** estimates activity per episode and series totals.

### Total Shoot Days

The total number of shoot days for the project, season, series, or film.

### Days per Week / Days per Episode

The number of production days in each weekly or episode period. Shoot day type counts should add up to this number.

## Shoot Day Types
<p align="center"><img alt="Shoot Day Types" src="https://github.com/user-attachments/assets/2103280e-27b3-43fe-8ede-0a88a71cd10a" /></p>


Shoot day types let you model different production days separately. For example, a reality day may use more cameras than an interview day.

Each day type has:

- A name
- A count per week or per episode

Use **Add Day Type** to add more. Use the remove button to delete a day type. At least one day type must remain.

If a day type is deleted, camera and audio rows assigned to that day type are also removed.

## Production Media Shuttle
<p align="center"><img alt="Production Media Shuttle Inputs" src="https://github.com/user-attachments/assets/d87c8d34-80c0-4768-a22c-51c58d342b5c" /></p>

This section estimates the shuttle media needed to transport or hold production media.

### Number of DITs / Media Managers 
Set the number of DITs, Media Managers, or offload computer kits to be used for processing media from camera cards to shuttles. Increasing the number of DITs/media managers reduces estimated elapsed offload time, while total labor hours are still shown in the summary.

### Shuttle Type

Choose the closest shuttle workflow:

- SSD
- Hard Drive
- Desktop RAID
- Network Attached Storage 1Gbps
- Network Attached Storage 10Gbps

Changing the shuttle type updates the default transfer speed and multi-day accumulation behavior.

### Transfer Speed

The estimated transfer speed in MB/s. This affects DIT/offload time.

Use a realistic sustained speed, not just the advertised maximum speed.

### Storage Capacity

The capacity of one shuttle. Enter the value and choose GB or TB.

### Copy Count

Choose the number of media copies:

- **Single** - one primary footage copy
- **Dual** - two copies, one primary and one secondary footage copy
- **Triple** - three copies, one primary and two secondary footage copies

Copy count affects total media volume and minimum shuttle count.

### Multi-Day Accumulation

When enabled, Media Estimator treats the shuttle as holding multiple days of media and applies a 10% free-space overhead.

When disabled, each shoot day uses fresh shuttles.

### Allow Shuttle Reuse

Enable this when shuttles can return to production and be reused after a set hold period.

Set the **Reuse Window** to the number of days production should hold a shuttle before it can be reused.

## Camera & Audio Sources
<p align="center"><img alt="Camera & Audio Sources" src="https://github.com/user-attachments/assets/1a100bdb-bf8a-48ec-8cec-40dd4b2b5d6b" /></p>

This section defines what is recorded on each shoot day type.

If you have multiple shoot day types, use the day type tabs above the camera table to switch between them.

### Sorting Rows

Camera rows and audio rows can be sorted by fields such as camera/device, label, codec, hours, card, capacity, GB/hr, GB/day, or cards/day.

Choose **Manual** to keep the current row order.

### Add a Camera Row

<p align="center"><img width="800" alt="Add Camera Row" src="https://github.com/user-attachments/assets/913995f7-c54d-4646-b0ca-ce73cb0281fa" /></p>

1. Click **Add Camera Row**.
2. Set **Number of Cameras**.
3. Choose **Manufacturer**.
4. Choose **Camera**.
5. Optionally enter a **Camera Label**, such as A, B, C, Drone, or Gimbal.
6. Choose **Imager Scan Mode** when applicable.
7. Choose **Codec**.
8. Choose **Resolution**.
9. Choose **FPS**.
10. Enter **Roll Hrs/Day**.
11. Choose the **Media Card**.
12. Click **Add**.

The Add button is enabled after the required camera, recording, and card selections are complete.

### Edit a Camera Row

Click an existing camera row to open it. Make changes, then click **Save**.

You can also duplicate or delete rows using the row actions.

### Add an Audio Row
<p align="center"><img width="800" alt="Add Audio Row" src="images/Add-Audio-Row-Expanded.png" /></p>


1. Click **Add Audio Row**.
2. Select the **Audio Recording Format**
3. Set the number of **Audio Tracks**.
4. Depending on the **Audio Recording Format** selected, choose values for **Sample Rate**, **Bit Depth**, or **Bitrate**. 

*NOTE: Uncompressed formats will require  **Sample Rate** & **Bit Depth**, while compressed formats will require **Bitrate***

5. Optionally enter an **Audio Bag/Recorder Label**.
6. Enter **Record Hours/Day**.
7. Choose an **Audio Card**.
8. Click **Add**.

### Media Card Reuse

Enable **Allow Media Card Reuse** when production can reuse cards after a hold period.

Set the reuse window in days. When disabled, Media Estimator assumes media cards are held for the full length of production.

## Analysis Options
<p align="center"><img alt="Proxy & LTO Estimate Settings" src="https://github.com/user-attachments/assets/ec661dea-ad8a-4925-8716-32661f10ed63" /></p>


### Offline Proxy Codec

Choose the proxy codec used to estimate Avid NEXIS/Offline proxy storage.

Available proxy codecs include:

- **DNxHR LB** - a highly efficient, lossy mezzanine video codec from Avid, optimized for offline editing, generating small file sizes, and delivering smooth, real-time playback performance even when scrubbing through complex high-resolution timelines.
- **DNxHR SQ** - a lossy, 8-bit 4:2:2 intermediate codec from Avid, designed for editing high-resolution video (2K, UHD, and 4K). It acts as a visually lossless mezzanine format, balancing high-fidelity image retention with more manageable data rates and storage requirements compared to uncompressed video.
- **DNxHD 36** - a highly compressed, 8-bit, low-bandwidth video codec from Avid, used for offline HD editing. Designed specifically for progressive film frame rates (like 1080p23.98 and 24p), it yields exceptionally small file sizes while maintaining excellent playback performance.
- **ProRes LT** - a highly compressed, professional 10-bit 4:2:2 video codec from Apple. It requires about 70% of the data rate and yields 30% smaller file sizes than standard ProRes 422. It is the ideal format for workflows where storage space and data transfer speeds are limited, while maintaining visually lossless quality. 
- **ProRes Proxy** - a highly compressed, low-data-rate video codec from Apple designed exclusively for offline editing. By drastically reducing file sizes and decoding processing power, it allows for smooth, multi-stream timeline playback on older or less powerful computers, or when handling massive 4K/8K files. 
- **H.264** - a highly compressed, smaller-sized copy of high-resolution video footage used in editing workflows. By drastically reducing file size and bitrates, it allows editors to smoothly playback, scrub, and color-grade resource-heavy 4K or 8K footage without taxing their computer's processing power.
- **DNxHR LB & H.264** - A new Avid 2025 offline proxy workflow format that generates both **DNxHR LB & H.264** proxy media, allowing the editors to choose between quality and performance in their offline workflows.

### LTO Generation

Choose the LTO generation used for archive estimates:

- LTO-6 - 2.5 TB per tape
- LTO-7 - 6 TB per tape
- LTO-8 - 12 TB per tape
- LTO-9 - 18 TB per tape

The selected generation affects the number of tapes needed for single and dual archive copies.
