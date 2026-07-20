# 360° Viewport Simulator

A single-file HTML/JavaScript application that visualizes how a rectangular or circular field of view (viewport) appears on an equirectangular projection (2D map) and as a spherical cap on a 3D sphere.

## Features

- Interactive controls for yaw, pitch, roll, and field of view
- Adjustable tile grid (rows and columns)
- Options for circular or rectangular field of view
- Real-time visualization in both 2D (equirectangular) and 3D (spherical) views
- Tile highlighting to show which tiles are within the viewport
- Video texture support (optional)

## Usage

Open `index.html` in a web browser to use the simulator.

### Controls

- **Yaw, Pitch, Roll sliders**: Adjust the viewing direction and tilt
- **FoV Radius slider**: Adjust the field of view angle (0-180 degrees)
- **Tile Rows/Cols inputs**: Set the grid resolution
- **Circular FoV checkbox**: Toggle between circular and rectangular field of view
- **Show Grid / Show Numbers / Show Center / Show 3D Grid checkboxes**: Toggle various display options
- **Video controls**: Load a 360° video file or URL to see the viewport on actual video

## How It Works

The simulator implements the following steps:

1. Convert yaw/pitch to a 3D gaze vector
2. Convert the vector to spherical coordinates (longitude/latitude)
3. Map spherical coordinates to equirectangular pixel coordinates (2D view)
4. Trace the viewport rim on a unit sphere using rotation matrices (roll → pitch → yaw)
5. For 2D view: convert rim points back to longitude/latitude for drawing
6. For 3D view: project the 3D rim points to 2D screen coordinates
7. Test each tile center for inclusion in the viewport using either:
   - Circular: angular distance from center ≤ FoV radius
   - Rectangular: apply inverse rotations and check tangent plane bounds
8. Draw the grid, viewport boundary, and highlighted tiles

## Implementation Details

- Single HTML file with embedded CSS and JavaScript
- Uses HTML5 Canvas for both 2D and 3D rendering
- 3D rendering uses simple perspective projection
- No external dependencies

## Notes

- The 2D/3D viewport consistency is ensured by using the same underlying 3D rim calculation for both views
- For large field of view (>180°) or extreme angles, some approximations may show limitations
- Performance may degrade with very high grid resolutions

## License

This project is provided as-is for educational purposes.