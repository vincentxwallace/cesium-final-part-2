# Written by: Vincent Wallace
# CesiumJS Final Part 2
# Interactive Satellite Contact Planner and Image Processing Simulator
# Virginia Tech – AOE 5984 Computer-Aided Space Mission Analysis

# Project Summary
The Interactive Satellite Contact Planner and Image Processing Simulator is a CesiumJS application that visualizes spacecraft in different orbital regimes and evaluates their communication and imaging capabilities. This application is an extension of the NASA LEO Spacecraft Contact Planner originally developed for a Computer-Aided Space Mission Analysis course at Virginia Tech. The user can search for spacecraft from a local database, obtain corresponding 3D models automatically, and evaluate contact opportunities and maximum achievable bitrates with 19 ground stations. The user can also evaluate the ground sample distance (GSD), camera footprint, and onboard image processing capabilities of a selected LEO spacecraft. The purpose of this application is to perform these mission analyses within a single visualization rather than having to perform the calculations individually.

# Project Narrative
## Overview
The three spacecraft initially displayed are the ISS, NASA Swift Observatory, and NASA Terra. Additional spacecraft can be added or removed using the upper-left panel. The default simulation covers a 24-hour period starting on October 23, 2026 at 12:00:00 UTC and runs at 10 times real time. Dashed teal lines connect each spacecraft to its closest visible ground station. Clicking a spacecraft displays its orbital data, contact statistics, and current communication link information. The Camera and Image Processing menu allows the user to select a loaded LEO spacecraft, adjust imaging parameters, and visualize the acquisition and processing of image frames.

## Project Goal
One of the main results from the original application was that the NASA Swift Observatory had no contact opportunities with the Virginia Tech ground station. This demonstrated how the location of a ground station, along with the inclination and altitude of a spacecraft, can affect its geometric visibility. One of the main goals of this application was to expand upon this analysis by incorporating a global network of ground stations and evaluating how much data could potentially be transmitted per second during a contact opportunity. Another goal was to evaluate how camera characteristics and onboard processor speed affect the size of captured images and the rate at which they can be processed.

## Development
The application obtains orbital elements from active.json, a local catalog derived from CelesTrak and obtained through Satvisor [1,2]. The searchOrbitalData() function searches this catalog by spacecraft name or NORAD ID. Live CelesTrak retrieval was removed to reduce code complexity and avoid relying on its availability. The findModel() function checks for a local NASA model [3-5] before searching the Satvis model manifest by NORAD ID [6]. The modelAvailable() function checks the GLB header and file length. If a corresponding model can't be obtained, a generic NASA CubeSat model is used [7], followed by a colored point if necessary. The original Virginia Tech ground station was replaced by 19 approximate KSAT ground station locations [8]. The elevation mask, communication parameters, and simulation starting date and time can be changed by the user. Collapsible menus prevent the control panel from taking up too much of the application window.

For Part 2, the GSD and tile processing methods developed in Assignments 6 and 7 were incorporated into the application. The imaging calculations use the existing spacecraft position and simulation clock, rather than a separate orbital model. The user can adjust the detector pixel size, pixel count, focal length, operation count per tile, processor speed, and number of tiles.

## Result
During development, Landsat 9 was successfully added to the simulation, and its shared spacecraft model was retrieved from Satvis. The application calculates the total amount of time that a spacecraft is visible to at least one ground station. The selected ground station and maximum achievable bitrate are updated throughout the simulation. It should be noted that these results are theoretical approximations based on two-body orbital propagation and idealized communication parameters, rather than actual scheduled communication opportunities. The application now also displays a yellow camera footprint and simulates the capture of image tiles in violet, which turn blue as they are processed. These results represent a hypothetical nadir-pointing camera and do not necessarily correspond to the actual sensor or processor specifications of the selected spacecraft.

## Next Steps
One future improvement would be replacing the two-body Keplerian orbital model with SGP4 to obtain more accurate orbital trajectories. Another potential improvement would be assigning different communication parameters to individual spacecraft and ground stations. Another improvement would be accounting for onboard data storage and estimating how much processed imagery can be transmitted during each contact opportunity.

