# The Problem: Defining Spatial Zones

While the external API provided point-data (Markers), the core logic of the Loot Planner relies on Areas (Loot Zones)—specific regions like "Water Treatment" or "Rocket Assembly" that contain specific densities of loot.

Unlike markers, which are single coordinates, Areas are complex polygons defined by multiple vertices. Defining these zones presented a significant workflow bottleneck:

    Visual Accuracy: Defining a zone that perfectly matches a building's footprint on the map image is impossible using raw numbers alone.

    Manual Tedium: Manually capturing coordinates (e.g., clicking a point, copying the X/Y, formatting it into a JSON array, repeating for 10+ vertices) was incredibly slow and error-prone.

    Context: When adding a new zone, it is crucial to see where existing zones are to prevent overlapping boundaries or gaps in the map coverage.

The Solution: A "Level Editor" for Static Data

To solve this, I built a dedicated Map Editor Component. Instead of treating data entry as a database task, I treated it as a "Level Design" task.

This tool transforms the frontend into a content creation engine, allowing for the rapid visual definition of zones. Rather than building a complex write-API for static reference data (which rarely changes), I designed the tool to generate Migration-Ready SQL. This bridges the gap between visual design and the Infrastructure-as-Code philosophy used in the backend.

Database Strategy (Backend)

JSON Storage: Instead of using heavy geospatial extensions (like PostGIS) for a simple 2D flat-plane game map, the Area entity stores polygon definitions as a JSON string in a TEXT column.

    Format: [[x1, y1], [x2, y2], ...]

    Benefit: This keeps the database portable and allows the frontend to easily parse and render the shape using standard JSON libraries, without needing complex backend transformation logic.

Entity Relationships: The Area entity acts as the central node for the planner logic, linking the spatial definition (the Polygon) with the game logic (Loot Abundance and Loot Types).

The Tool: Polygon Creator & SQL Generator

The Map Editor was designed with specific features to streamline the data entry workflow:

    Visual Drawing: Utilizing useMapEvents from React Leaflet, the tool allows the administrator to click points on the map to define vertices. The UI renders a live preview of the polygon boundaries using dashed lines.

    Context Layer: The editor fetches and renders all existing Areas from the database as semi-transparent gray shapes. This ensures that new zones are drawn with precise borders relative to existing ones.

    Automated Centroid Calculation: The tool automatically calculates the geometric center of the drawn polygon to determine the optimal placement for the map icon (mapX, mapY).

    SQL Generation: Instead of saving to the database immediately, the tool generates a formatted SQL INSERT statement.

        Input: Polygon shape, Area Name, Loot Abundance.

        Output: A fully formatted line ready to be pasted directly into the Flyway V1__Initial_Static_Data.sql script.

Implementation Details

Frontend (React/TypeScript):

    State Management: The editor maintains a separate state for "Draft" points vs. "Committed" shapes, allowing for easy clearing and redrawing without affecting the visual context.

    Component Isolation: The Editor is isolated in its own component (MapEditor.tsx), separating administrative logic from the user-facing MapComponent.tsx. This keeps the production bundle lightweight.

    Dynamic Rendering: The tool uses conditional rendering to swap between "View Mode" (standard markers) and "Edit Mode" (interactive vertices and drawing lines).