# The Problem: Defining Spatial Zones

The core logic of the Loot Planner relies on Areas (Loot Zones)—specific regions like "Water Treatment" or "Rocket Assembly" that contain specific densities of loot.

Unlike markers, which are single coordinates, Areas are complex polygons defined by multiple vertices. Defining these zones presented a significant workflow bottleneck:

- **Visual Accuracy:** Defining a zone that perfectly matches a building's footprint on the map image is much too slow and inaccurate using raw numbers alone.

- **Manual Tedium:** Manually capturing coordinates (e.g., clicking a point, copying the X/Y, formatting it into a JSON array, repeating for 10+ vertices) was incredibly slow and error-prone.

- **Context:** When adding a new zone, it is helpful to see where existing zones are to prevent overlapping boundaries or gaps in the map coverage.

## The Solution: A Custom Map Editor

To solve this, I built a dedicated Map Editor Component. Instead of treating data entry as a database task, I treated it as a "Level Design" task.

This tool transforms the frontend into a content creation engine, allowing for the rapid visual definition of zones. Rather than building a complex write-API for static reference data (which rarely changes), I designed the tool to generate Migration-Ready SQL that I can plug into the FlyWay migration scripts. The React Leaflet library can then take these JSON strings and convert them into visual zones on the map:


### Database Strategy (Backend)

**JSON Storage:** To harness the power of the React Leaflet library, the Area entity stores polygon definitions as a JSON string in a TEXT column.

`"[[x1, y1], [x2, y2], ...]"`

**Benefit:** This keeps the database portable and allows the frontend to easily parse and render the shape using standard JSON libraries, without needing complex backend transformation logic.

**Entity Relationships:** The Area entity acts as the central node for the planner logic, linking the spatial definition (the Polygon) with the game logic (Loot Abundance and Loot Types).

### The Tool: Polygon Creator & SQL Generator

The Map Editor was designed with specific features to streamline the data entry workflow:

- **Visual Drawing:** Utilizing useMapEvents from React Leaflet, the tool allows the administrator to click points on the map to define vertices. The UI renders a live preview of the polygon boundaries using dashed lines.

- **Context Layer:** The editor fetches and renders all existing Areas from the database as semi-transparent gray shapes. This ensures that new zones are drawn with precise borders relative to existing ones.

- **Automated Centroid Calculation:** The tool automatically calculates the geometric center of the drawn polygon. this aids in pathing the player to the areas by more accurately calculating distances.

- **SQL Generation:** Instead of saving to the database immediately, the tool generates a formatted SQL INSERT statement. 
   - This is a possible area of improvement, but as there are only a handful of maps, doing this step manually is faster and more controllable than automating it unnecessarily.

- **Input:** `Polygon shape`, `Area Name`, `Loot Abundance`.

- **Output:** A fully formatted line ready to be pasted directly into the Flyway V1__Initial_Static_Data.sql script.

Implementation Details

Frontend (React/TypeScript):

    State Management: The editor maintains a separate state for "Draft" points vs. "Committed" shapes, allowing for easy clearing and redrawing without affecting the visual context.

    Component Isolation: The Editor is isolated in its own component (MapEditor.tsx), separating administrative logic from the user-facing MapComponent.tsx. This keeps the production bundle lightweight.

    Dynamic Rendering: The tool uses conditional rendering to swap between "View Mode" (standard markers) and "Edit Mode" (interactive vertices and drawing lines).

# Example
### Drawing the area and inserting the SQL:
After plotting the points on the map to define the zone, and entering the related data, the `Generate SQL` button outputs a line of SQL code that can be pasted directly into the Flyway migration script to initialise the DB with the map zones 
<img width="829" height="438" alt="image" src="https://github.com/user-attachments/assets/afab3d9f-f1ac-41f2-9223-06ecdca63d13" />
``` SQL
area_raw_data AS (
    SELECT name, map_x, map_y, coordinates, loot_abundance, map_id.id AS map_id FROM (
        VALUES
        ('Electrical Substation', -163, -277, '[[-330.62083435058594,-163.875],[-230.37083435058594,-106.625],[-199.37083435058594,-164.125],[-296.37083435058594,-218.375],[-329.62083435058594,-164.375]]', 3, 'Dam Battlegrounds'),
...
...
...
        ('Control Tower', 192, -107, '[[-151.37083435058594,207.125],[-105.62083435058594,133.875],[-40.12083435058594,168.375],[-84.87083435058594,242.125],[-150.62083435058594,207.625]]', 1, 'Dam Battlegrounds')
    ) AS area_data (name, map_x, map_y, coordinates, loot_abundance, map_name)
    INNER JOIN inserted_maps map_id ON area_data.map_name = 'Dam Battlegrounds'
)
```

### When all of the areas are drawn and inserted into the SQL, the map output is something like this:
<img width="611" height="673" alt="image" src="https://github.com/user-attachments/assets/f3c79677-78b6-4fe5-90cb-324a5482798a" />
