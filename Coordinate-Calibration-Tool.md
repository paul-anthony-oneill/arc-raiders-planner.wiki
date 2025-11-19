# The Problem: Coordinate Mismatch

One of the early challenges in this project was integrating user-generated data from an external source (Metaforge API) onto our own custom map visualization.

The external API provides marker data (Enemy spawns, Loot crates, quest markers etc.). These markers are generated through users of the site manually marking the position on the Metaforge website ([Here is an example of the annotated map for Dam Battlegrounds on Metaforge](https://metaforge.app/arc-raiders/map/dam)) 
My frontend uses React Leaflet with a custom CRS.Simple projection, effectively treating the map image as a flat plane (e.g., x: -1000 to 1000), with a hi-res image of the maps I found online.

Directly plotting the API points from the API response was not an option as the Metaforge site uses a custom version of the in-game maps, so the exact coordinates would not have translated directly. This would have resulted in both a "drift" and an "offset" from what the desired points on the map (markers both too high/low overall, and drifting left/right at the edges of the map. There are hundreds of markers for each map, that are constantly updated through user suggestions, so manually marking the maps was not a viable solution.

## The Solution: Raw Data with a Dynamic Projection

Instead of permanently converting coordinates during the database import (ETL), I architected a non-destructive calibration method. Because these markers are sourced from user generated suggestions on the site, they may change over time as they are corrected. A non-destructive calibration means I can sync my database with the API response directly, without losing any previous adjustments to the coordinates. It also allows me to adjust the `offset` and `scaling` at the `GameMap` level, only having to set it once for each map, as the different maps have different values.

## Database Strategy (Backend)

### Raw Storage: 
The MapMarker entity stores the exact raw coordinates provided by the external API. This ensures data integrity and allows for re-calibration without re-fetching data.

### Calibration Metadata: 
The GameMap entity was extended to store four linear transformation coefficients:

        calibrationScaleX, calibrationScaleY (Stretching/Shrinking)

        calibrationOffsetX, calibrationOffsetY (Shifting)

### The Math (Linear Transformation)

The frontend renders the markers by applying a linear function on the fly. This allows the map alignment to be tweaked instantly without touching the MapMarker records themselves.


``` TypeScript
Local_X = (API_X * Scale_X) + Offset_X
Local_Y = (API_Y * Scale_Y) + Offset_Y
```
## The Tool: Built-in Map Editor & Calibration

To generate these coefficients, I added functionality to the custom Map Editor component.

- **4-Point Calibration:** A specialized tool that allows the administrator to click four extreme points on the map (Left, Right, Top, Bottom) and input their known API coordinates.

- **Algorithm:** The system calculates the delta between the "Visual Click" and the "API Data" to mathematically solve for the Scale and Offset required to align the two coordinate spaces perfectly.

- **Axis Independence:** The X and Y axes are calibrated independently, allowing the system to correct for aspect ratio skew (stretching the map horizontally without distorting it vertically).

## Implementation Details

### Backend (Java/Spring Boot):

- **ETL Service:** A robust sync service (MetaforgeSyncService) handles the ingestion of thousands of markers, mapping them to their parent maps automatically.

- **Validation:** Flyway migration scripts (V2) managed the schema evolution to support the new calibration fields without data loss.

### Frontend (React/TypeScript):

- **Vector Rendering:** Markers are rendered as lightweight CircleMarker vectors in Leaflet, ensuring high performance even with hundreds of points.

- **Layering:** A custom Z-Index strategy ensures markers always appear above the base map but can be toggled on/off to prevent visual clutter.