EX No. 4.1. CUT SECTION OF SOLIDS

AIM:

To create the 3D solid model from the given flanged boss drawing and generate its cut-section view using Autodesk Fusion 360.

REQUIREMENTS:

 * Software: Autodesk Fusion 360
 * System Specification: Windows 10 (or compatible OS), minimum 3.16 GB RAM (integrated graphics recommended 1 GB or more)
 * Network: 2.5 Mbps or faster download; 500 Kbps or faster upload.

PROCEDURE:

 * Open a new design file in Autodesk Fusion 360, set the active document units to millimeters (mm), and invoke the Sketch tool.
<img width="477" height="691" alt="Screenshot 2026-11-18 091325" src="https://github.com/user-attachments/assets/bd73d955-1e5b-4aae-a6c0-37351e77c277" />


 * Specify the Top (XY) Plane as the sketching plane for the base flange profile.

 * Employ sketching commands (Circle, Line, Centerline) to construct the base profile: draw a central circle of diameter 50mm, establish a horizontal centerline with two symmetrical centers spaced 35mm from the origin (70 mm center-to-center distance within an overall length of 100mm draw two outer circles of diameter 30{ mm} (radius R15{ mm}), connect them with tangent lines, and add two \varnothing 12{ mm} mounting holes.

<img width="468" height="237" alt="Screenshot 2026-11-18 091429" src="https://github.com/user-attachments/assets/097b2a24-b549-4dfa-92ba-0274e6201e2c" />


   * Apply sketch modification and constraint tools (Tangent, Trim, Dimension) to refine the flange boundary, enforce tangency between arcs and straight edges, and assign exact dimensional values.
<img width="468" height="237" alt="Screenshot 2026-11-18 091429" src="https://github.com/user-attachments/assets/8db5a8bb-7bde-4018-bfdb-d87058a84dca" />


   * Utilize the Inspect tool to verify linear distances, hole spacing, and radial/diametral measurements against the drawing specifications.

 * Complete the 2D profile using Finish Sketch to exit the sketching environment.
<img width="467" height="151" alt="Screenshot 2026-11-26 194847" src="https://github.com/user-attachments/assets/2ae6413d-f37a-46d0-b425-f5d915a8afaa" />


   * Execute Extrude on the base flange profile to form a solid base, sketch the \varnothing 50\text{ mm} central boss on the upper flange face and extrude upward to achieve a total height of 38\text{ mm}, sketch \varnothing 20\text{ mm} and \varnothing 30\text{ mm} concentric circles on the top face to cut the through-bore and counterbore, and create the radial side hole at a height of 29\text{ mm} from the bottom face intersecting the central bore.
<img width="487" height="630" alt="Screenshot 2026-11-18 091554" src="https://github.com/user-attachments/assets/e7f862ea-6086-4972-a6bc-115bf349cd7d" />


 * Utilize Revolve (or Extrude / Section View in the Drawing workspace) where axisymmetric or cut-section geometry is required; transition to the Drawing workspace (ISO standard), project the Top View as the base view, and generate Section View A–A horizontally across the center to display the internal cut section.

OUTPUT:
<img width="720" height="622" alt="image" src="https://github.com/user-attachments/assets/fe7cb7d2-9526-41ad-b827-ad9fc0a718ae" />


RESULT:
<img width="1015" height="718" alt="Screenshot 2026-11-20 221228" src="https://github.com/user-attachments/assets/e8870354-89e3-4cb8-9f3b-0676677867d9" />

Thus, the cut section for the solid model of the given flanged boss component is created and dimensioned using Autodesk Fusion 360.

