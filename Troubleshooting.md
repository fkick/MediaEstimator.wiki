Below are some common issues that users face with Media Estimator. If you do not see issue below, please file a [Bug Report](https://github.com/fkick/MediaEstimator/issues/new?template=bug_report.md) using GitHub.
 
## I Cannot Create Another Project

Free access allows one project. Subscribe to Pro to create unlimited projects.

You can also delete the existing active project if you want to create a different free project. Deleted projects move to Recently Deleted and do not count against the free active-project limit.

## I Cannot Add More Camera or Audio Rows

Free access allows up to two total camera/audio rows in a project.

Subscribe to Pro to add unlimited rows.

## The Day Type Warning Will Not Go Away
<p align="center"><img alt="36 Day_type_warning_light" src="https://github.com/user-attachments/assets/dc7bc792-6df1-4e99-abcd-4b0c10e55489" /></p>

The shoot day type counts must add up to the **Days per Week** or **Days per Episode** value in Project Information.

For example, if Days per Week is 5, your shoot day types might be:

- Reality: 4
- Interview: 1

The total is 5, so the warning clears.

## A Camera Dropdown Is Empty

Camera choices depend on earlier selections.

Select values in order:

1. Manufacturer
2. Camera
3. Codec
4. Resolution
5. FPS
6. Media Card

Changing an earlier selection can reset later choices.

## The Add Button Is Disabled

For camera rows, complete all required recording and card selections.

For audio rows, choose a valid audio card and make sure the track count and record hours are valid.

## My Estimate Looks Too High

Check these inputs:

- Number of cameras or audio tracks
- Roll/record hours per day
- Shoot day type counts
- Total shoot days
- Copy count: Single, Dual, or Triple
- Shuttle multi-day accumulation
- Media card reuse
- Shuttle reuse

Dual and triple copy workflows intentionally increase media and shuttle estimates.

## My Shuttle Count Looks Too High

Check:

- Shuttle capacity and unit, GB vs TB
- Copy count
- Multi-day accumulation
- Allow Shuttle Reuse
- Reuse window

If shuttles are held for the full production, Media Estimator estimates more shuttles than if reuse is enabled.

## Offload Time Seems Different From Real Life

Offload time is an estimate. Actual transfer times can change because of:

- Card reader speed
- Cable or hub speed
- Shuttle drive speed
- RAID performance
- Network performance
- Verification settings
- File count and filesystem behavior
- Concurrent copies

Use a conservative transfer speed when planning crew time.

## Print or Save PDF Opens the Subscription Window

Printing and PDF export require Pro access. Subscribe or restore purchases, then try again.

## Subscription Is Active But the App Still Shows Free

Open **Manage** or **Subscribe**, then choose **Restore Purchases** or **Refresh Status**.

Confirm you are signed into the same Apple account used for the subscription.

## I Deleted a Project by Mistake

Deleted projects move to Recently Deleted first.

<p align="center"><img alt="39  Project_Recently_Deleted" src="https://github.com/user-attachments/assets/3f815eb9-c9cf-4cc1-a803-0be1f1c68f5c" /></p>

To restore one:

1. Click **Show Recently Deleted** at the bottom of the sidebar.
2. Move the pointer over the deleted project.
3. Click the restore button.

You can also Control-click or right-click the deleted project and choose **Restore**.

Recently deleted projects are automatically removed after 30 days. Projects that have been permanently deleted cannot be restored from inside Media Estimator.

## I Cannot See Recently Deleted

Recently Deleted is hidden by default.

<p align="center"><img alt="38  Recently_Deleted" src="https://github.com/user-attachments/assets/cde4db58-1640-4a3d-b95c-b3c61ece155f" /></p>

The **Show Recently Deleted** button appears at the bottom of the sidebar when deleted projects exist.

If no deleted projects exist, the button and section are hidden.

## Values Show N/A in the Spec Summary

N/A means Media Estimator does not have enough information to display that spec, or the spec is not applicable to that row.

This can happen for inferred fields such as wrapper, bitrate, colorspace, bit depth, scanner mode, or audio-specific fields.