# Architecture
The application consists of an HTML file containing JavaScript and CSS, a local orbital database, and a folder containing spacecraft models. CesiumJS is used to visualize the spacecraft, trajectories, ground stations, communication links, camera footprints, and image tiles. Figure 1 illustrates the architecture of the updated application.

![Application architecture](Figures/architecture.png)

Figure 1. Architecture of the Interactive Satellite Contact Planner and Image Processing Simulator.

## Orbital Propagation
The prepareOrbit() function approximates the semi-major axis from mean motion and adjusts mean anomaly to correspond to the starting simulation time. The orbital period is calculated from the semi-major axis using Kepler's third law. The solveKepler() function uses Newton-Raphson iteration to calculate eccentric anomaly from Kepler's equation. The KeplerToECI() function then calculates the ECI-components of the spacecraft position. These are transformed into ECEF-components using eciToCesium() and the sidereal angle calculated from getSiderealAngle(). Positions are stored in 60 second intervals using Cesium.SampledPositionProperty(), and fifth-degree Lagrange polynomial interpolation produces smooth spacecraft movement. Epoch warnings indicate when the simulation time is far from the orbital epoch.

## Ground Station and Communication Analysis
The satElevationAndRange() function uses satellite.js [9] to calculate slant range and elevation from the spacecraft position and ground station coordinates. The bestStation() function selects the station with the shortest slant range that satisfies the elevation mask. The contacts() function evaluates visibility every 30 seconds and uses linear interpolation to approximate contact window boundaries. Overlapping contacts are not counted twice. The computeMaxBitrate() function uses the free-space path loss equation to calculate received signal power from the communication parameters. Receiver noise power is calculated from the noise spectral density and bandwidth. The signal-to-noise ratio is used in Shannon's capacity equation to calculate the maximum achievable bitrate. The transmitter line loss and atmospheric loss are assumed to be -1 dB and 0 dB, respectively. The updateLinks() function updates the selected ground station and bitrate on each clock tick. If no station satisfies the elevation requirement, the bitrate is zero. The user-defined communication parameters apply to all loaded spacecraft and are not necessarily their actual radio specifications.

## Camera Footprint and Image Processing
The footprintAt() function calculates the spacecraft altitude above the WGS84 ellipsoid and the GSD by multiplying the altitude by the detector pixel size and dividing by the focal length. The footprint width and height are calculated by multiplying the GSD by the corresponding pixel counts. The footprint is oriented along the ground track using neighboring spacecraft positions. The computeFootprint() function stores the most recent calculation so that the visualization and information panel can use the same results.

The capture interval is approximated by dividing the along-track footprint length by the ground track speed. The captureFrame() function divides each captured frame into a grid of tiles. The processing time per tile is calculated by dividing the operation count per tile by the processor's GOPS, and the processing time per frame is the tile processing time multiplied by the number of tiles. The updateTileProcessing() function changes the color of the tiles from violet to blue as processing is completed in simulation time. If the processing time per frame exceeds the capture interval, the processor cannot keep up with image acquisition at that cadence.

## CesiumJS Features
Time dynamic data is demonstrated through spacecraft animation, communication links, and image tile processing. Geospatial analysis is demonstrated through contact, slant range, GSD, and camera footprint calculations, and advanced camera control through tracking, zoomTo(), flyTo(), and lookAt() [10,11]. Asynchronous functions and try/catch statements are used to handle unavailable orbital data and model resources. Invalid imaging inputs are rejected, and the number of displayed tiles is limited to reduce computational demand.

# Supporting Documents
## Usage
Store final-part-2.html and active.json in the same project directory, along with the Models folder containing the ISS, Swift, Terra, and generic GLB files. Enter a valid Cesium ion access token in the HTML. From the project directory, start a local server:

```bash
python -m http.server 8000
```

Open http://localhost:8000/final-part-2.html. Use the upper-left panel to add spacecraft, adjust simulation and communication parameters, and control the camera. Select a spacecraft to view its orbital and communication information. To perform imaging analysis, select a loaded LEO spacecraft in the Camera and Image Processing menu, adjust the desired parameters, and click Apply Imaging Parameters. Enable Show camera footprint and Capture and process tiles as needed. Clear Frames removes the imaging history without restarting the orbital simulation.

