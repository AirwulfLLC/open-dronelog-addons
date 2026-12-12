# Open DroneLog Add-ons

Optional add-ons for **Open DroneLog**, the free desktop program that keeps and analyzes your drone flight logs. Each add-on gives Open DroneLog a new tab for a kind of drone work that is not part of the free program.

| Add-on | What it adds | Installer file |
|---|---|---|
| **Thermal Analysis Studio** | A **Thermal** tab: temperature isolation of a thermal (radiometric) drone photo, hot and cold spot detection, heat-flow modelling and inspection reports, an analysis boundary, side-by-side image documentation, temperature exports and claim packages, and a map of where the pictures were taken | `OpenDroneLog-Thermal-Addon_<version>_x64-setup.exe` |
| **Photogrammetry** | Sold together with the 360 Panorama Studio, one license for both. A **Photogrammetry** tab: one library for survey photos, videos and Agisoft Metashape outputs, with measuring tools and survey reports, terrain tools on an elevation model (hillshade, contours, elevation profiles, stockpiles, change between two surveys), large orthomosaics viewed down to their own pixels, a 3D view of point clouds, 3D models, laser scans and Gaussian splat scenes, map files drawn over an orthomosaic, orthomosaic export as JPEG, GeoTIFF, KMZ or HTML map, linework export, volume tickets and claim packages, and a map of where the pictures were taken | `OpenDroneLog-Photogrammetry-Addon_<version>_x64-setup.exe` |
| **360 Panorama Studio** | Sold together with Photogrammetry, one license for both. A **360 Pano** tab: the photos of one drone hover stitched into one 360-degree photo, with mark-ups drawn on the photos, a viewer to look around in, a starting view you choose, exports as a 360 JPEG and as a web page that opens in any browser, and a map of where the capture sets were taken | `OpenDroneLog-Panorama-Addon_<version>_x64-setup.exe` |

The add-ons are made by Airwulf, LLC. They are not part of, or endorsed by, the original Open DroneLog project.

**Contents**

