Media Estimator can model productions where the camera and audio configuration changes during the shoot. Use **Shoot Phases** and **Source Packages** when repeated units, trucks, teams, or rigs are added or removed over time.

For example, a reality competition may begin with eight camera and audio packages, then use fewer packages after teams are eliminated.

<p align="center"><img alt="Shoot Phases" src="images/Shoot_Phases_Dark.png" /></p>

## Before You Start

<p align="center"><img alt="Camera & Audio Sources" src="images/camera-audio-sources-73391be238.png" /></p>

Enter the camera and audio rows for one repeated package in **Camera & Audio Sources**. A source package captures copies of those rows, including both camera and audio rows.

The normal fixed-source workflow remains available. Only enable phases when the source configuration changes during the production.

## Enable Variable Shoot Phases

<p align="center"><img alt="Shoot Phases Enabled" src="images/Shoot_Phases_Enable_Dark.png" /></p>

1. Open the project **Inputs** tab.
2. Open **Shoot Phases**.
3. Enable **variable shoot phases**.

Media Estimator creates the controls needed to capture packages and build the phase schedule.

## Create a Source Package

<p align="center"><img alt="Shoot Phases Add Package" src="images/Shoot_Phases_ADD_Reusable_PKGS_Dark.png" /></p>

1. Enter a name in **New package name**.
2. Choose **Capture Current Sources**.
3. Repeat for every distinct repeated package used by the production.

The package list shows the number of camera and audio rows it contains. You can rename or view the contents of a package at any time. Deleting a package also removes its assignments from all phases.

<p align="center"><img alt="Shoot Phases Reusable Packages" src="images/Shoot_Phases_Reusable_PKGS_Dark.png" /></p>

## Build the Phase Schedule

<p align="center"><img alt="Shoot Phases Schedule" src="images/Shoot_Phases_Schedule_Dark.png" /></p>

1. Choose **Add Phase**.
2. Enter a phase name.
3. Set the range for the phase.
4. Set the number of active copies of each package.

For weekly and project-based estimates, each phase has a start and end shoot day. For TV projects calculated **Per Episode**, each phase uses a start and end episode. Episode ranges cannot overlap.

A package quantity of zero means that package is not active in the phase. Increasing the quantity multiplies the cameras and audio rows in that package for the selected range.

## Read the Results

The Media Summary shows a separate **Shoot Phase Totals** card for each phase, below the series/project storage, LTO, and media-card pool totals. The estimate uses the actual phase order, so card and shuttle reuse windows continue across phase boundaries.

The Spec Summary and PDF output identify phases and their day or episode ranges.

## Change Back to a Fixed Schedule

Turn off **variable shoot phases** to return to the normal project-wide camera and audio source workflow. Your source rows remain available in the project.