## Application Demonstration
A working demonstration of the Interactive Satellite Contact Planner and Image Processing Simulator is publicly available through GitHub Pages and can be accessed using the following link:

[Interactive Satellite Contact Planner and Image Processing Simulator](https://vincentxwallace.github.io/cesium-final-part-2/final-part-2.html)

## Supporting Visuals

Figures 2–5 illustrate the original contact planning capabilities retained in Part 2, while Figure 6 illustrates the imaging and onboard processing capabilities incorporated into the updated application.

![Overall application interface](Figures/overview.png)

Figure 2. Overall application interface and KSAT ground station network.

![Landsat 9 spacecraft](Figures/landsat9.png)

Figure 3. Landsat 9 with its automatically retrieved spacecraft model.

![Active communication link](Figures/communication.png)

Figure 4. Active communication link between NASA Terra and the KSAT ground station in Singapore, along with the maximum achievable bitrate.

![Different orbital regimes](Figures/orbital_regimes.png)

Figure 5. Orbital trajectories of the ISS (LEO), NAVSTAR 43 (MEO), and GOES 16 (GEO).

![Camera footprint and image processing](Figures/tile_processing.png)

Figure 6. Camera footprint visualization and onboard image tile processing for NASA Terra, along with the corresponding GSD, footprint dimensions, and processing statistics.

# Part 2 Addendum

## Cesium Certification Feedback
As of December 15, 2026, feedback has not yet been received from the Cesium team regarding the Part 1 submission. As a result, three improvements were incorporated into the application for Part 2 of the final.

## Improvements and Motivation

1. Ground sample distance calculations: GSD calculations were incorporated to allow the user to evaluate how spacecraft altitude and camera characteristics affect image resolution. This is useful when determining whether a hypothetical camera can achieve the desired ground resolution for a mission.

2. Camera footprint visualization: A dynamic camera footprint was added to allow the user to visualize the area of the Earth's surface that can be imaged at a given time. This was incorporated because GSD alone does not indicate the total area captured by the camera.

3. Onboard image capture and tile processing: Captured frames are divided into tiles and processed at a rate determined by the user-defined operation count and processor speed. This was incorporated to allow the user to evaluate whether the onboard computer can process imagery as quickly as it is captured.

These improvements expand the application from contact planning to the analysis of image acquisition and onboard processing while retaining its original communication analysis capabilities.

# References
[1] CelesTrak. (n.d.). General perturbations orbital data. https://celestrak.org/NORAD/elements/
[2] Satvisor. (n.d.). Satvisor data repository, active satellite catalog [JSON data]. https://github.com/satvisorcom/satvisor-data — local snapshot used in this application contains orbital epochs from October 2026. Catalog file: https://raw.githubusercontent.com/satvisorcom/satvisor-data/master/celestrak/json/active.json
[3] National Aeronautics and Space Administration. (n.d.). Swift [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/swift/
[4] National Aeronautics and Space Administration. (n.d.). International Space Station (ISS) (B) [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/international-space-station-iss-b/
[5] National Aeronautics and Space Administration. (n.d.). Terra [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/terra/
[6] Flowm and contributors. (n.d.). Satvis 3D models [Model repository]. https://github.com/Flowm/satvis-3d-models — individual model authors and licenses are recorded in the repository manifest.
[7] National Aeronautics and Space Administration. (n.d.). CubeSat 2 RU Generic [3D spacecraft model]. NASA Science. https://science.nasa.gov/3d-resources/cubesat-2-ru-generic/
[8] Kongsberg Satellite Services. (n.d.). The KSAT global ground station network. https://www.ksat.no/ground-network-services/the-ksat-global-ground-station-network/
[9] satellite.js contributors. (n.d.). satellite.js [JavaScript library, version 5.0.0]. https://github.com/shashwatak/satellite-js
[10] Cesium. (n.d.). Build a flight tracker [CesiumJS tutorial]. https://cesium.com/learn/cesiumjs-learn/cesiumjs-flight-tracker/
[11] Cesium. (2024, August 1). Becoming a Cesium Certified Developer. https://cesium.com/blog/2024/08/01/becoming-a-cesium-certified-developer/