- [What's new in 1.1.7](#whats-new-in-117)
- [What was new in 1.1.6](#what-was-new-in-116)
- [What was new in 1.1.5](#what-was-new-in-115)
- [What was new in 1.1.4](#what-was-new-in-114)
- [What was new in 1.1.3](#what-was-new-in-113)
- [What was new in 1.1.2](#what-was-new-in-112)
- [What was new in 1.1.1](#what-was-new-in-111)
- [What was new in 1.1.0](#what-was-new-in-110)
- [What was new in 1.0.2](#what-was-new-in-102)
- [What was new in 1.0.1](#what-was-new-in-101)
- [Before you start](#before-you-start)
- [Install an add-on, step by step](#install-an-add-on-step-by-step)
- [Activate your license](#activate-your-license)
- [Update an add-on](#update-an-add-on)
- [After you upgrade Open DroneLog itself](#after-you-upgrade-open-dronelog-itself)
- [Turn off or remove an add-on](#turn-off-or-remove-an-add-on)
- [Troubleshooting](#troubleshooting)
- [Help with the add-ons](#help-with-the-add-ons)
- [Licenses](#licenses)

---

## What's new in 1.1.7

This release brings **Thermal Analysis Studio 1.1.7**, **Photogrammetry 1.1.7** and **360 Panorama Studio 1.0.7**. All three are built for **Open DroneLog 3.4.0**. If you already have an earlier version, get the new one as described in [Update an add-on](#update-an-add-on). The update also brings your Open DroneLog program to build 11. It includes everything of 1.1.6, listed in the next section.

**Photogrammetry: a 3D view**

A point cloud or a 3D model in the Photogrammetry library now opens in a 3D view instead of a card; the Thermal tab keeps the card. The file is read on your PC each time you select it, and nothing is stored. See [3D view: point clouds and models](HELP.md#model-viewer).

- **Turn, move, zoom.** Drag to turn the file, drag with the right mouse button (or hold Shift) to move it, turn the wheel to zoom. Colour it by its own colours, by **Height** or **Plain**, set the **Point size**, switch the up axis, and click **Save as picture** to put the view into the library for a report. A point cloud above 2,000,000 points is thinned evenly, and a line says so. See [Opening and moving](HELP.md#model-viewer-opening-and-moving).
- **More file types.** New are `.stl`, `.glb` and `.gltf` models, `.xyz` and `.pts` text point files, `.e57` laser scans and Gaussian splat scenes (`.splat`, or a PLY of splats). LAS, LAZ, PLY and OBJ files open in the 3D view as well. An E57 file is shown with all its scans together, each placed as the file records it; the panorama pictures inside an E57 are not read. A splat scene is drawn as **Splats** or as **Points**, and above 3,000,000 splats it is thinned. A glTF must carry its data inside the file. See [Before you start](HELP.md#model-viewer-before-you-start).
- **Textures.** A GLB or glTF model that carries JPEG or PNG pictures inside the file is drawn with them (**Texture**). Only the base colour picture of a material is drawn, and OBJ, PLY and STL models are drawn without pictures. See [Colours and point size](HELP.md#model-viewer-colours-and-point-size).
- **Measuring.** Click **Measure** and then two points: the result gives the distance, the horizontal distance and the height difference. A 3D file does not say whether it is in metres or feet, so you choose the **File unit**; without one the numbers are the file's own. One measurement is shown at a time and it is not stored, but **Save as picture** saves it with the view. See [Measuring](HELP.md#model-viewer-measuring).
- **Thumbnails.** Once a 3D file has been opened in the 3D view and all of it is drawn, its row in the library shows a small picture of that view.

**Photogrammetry: map files over an orthomosaic**

- **Overlays.** A GeoJSON, KML, KMZ, GPX or DXF file can be imported, and the new **🗂 Overlays** window draws its points, lines and outlines over an orthomosaic or an elevation model that has a georeference, up to 8 files at once. **Add as markings** turns the outlines into **Areas**, which measure their area and perimeter, and the lines into strokes without a length; points are not added, and at most 200 outlines and lines are added at once. **Take back** removes them again. For a KML, KMZ, GPX or GeoJSON file the picture must be in WGS 84 / UTM or in WGS 84 longitude / latitude; a DXF file is taken to be in the picture's own map coordinates. See [Vector overlays](HELP.md#overlays).
- **Orthomosaics on the map.** In the **🗺 Map** window a box **Orthomosaics** draws the listed georeferenced orthomosaics under the dots, at most four. See [Orthomosaics](HELP.md#photo-map-orthomosaics).
- **Transparent border.** The GeoTIFF, KMZ and HTML map exports have a box **Make the border transparent**. It turns the black or white fill around a Metashape orthomosaic into see-through pixels, so a GIS, Google Earth or a web page shows the map under it. See [Making the border transparent](HELP.md#full-resolution-making-the-border-transparent).

**Photogrammetry: more terrain tools**

- **Areas.** The **⛰ Terrain** window lists every **Area** of the picture with its plan area, its lowest, highest and mean height, its mean slope and the share of it that has no data, and writes the table as a CSV file. See [Areas](HELP.md#terrain-areas).
- **Stockpiles.** **Find stockpiles** outlines the mounds that stand above the ground around them, and **Add as areas** turns the outlines into Areas with a volume. The program outlines everything that stands up, a building or a parked truck too, so check every outline. Pits are not found. See [Stockpiles](HELP.md#terrain-stockpiles).
- **Align.** Two surveys of the same ground rarely sit exactly on top of each other. **Align** in the **Change** section estimates the shift to the east, to the north and in height from the ground that did not change, and removes it. **Save aligned model…** writes the moved model as a new GeoTIFF into the library. It is a shift and a height, nothing else: no rotation, tilt or change of scale. See [Aligning the two models](HELP.md#terrain-aligning-the-two-models).

**Thermal and Photogrammetry: band files, ground pictures and ZIP import**

- **Merge bands.** **Merge bands…** stacks 2 to 16 TIFF files of one band each, as some cameras and Metashape exports give them, into the one multiband file the vegetation indices start from. The program does not line the pictures up: use files that your photogrammetry program has exported aligned. See [Merging band files](HELP.md#thermal-vegetation-merging-band-files).
- **Ground picture.** **Export ground picture…** in the **🗺 Map** window stretches one photo, taken within 15° of straight down, onto flat ground and writes it as a GeoTIFF or as a JPEG with a world file. The photo needs a position, a height and a compass heading. Expect the picture to be off by several metres and a few degrees: do not use it for a measurement you hand over without checking it against known points. See [Exporting a ground picture](HELP.md#photo-map-exporting-a-ground-picture).
- **ZIP import.** A `.zip` of importable files can be picked or dropped. In the 360 Pano tab it can only be dropped. It is unpacked and imported like a folder under the ZIP's name, after the program asks once, with at most 5,000 files three folders deep; its temporary copy is removed again. A password-protected ZIP is refused. See [Photogrammetry: getting started](HELP.md#photo-start-steps).

**All three add-ons: tags**

- **Tags.** Put your own words on pictures, such as `roof` or `re-shoot`: on one picture in its **Tags** line, or on many at once with **Tag…**. In the Thermal and Photogrammetry tabs the library filter shows a button for each tag, and a click lists only the pictures that carry it. A picture takes at most 20 tags. In the 360 Pano tab only **Tag…** is offered, for the photos ticked on the **Photos** tab; finished 360s cannot be tagged. See [Tags](HELP.md#tags).

**The program**

- **Build 11.** The bottom of the sidebar now reads **Open DroneLog Airwulf 3.4.0 (build 11)**.

---

## What was new in 1.1.6

Version 1.1.6 of Thermal and Photogrammetry and 1.0.6 of 360 Panorama Studio brought the following, with the program's build 10. All of it is part of 1.1.7.

**All three add-ons: a map of your pictures**

A new **🗺 Map** button in the library opens a window that shows where the listed pictures were taken, as dots on a map, over the paths of the flights they belong to. Everything is worked out on your PC. See [Map: pictures, flight paths and the camera clock](HELP.md#photo-map).

- **Pictures and flights together.** Each picture is matched to a flight by the time the camera wrote into it, and by its position when it has one. A click on a dot selects the picture in the library. A picture that has no position of its own is placed where the drone was at that moment and drawn as a ring. In the 360 Pano tab a dot is a capture set or a finished 360. The flight logs have to be imported in the **Flights** tab; at most 8 flight paths are drawn at once. See [How a picture finds its flight](HELP.md#photo-map-how-a-picture-finds-its-flight).
- **Camera clock.** A camera set to local time, or one whose clock has drifted, fits no flight. **Find offset** works out the correction from pictures that have a position (at least 3, from one camera, two of them 60 m or more apart), or you choose the time zone and the seconds yourself; **Apply** stores it with the listed pictures. See [The camera clock](HELP.md#photo-map-the-camera-clock).
- **Footprints.** A box draws the ground each drone photo covers, from its altitude above take-off, camera pitch, heading and focal length, on flat ground. See [Footprints](HELP.md#photo-map-footprints).
- **Geotagged copies.** **Export geotagged copies…** writes a folder with copies of the JPEG pictures that had no position, the latitude and longitude from the flight log added, and a CSV file that lists every picture with its times, position, flight and checksums. The pictures in your library are never changed. The copies carry no altitude, heading or time stamp, and a position placed by time alone is only as good as the camera clock. This export needs the Thermal or the Photogrammetry add-on to be licensed. See [Exporting geotagged copies](HELP.md#photo-map-exporting-geotagged-copies).

**Photogrammetry: large orthomosaics and new exports**

- **Full-resolution view.** A colour orthomosaic larger than its preview can now be zoomed in until one screen pixel shows one pixel of the raster. The first time a picture is opened it is prepared in the background (a line at the bottom left shows the progress), after that it is sharp at once. Elevation models and multispectral rasters keep the preview. See [Viewing an orthomosaic at full resolution](HELP.md#full-resolution-viewing-an-orthomosaic-at-full-resolution).
- **Large TIFF files.** A `.tif` or `.tiff` between 2 GB and 64 GB can be imported; it is copied and checked piece by piece. A multispectral raster of that size is refused. See [Importing a large TIFF](HELP.md#full-resolution-importing-a-large-tiff).
- **GeoTIFF, KMZ and HTML map.** **🗺 Export orthomosaic…** has a **Format** choice: the JPEG with its world file as before, a **GeoTIFF** at full resolution with its coordinate system, a **KMZ** that lays the picture on the ground in Google Earth, or an **HTML map**, one file that opens in any browser without a network connection. KMZ and HTML map can carry your markings and are limited to 6000 pixels on a side. See [Exporting a GeoTIFF, a KMZ or an HTML map](HELP.md#full-resolution-exporting-a-geotiff-a-kmz-or-an-html-map).
- **Free disk space.** The pieces for the full-resolution view take disk space of the same order as the orthomosaics. The **Add-ons** window shows the total, and **Free disk space** deletes them; they are made again when a picture is opened.

**Thermal: index raster as a GeoTIFF**

- A computed vegetation index can be exported with **Export GeoTIFF…** in the **Analysis** panel: the index values as decimals, with the coordinate system of the raster it was computed from. See [Exporting a vegetation index](HELP.md#full-resolution-exporting-a-vegetation-index).

**All three add-ons: thumbnails**

- The library shows a small picture of every photo, orthomosaic, elevation model and 360 instead of an icon. Videos, 3D files and documents keep their icon.

**The program**

- **Build 10.** The bottom of the sidebar read **Open DroneLog Airwulf 3.4.0 (build 10)**.

---

## What was new in 1.1.5

Version 1.1.5 of Thermal and Photogrammetry and 1.0.5 of 360 Panorama Studio brought the following, with the program's build 9. All of it is part of 1.1.7.

**Photogrammetry: terrain tools**

A new **⛰ Terrain** button in the toolbar, after **🧮 Material Takeoff**, opens a window that works on the elevation model (DEM) paired with the selected picture: an orthomosaic whose DEM is in the library, or the elevation model itself. Everything is computed on your PC. Nothing is stored on the picture, and the window's drawings show only while it is open. See [Terrain tools](HELP.md#terrain).

- **The ground as a picture.** **Hillshade** lights the ground from the north-west so slopes and ridges show; **Elevation colours** adds a colour ramp from low to high ground, with the low and high elevation in your altitude unit. **Save as picture** puts the view in the library as a PNG, from where it can go into a report. See [The ground as a picture](HELP.md#terrain-the-ground-as-a-picture).
- **Contours.** Tick **Show** and set the **Interval**; every fifth line is drawn thicker. While the contours are shown, **📐 Export linework…** offers a **Contours** box: the lines go into the DXF file on the layer `CONTOUR` (as 3D lines at their elevations when the file is in a map or local frame; flat in a Pixels frame), and into the GeoJSON and ODL XML files with their elevation. See [Contours](HELP.md#terrain-contours).
- **Elevation profile.** Pick any line you drew on the picture (a measurement, a slope, a line, an arrow, an angle, a curve or a freehand line) under **Profile along** and get a chart of distance against elevation, with a gap where the model has no data. **Export CSV…** writes the samples; **Save as picture** puts the chart in the library. See [Elevation profile](HELP.md#terrain-elevation-profile).
- **Change between two surveys.** Choose an **Earlier model** of the same ground and the **Change** view shows later minus earlier: blue where the ground went down (cut), red where it came up (fill). Each **Area** on the picture gets a row with **Fill**, **Cut** and **Net** volume. The two models must be in one coordinate system; they are not aligned automatically, and the figures carry no plus-or-minus and are not part of the volume ticket or the reports, so use them as a check. See [Change between two models](HELP.md#terrain-change-between-two-models).

**Licenses**

- **Deactivate this PC** The button is now also offered for a license that is registered to this computer but no longer usable here, for example one that reads **License no longer valid**. If the licensing service no longer accepts the license, the confirmation says so, and **Deactivate** removes the license from this computer; when the service refuses the request, a message says that it may still list this computer. If the service cannot be reached, nothing is removed yet. See [Deactivating this computer](HELP.md#addon-license-deactivating-this-computer).

**The program**

- **Build 9.** The bottom of the sidebar read **Open DroneLog Airwulf 3.4.0 (build 9)**.

---

## What was new in 1.1.4

Version 1.1.4 of Thermal and Photogrammetry and 1.0.4 of 360 Panorama Studio brought the following, with the program's build 8. All of it is part of 1.1.7.

**Prices**

- **Photogrammetry and 360 Panorama Studio: one license for both.** One subscription at **$4.99 a month or $40 a year** opens both add-ons. The **Buy** buttons of both add-ons buy it, and a line under them says so. Install both add-ons and enter the key once. The Thermal Analysis Studio keeps its own license at the same price. See [Activate your license](#activate-your-license).
- **Already a subscriber?** A Photogrammetry or 360 Panorama Studio license you bought before keeps working for its own add-on, at its price, until you cancel it.

**The program**

- **Build 8.** The bottom of the sidebar read **Open DroneLog Airwulf 3.4.0 (build 8)**. A license that opens two add-ons shows its state (for example **License no longer valid**) on both of them, and a reminder about it can be closed for one add-on without hiding it for the other.

---

## What was new in 1.1.3

Version 1.1.3 of Thermal and Photogrammetry and 1.0.3 of 360 Panorama Studio brought the following, with the program's build 7. All of it is part of 1.1.7.

**360 Panorama Studio**

- **Better seams on a tripod.** When the lens sits a little off the point of rotation, the stitch now allows for it, so the ground lines up across the seams. *A pole or a person close to the camera may still show a seam depending on the orientation of the picture set. See [Stitching a 360](HELP.md#panorama-stitch).
- **Better matching.** A photo that shares too little detail with its neighbours is now turned the same way as the matched photos next to it, so it helps to fit seamlessly in the 360 view. See [Reading the result](HELP.md#panorama-stitch-reading-the-result).
- **Photos with a camera file.** Photos without camera angles, for example from a camera rig, can get them from a `.sfm` camera file (the plain-text kind or others). Pick or drop the photos and the file together. A camera file does not say where north is. See [Photos with a camera file](HELP.md#panorama-start-photos-with-a-camera-file).

**Libraries (all three studios)**

- **Folders in the library.** A folder you import keeps its structure: the folder is a 📁 row with its subfolders under it. Click a folder row to collapse or open it. The 🗑 at the end of a folder row deletes the folder's pictures from the library after the usual verification; the files on your card or disk are not touched. See [Import folder](HELP.md#claim-package-import-folder).
- **Folder imports go to the right studio.** **📂 Import folder…** reads each photo's time, position, heading and size first, then sends 360 capture sets and folders with a `.sfm` camera file to **360 Pano**, thermal pictures to **Thermal** and other photos to **Photogrammetry**, whichever studio you import from (videos go to Photogrammetry only from the 360 studio). The verification tells you how many files go where before anything is imported. A studio whose add-on is not installed, switched on and licensed receives nothing. See [Import folder](HELP.md#claim-package-import-folder).
- **Drop folders.** You can drop folders on a studio window: they are imported the same way.

**The program**

- **Build 7.** The bottom of the sidebar now reads **Open DroneLog Airwulf 3.4.0 (build 7)**.

---

## What was new in 1.1.2

Version 1.1.2 of Thermal and Photogrammetry and 1.0.2 of 360 Panorama Studio brought the following, with the program's build 6. All of it is part of 1.1.7.

**Prices**

- **One price for every add-on: $4.99 a month or $40 a year.** See [Activate your license](#activate-your-license).

**Thermal, Photogrammetry and 360 Pano**

- **Text size.** Choose **Text** `Small`, `Medium` or `Large` next to **┄ Dashed** to size every label and text on the picture: on screen, in exported pictures and in reports. The marks keep their size. See [Draw annotations](HELP.md#annotate-draw-annotations).
- **File types.** Every imported file gets one type, such as `Thermal image`, `Geo photo`, `Orthomosaic`, `Elevation model`, `Point cloud` or `3D model`, shown under its name and as a filter chip. A radiometric picture imported in the Photogrammetry or 360 tab goes to the Thermal Studio when the Thermal add-on is installed, switched on and licensed. See [File types](HELP.md#photo-start-file-types).

**Thermal**

- **The area of an analysis boundary.** Tick **Calculate area** beside an outline to get its area without drawing it again. It counts in the picture total, takes materials and goes into reports. See [Calculate the area](HELP.md#thermal-boundary-calculate-the-area).

**Measuring (Thermal and Photogrammetry)**

- **The picture total moved.** It now shows on the picture under the zoom buttons, and as the first line of the **🧭 Scale** and **🧮 Material Takeoff** windows. See [The Scale window rows](HELP.md#measure-tools-the-scale-window-rows).

**Photogrammetry**

- **Elevation models by name or by choice.** Public elevation products (for example SRTM, NASADEM or abstract tile) are now recognised by name. Any other one-band height raster can be marked with the **Elevation model** box on its row. See [Pair the elevation model](HELP.md#measure-elevation-pair-the-elevation-model).

**AI**

- **The Chat key for the add-ons.** A key you type in the **Chat** tab under **Connection** is also filled in for the add-ons, under the provider its address belongs to (OpenAI, Claude or Gemini). A different key you set in Settings stays. See [AI provider keys](HELP.md#thermal-anomalies-ai-provider-keys).

**Security and backups**

- **Keys protected on this computer.** The license files and the add-ons' own AI keys are now stored protected for your Windows account. Copied to another PC or account they cannot be read: enter the key again there.
- **Chat links.** A link written by the AI in the **Chat** tab now opens only after you confirm, and the question names its site.
- **Manage subscription** now signs you in with a code that Stripe sends to the e-mail address you paid with; no key is needed. The thank-you page shows your key for 30 days after payment.
- **Customer data encryption** stores its data in a newer form. An encrypted backup made before this version restores its client list only after you switch encryption off first. See [Backups](HELP.md#customer-encryption-backups).
- Fixes in backup and restore, the library and the encrypted customer data.

---

## What was new in 1.1.1

Version 1.1.1 of Thermal and Photogrammetry and 1.0.1 of 360 Panorama Studio brought the following. All of it is part of 1.1.7.

**Measuring and take-offs (Thermal and Photogrammetry)**

- **Scale and Material Takeoff open as windows.** **🧭 Scale** and **🧮 Material Takeoff** now open as windows over the picture, not as strips above it. Drag a window by its title bar and resize it at its bottom-right corner. Once you have moved or resized it, it opens at that place and size again. See [Giving a picture a scale](HELP.md#measure-scale-steps) and [Material take-offs](HELP.md#materials-takeoff-steps).
- **A total for each picture.** One line adds up the picture's areas and volumes that have a value, for example `Picture total: 2 areas 1240 m² ± 12 m²`. It shows under the picture and in both windows. Note: Areas that overlap are counted twice. See [The Scale window rows](HELP.md#measure-tools-the-scale-window-rows).
- **Copy a setting to other areas.** **⇉ others…** copies an area's height above the reference plane, its volume setting or its take-off to the areas you tick. See [The Scale window rows](HELP.md#measure-tools-the-scale-window-rows), [Volume inside an area](HELP.md#measure-elevation-volume-inside-an-area) and [Material take-offs](HELP.md#materials-takeoff-steps).
- **A default roof pitch.** A roofing material with no pitch chosen is no longer skipped. It is worked out at 6:12, and a note says so. The default is a guess: choose the real pitch. See [Material take-offs](HELP.md#materials-takeoff-steps).
- **Totals in reports.** Reports now add up areas. The measurements table gets a total area line, the materials table gets one for the rows that came from an area, and a Thermal report's measurements line adds the sum when a picture has two or more areas. Perimeters are listed only when you tick **Include perimeters**. See [In the report](HELP.md#measure-tools-in-the-report) and [Take-offs in the report](HELP.md#materials-takeoff-in-the-report).

**360 Panorama Studio**

- Version 1.0.1 has one fix: a photo whose data gives an impossible focal length can no longer slow a stitch down.

**The program**

- **Build 5.** The bottom of the sidebar now reads **Open DroneLog Airwulf 3.4.0 (build 5)**.
- **Backups.** A backup that fails leaves no partial file behind.
- Fixes in backup and restore, profile passwords, the flight list, weather, bulk delete and the import of CSV logs saved by Excel.

---

## What was new in 1.1.0

Version 1.1.0 of Thermal and Photogrammetry brought the following, together with the first version (1.0.0) of a new add-on, the **360 Panorama Studio**. All of it is part of 1.1.7.

**New add-on: 360 Panorama Studio**

- A **360 Pano** tab turns the photos of one drone hover into one 360-degree photo. You import the photos, the studio groups them into sets and shows how much of the sphere they cover, and **Stitch 360** joins them. See [360 Panorama Studio: getting started](HELP.md#panorama-start) and [Stitching a 360](HELP.md#panorama-stitch).
- The photos use the camera angles the drone writes into them. DJI photos have them (check your software to be sure).
- Draw on the photos to point something out: the mark-ups show on the 360. A photo that does not render correctly when stitched can be left out with **Leave out of 360**; the choice lasts until you close the program. See [Mark up a photo](HELP.md#panorama-start-mark-up-a-photo) and [Leave photos out](HELP.md#panorama-start-leave-photos-out).
- Look around the finished 360, and choose the view it opens at with **Set starting view**. See [Looking around a 360](HELP.md#panorama-export).
- Save it as a 360 JPEG with **Export 360 JPEG…**, or as one web page that opens in a web browser without an internet connection with **Export HTML viewer…**. With a licensed Photogrammetry add-on, **Save view to Photogrammetry** keeps one view as a picture for a survey report. See [Export a 360 JPEG](HELP.md#panorama-export-export-a-360-jpeg), [Export an HTML viewer file](HELP.md#panorama-export-export-an-html-viewer-file) and [Save a view to the Photogrammetry library](HELP.md#panorama-export-save-a-view-to-the-photogrammetry-library).
- Install it like the other add-ons: see [Install an add-on, step by step](#install-an-add-on-step-by-step). After you update Thermal or Photogrammetry to 1.1.0, the **🧩 Add-ons** window lists it too, with a **Download installer…** button that opens the release page.
- Its license costs $4.99 a month or $40 a year: see [Activate your license](#activate-your-license).

**Open DroneLog 3.4.0**

- The add-ons now run in the Airwulf build of Open DroneLog 3.4.0. From the original project, 3.4.0 brings the **Chat** tab and the **External agents** section in Settings.

**AI**

- **AI tools for Chat and external agents.** While an add-on is licensed, the **Chat** tab can read your add-on data: the library, thermal figures, annotations, heat flow networks, saved reports and AI usage. So can an external agent, once you turn the server on under **Settings** → **External agents** and make a connection for it. If you allow it (for Chat in **Settings** → **AI tools**, for an agent when you make its connection), they can also propose changes, such as a new picture name, a note or report text. Open DroneLog then shows every change with its value before and after, and nothing is stored until you press **Apply**. What a tool returns is sent to the AI provider or the agent you connected; the guide lists what is never given. See [AI tools](HELP.md#ai-tools).
- **One key for Chat and the add-ons.** The AI narrative of the Thermal Studio and the `✨ AI draft` boxes of the report builders can use the Chat connection, so one key serves both. Your own Claude, OpenAI or Gemini key still works. You choose in **Settings** → **AI providers** (this section was called **AI Thermal Analysis**). See [AI provider keys](HELP.md#thermal-anomalies-ai-provider-keys).
- **AI drafts with either license.** The `✨ AI draft` boxes now work with a Thermal or a Photogrammetry license. The AI thermal analysis narrative of the Thermal Studio still needs the Thermal license.
- **Chat in the AI usage bar.** The bar now shows as soon as the Chat connection is set, and it counts each answer in the **Chat** tab too, in the month's figures under **No customer**. See [AI usage](HELP.md#ai-usage).

**Customer data**

- **Encrypt your saved clients with a password.** In **Settings** → **Customer data encryption** you can lock the saved client list, and the customer picked in the AI usage bar, behind a password. You enter it each time the program starts, and again after you switch profiles or log back in. Saved reports, pictures and exports are not encrypted; the guide lists what stays readable. Nobody can reset the password or recover the data, Airwulf included. See [Encrypting customer data with a password](HELP.md#customer-encryption).

**The program and Settings**

- **The build you run, in the sidebar.** The bottom of the sidebar now reads, for example, **Open DroneLog Airwulf 3.4.0 (build 4)**, with **Latest** or an update link beside it. See [Update an add-on](#update-an-add-on).
- **Settings.** UI updates for easier AI management. Messages now show on one line at the bottom of the Settings window.
- Fixes in profile switching, backup restore, inspection bundles and the light theme.

---

## What was new in 1.0.2

Version 1.0.2 of Thermal and Photogrammetry brought the following. All of it is part of 1.1.7.

- **Add-ons moved into Settings.** Click **Settings** in the sidebar, then **Open Add-ons**. The button next to Settings is gone. (In 1.0.1 and earlier the **🧩 Add-ons** button is still next to Settings: use it to update.)
- **AI usage.** With an AI provider key saved, a usage bar under the Thermal and Photogrammetry studios shows what your AI runs used and cost, for the customer and project you are working on and for the calendar month. A setting adds that cost to a report. See [AI usage](HELP.md#ai-usage).
- Fixes in reports, inspection bundles, the library and Settings.

---

## What was new in 1.0.1

Version 1.0.1 brought the following. All of it is part of 1.1.7.

**Thermal**

- Draw an outline with **⛶ Boundary** around the item you want to analyse. The statistics, the isotherm figures, the palette range and the AI analysis then read only inside it. See [The analysis boundary](HELP.md#thermal-boundary).
- Read every spot and ΔT mark of a picture, with its pixel position, in the **Spot readings** section of the Analysis panel. See [Spot readings](HELP.md#thermal-deliverables-spot-readings).
- Build a document with the visual and the thermal picture side by side, one page per picture, with **📄 Side-by-side…**. See [Side-by-side](HELP.md#thermal-deliverables-side-by-side).
- Export the temperature of every pixel as a TIFF or CSV file with **🌡 Export temperatures…**. See [Temperature export](HELP.md#thermal-deliverables-temperature-export).
- Link each thermal picture to its visual twin, by itself on import or with **⇄ Pair pictures**. See [Pairing thermal and visual pictures](HELP.md#thermal-start-pairing-thermal-and-visual-pictures).

**Photogrammetry**

- Export an orthomosaic as a JPG with its world file and a presentation copy with **🗺 Export orthomosaic…**. See [Exporting an orthomosaic](HELP.md#mapping-deliverables-exporting-an-orthomosaic).
- Print a numbered ticket for one measured volume with **🧾 Volume ticket…**. See [Printing a volume ticket](HELP.md#mapping-deliverables-printing-a-volume-ticket).

**Thermal and Photogrammetry**

- Search the library by name, filter it, and delete multiple pictures at once with **Select all** and **Delete selected…**. See the [Thermal library](HELP.md#thermal-start-the-asset-library) and the [Photogrammetry library](HELP.md#photo-start-the-library).
- Export the measurements and drawings of a picture as DXF, GeoJSON or ODL XML with **📐 Export linework…**. See [Exporting linework](HELP.md#mapping-deliverables-exporting-linework).
- Turn a measurement into a material order, with waste and prices, in the **🧮 Material Takeoff** strip. See [Material take-offs](HELP.md#materials-takeoff-steps).
- Hand a report over as a claim package (original pictures, portal copies and a custody sheet in one folder) with **📦 Claim package…** in the report builder. See [Delivering a claim package](HELP.md#claim-package).
- Import a whole camera folder with **📂 Import folder…**. See [Import folder](HELP.md#claim-package-import-folder).
- Put your logo, company name and Part 107 number on every report in **Settings** → **Branding**, and save clients to pick them in later reports. See [Branding your reports](HELP.md#settings-branding) and [Saving clients](HELP.md#clients).
- Some licenses are tied to one computer. Move such a license to another computer with **Deactivate this PC**. See [Licenses tied to this computer](HELP.md#addon-license-licenses-tied-to-this-computer) and [Deactivating this computer](HELP.md#addon-license-deactivating-this-computer).

---

## Before you start

Check these five things first. Each takes a minute, and together they prevent almost every install problem.

1. **A Windows 11 computer (64-bit).** The add-ons only work in the Windows desktop program. The Open DroneLog web app, Docker version and Android app cannot use them.
2. **Open DroneLog installed with its "setup.exe" installer.** Open DroneLog offers two Windows installers: a *setup.exe* (installs for your Windows account only) and an *.msi* (installs for every account on the computer). The add-ons only work with the **setup.exe** install. Step 1 below shows how to get it.
3. **The right Open DroneLog version.** Each add-on release is built for one Open DroneLog version, and its installer will not run on a newer one. The current add-ons are built for **Open DroneLog 3.4.0**. An older Open DroneLog is fine: the add-on installer brings it to 3.4.0. If you have a newer Open DroneLog, check the [Releases page](https://github.com/AirwulfLLC/open-dronelog-addons/releases) for a matching add-on release.
4. **No administrator password needed.** The add-ons install into your own Windows account, the same way Open DroneLog does.
5. **A license.** Downloading and installing the add-ons is free. A license switches their features on: **$4.99 a month or $40 a year**, cancel anytime. The Thermal Analysis Studio has its own license; **Photogrammetry and the 360 Panorama Studio share one license**, so one purchase opens both. You can install first and buy the license later from inside the program. Activating a license needs an internet connection once; for a computer that is never online, see [Offline computers](HELP.md#addon-license-offline-computers) in the help file.

> **Words used in this guide**
> - **Installer**: the `.exe` file you download and double-click to add a program to Windows.
> - **Release**: a published version of the add-ons on GitHub. Its installer files are listed under **Assets**.
> - **License key**: the code you get after buying. It switches an add-on on.
> - **Host program**: the add-ons run inside a slightly extended copy of Open DroneLog (the "Airwulf build"). The add-on installer puts it in place for you and keeps a backup of your original program. Your flights, settings and profiles are not touched.

---

## Install an add-on, step by step

Do these steps once for each add-on. If you want more than one add-on, install one, then repeat Steps 2 to 7 for each of the others.

### Step 1: Install Open DroneLog (skip if you already have it)

1. Go to the Open DroneLog releases page: https://github.com/arpanghosh8453/open-dronelog/releases
2. Find release **3.4.0** and open its **Assets** list (click **Show all assets** if the Windows files are hidden).
3. Download the file whose name ends in **`_x64-setup.exe`**. Do **not** download the `.msi` file.
4. Double-click the downloaded file and follow the installer.
5. Start Open DroneLog once to make sure it opens, then close it.

> **Already have Open DroneLog but not sure which installer you used?** Just go on to Step 2. The add-on installer checks for you and stops with a clear message if it finds the `.msi` version. In that case, uninstall Open DroneLog from Windows **Settings → Apps → Installed apps**, then install the `setup.exe` as above.

### Step 2: Download the add-on installer

1. Open this repository's latest release: https://github.com/AirwulfLLC/open-dronelog-addons/releases/latest
2. Under **Assets**, click the installer for the add-on you want:
   - Thermal: `OpenDroneLog-Thermal-Addon_<version>_x64-setup.exe`
   - Photogrammetry: `OpenDroneLog-Photogrammetry-Addon_<version>_x64-setup.exe`
   - 360 Panorama Studio: `OpenDroneLog-Panorama-Addon_<version>_x64-setup.exe`
3. Your browser saves it, usually in your **Downloads** folder.

> You can ignore the other files in the release. `addons.json` is what Open DroneLog reads to check for updates. `OpenDroneLog-Airwulf-Build_…_x64-setup.exe` is the Open DroneLog program itself in the build the add-ons run in, for a new install. The `…_base-source.zip` holds the source files of the base program, without the add-ons (see [Licenses](#licenses)). GitHub's own **Source code** links under a release hold only this page and the help file.

### Step 3: Close Open DroneLog

Close Open DroneLog if it is open. (If you forget, the installer asks: click **OK** to let it close the program, or **Cancel** to stop.)

### Step 4: Run the installer

1. Double-click the installer file you downloaded.
2. Windows may show a blue box saying **"Windows protected your PC"**. This is Windows SmartScreen, which warns about new programs it has not seen often. Click **More info**, check that the app name matches the add-on you downloaded, then click **Run anyway**.

   Only do this for an installer you downloaded yourself from the Releases page above.

### Step 5: Enter your license key (optional)

The installer opens on a **License key** page.

- **Already bought a license?** Paste the key from the purchase page into the box.
- **Not yet?** Leave the box empty. You can enter the key later inside Open DroneLog (see [Activate your license](#activate-your-license)).

Click **Install**. The installer lists each step as it works: it saves a backup copy of your original Open DroneLog program, puts the host program in place, and copies the add-on's files.

### Step 6: Finish

When the install is done, a message says the add-on is installed. Click **OK**, then **Close**.

### Step 7: Switch the add-on on in Open DroneLog

1. Start Open DroneLog.
2. Click **Settings** in the sidebar, then **Open Add-ons**.
3. Click **↻ Refresh**. The window always lists all three add-ons. The one you installed now shows its version, for example **Enabled · v\<version\>**. An add-on that is not installed shows **Not installed** and a **Download installer…** button.
4. Make sure **Enabled** is ticked.
5. Close the Add-ons window. A new **Thermal**, **Photogrammetry** or **360 Pano** tab appears in the sidebar.
6. Open the new tab:
   - If the studio opens, you are done.
   - If you see a panel headed **"… needs a license"**, follow [Activate your license](#activate-your-license).

> **Thermal add-on check:** the top of the Thermal tab should show a green **DJI Thermal SDK ready** badge. If it shows a red **DJI SDK unavailable** badge, run the Thermal installer again.

---

## Activate your license

If you entered your key in the installer, Open DroneLog activates it the next time it starts, and you can skip this section.

**To buy a license:**

1. Open the add-on's tab (or its row in the **🧩 Add-ons** window).
2. Click **Buy monthly** or **Buy yearly**. The button shows the price, for example **Buy monthly ($4.99)**. The purchase page opens in your web browser. In Photogrammetry and in the 360 Panorama Studio, the button buys the one license for both add-ons.
3. If you already have a key for another add-on, paste it into the **"Already a customer?"** box so all your subscriptions share one account. Otherwise leave it empty.
4. Click **Continue to payment** and pay by card.
5. The thank-you page shows your license key. Click **Copy** and keep the key somewhere safe: the page shows it for 30 days after payment. After that, ask for it on the licensing site's **Lost key** page.

**To activate the key:**

1. Open the add-on's tab. The lock panel shows **No license**.
2. Click **Enter license key…**, paste the key and click **Activate**.
3. The lock panel disappears and the studio opens. In the **🧩 Add-ons** window, the add-on's row now reads **Licensed until \<date\>**.

Subscriptions renew by themselves. To change your card, see invoices or cancel, click **Manage subscription** in the add-on's row. A Thermal key opens only the Thermal Analysis Studio. A Photogrammetry + 360 Panorama Studio key opens both of those add-ons: install both and enter the key once. A Photogrammetry or 360 license bought before the two were sold together opens only its own add-on.

**No internet on this computer?** The thank-you page also has a **Download license file** button. Download the file on a computer with internet, carry it over (for example on a USB stick), and click **Import license file…** on the lock panel or in the **🧩 Add-ons** window. See [Offline computers](HELP.md#addon-license-offline-computers).

**Refresh:** click **Refresh** on the lock panel or in the add-on's row to check the license again, for example after the computer is back online.

**To move a license to another computer:** some licenses are tied to the computer they were activated on. For such a license, the lock panel and the add-on's row show a **Deactivate this PC** button.

1. On the old computer, click **Deactivate this PC**.
2. Click **Copy** to keep the key, then click **Deactivate**.
3. On the new computer, activate the key as above.

See [Licenses tied to this computer](HELP.md#addon-license-licenses-tied-to-this-computer) and [Deactivating this computer](HELP.md#addon-license-deactivating-this-computer).

The help file has the full details, including offline computers and renewal warnings: [Buying, activating and renewing an add-on license](HELP.md#addon-license).

---

## Update an add-on

Open DroneLog checks for add-on updates by itself about once a day. To check now:

1. Open the **🧩 Add-ons** window and click **Check for updates**.
2. If a newer version exists, the add-on's row shows **Update to v\<version\> (\<size\> MB)**. Click it.
3. A progress bar fills while the update downloads and is verified.
4. The row reads **Restarting to apply…**. Open DroneLog closes, installs the update and starts again.

Instead of the update button, the row may show one of these lines:

- **Update v\<version\> cannot be installed on this computer yet**, followed by the reason. When your Open DroneLog is newer than the one the update was built for, wait for an add-on release built for your version.
- **Update check failed:** followed by the reason. Check the internet connection and click **Check for updates** again.

**No internet on that computer?** Download the newest installer from the [Releases page](https://github.com/AirwulfLLC/open-dronelog-addons/releases) on another computer, copy it over (for example on a USB stick), and run it. You do not need to enter your key again.

**The program's own version.** The bottom of the sidebar names the build you are running, for example **Open DroneLog Airwulf 3.4.0 (build 7)**. The badge beside it reads **Latest**, or **Update to Open DroneLog Airwulf \<version\> (build \<number\>)** when a newer build is published. (It reads **Checking…** while it looks, and **Check failed** when it could not look, for example without an internet connection.) Click the update badge to open the release page. With an add-on installed, update the add-on as above: the add-on update brings the newer program with it. Without an add-on, download `OpenDroneLog-Airwulf-Build_…_x64-setup.exe` from the release page and run it.

---

## After you upgrade Open DroneLog itself

If you later install a newer Open DroneLog from the original project's GitHub page, its installer puts the plain program back. Open DroneLog then starts **without** the add-on tabs and without the **Add-ons** section in Settings. Nothing is lost.

1. Download the current add-on installer from the [Releases page](https://github.com/AirwulfLLC/open-dronelog-addons/releases/latest). It must be built for your new Open DroneLog version; an older installer stops and tells you so.
2. Run it (Steps 3 to 6 above). You do not need to enter your key again.
3. Start Open DroneLog. The add-on tabs are back, with your licenses, pictures, reports and settings.

---

## Turn off or remove an add-on

**Hide an add-on for now:** in the **🧩 Add-ons** window, untick **Enabled**. Its tab disappears and its files stay. This does **not** cancel your subscription; use **Manage subscription** for that.

**Remove an add-on completely** (either way works):

- **From Open DroneLog:** in the **🧩 Add-ons** window, click **Remove** on the add-on's row and confirm.
- **From Windows:** open **Settings → Apps → Installed apps**, find **Open DroneLog Thermal Analysis Add-on**, **Open DroneLog Photogrammetry Add-on** or **Open DroneLog 360 Panorama Add-on**, and choose **Uninstall** from its **⋯** menu.

What happens next:

- Your imported pictures, measurements and reports stay in your Open DroneLog profile.
- Your license stays on the computer, so a later reinstall finds it.
- Removing an add-on does not free a license that is registered to this computer. If the license should move to another computer, click **Deactivate this PC** first (see [Activate your license](#activate-your-license)).
- If it was the **last** add-on installed, Open DroneLog restarts with your original program put back. That is the Open DroneLog you had when you first installed an add-on, so it can be older than 3.4.0; install the current version from the original project's page if you want it. If another add-on is still installed, the host program stays. If the saved original is missing or damaged, the program is left as it is.
- If putting the original back cannot finish, the row reads **Removing … failed**, with **Retry** and **Keep add-on** buttons.

---

## Troubleshooting

When the installer stops, it says why, and it has changed nothing. Find the message below:

| Message | What it means | What to do |
|---|---|---|
| **Open DroneLog was not found. Install Open DroneLog first** | Open DroneLog is not installed for your Windows account | Do [Step 1](#step-1-install-open-dronelog-skip-if-you-already-have-it), then run the add-on installer again |
| **An all-users (MSI) install of Open DroneLog was found. It is not supported** | Open DroneLog was installed with the `.msi` | Uninstall it from **Installed apps**, install the `_x64-setup.exe` (Step 1), then run the add-on installer again |
| **Open DroneLog \<version\> is newer than this add-on's build** | Your Open DroneLog is newer than this add-on release supports | Download the current add-on installer from the address the message gives; it opens this repository's [latest release](https://github.com/AirwulfLLC/open-dronelog-addons/releases/latest). If no release is built for your Open DroneLog yet, wait for one |
| **Open DroneLog is still running** | The program was open | Close Open DroneLog (check the taskbar) and run the installer again |
| **Another add-on installer or uninstaller is running** | Two installers were started at once | Let the first one finish, then try again |
| **The installed program could not be read (is it locked?)** | The installer could not read the Open DroneLog program file | Close Open DroneLog and run the installer again |
| **Open DroneLog could not be replaced (the program file is locked)** | Another program is using the Open DroneLog file | Close Open DroneLog, wait a minute or restart the computer, then try again |
| **Windows protected your PC** | SmartScreen warning for a new download | Click **More info → Run anyway** (see [Step 4](#step-4-run-the-installer)) |
| **Repair needed: run the add-on installer** at the bottom of the **🧩 Add-ons** window | An earlier install or removal was interrupted | Run the add-on installer again (Steps 3 to 6) |
| The add-on tab doesn't appear after installing | Open DroneLog has not re-read its add-ons folder | In **🧩 Add-ons**, click **↻ Refresh** and tick **Enabled** |
| **DJI SDK unavailable** on the Thermal tab | The thermal camera library files are missing | Run the Thermal installer again |
| A license key shows as **Rejected** | The licensing service refused the key | Check the key, then click **Retry**; see the [license help](HELP.md#addon-license) |

**Still stuck?** The installer writes its last error to a file. Press **Windows key + R**, type `%TEMP%\odl-addon-installer.log`, press **Enter**, and include what it says when you ask for help in this repository's [Issues](https://github.com/AirwulfLLC/open-dronelog-addons/issues).

**Where the add-ons keep their files** (you normally never need these):

| What | Folder |
|---|---|
| Installed add-ons | `%APPDATA%\com.drone-logbook\addons\` |
| Licenses | `%APPDATA%\com.drone-logbook\licenses\` |
| Backup of your original Open DroneLog program | `%APPDATA%\com.drone-logbook\host\backup\` |

---

## Help with the add-ons

**[HELP.md](HELP.md)** holds every help guide built into the add-ons (the **?** buttons in the program) in one file with a table of contents: getting started, thermal analysis, the analysis boundary, side-by-side documents and temperature exports, 360 panoramas, measuring, material take-offs, reports, claim packages, orthomosaic and linework export, volume tickets, settings, branding, AI usage, AI tools, clients, customer data encryption and licensing.

For the main Open DroneLog program (importing flight logs, maps, charts, battery tracking and so on), see the original project's [user manual](https://github.com/arpanghosh8453/open-dronelog/blob/main/docs/manual.md).

---

## Licenses

- **Open DroneLog** is free, open-source software by Arpan Ghosh, licensed under the [GNU Affero General Public License v3.0](https://github.com/arpanghosh8453/open-dronelog/blob/main/LICENSE) (AGPL-3.0). Original project: https://github.com/arpanghosh8453/open-dronelog
- The program that the add-on installers put in place (the Airwulf build) is built from Open DroneLog 3.4.0. The source files of that base program, as the Airwulf build changed them, are attached to the current add-on release as `OpenDroneLog-Airwulf-Build_<Open DroneLog version>_base-source.zip`.
- The **Thermal Analysis Studio**, **Photogrammetry** and **360 Panorama Studio** add-ons are software of Airwulf, LLC and are licensed separately (see [Activate your license](#activate-your-license)). They are not part of that archive.
- The Thermal add-on includes the DJI Thermal SDK runtime, which is DJI's software and is distributed under DJI's own terms.
- DJI is a registered trademark of SZ DJI Technology Co., Ltd. Other product names are trademarks of their owners. These add-ons are independent and are not affiliated with or endorsed by those companies.
