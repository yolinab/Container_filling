📦 3D Container Filling Model — Specification

Inputs
	1.	Box types
Examples: euro_pallet, china_pallet, vietnam_pallet, etc.
	2.	Dimensions of each box type
	•	Length × Width × Height (L × W × H)
	3.	Quantity of each box type
	•	e.g., euro_pallet = 5
	•	These are fixed — all must be used
	4.	Container dimensions
	•	Width × Length × Height (W × L × H)

⸻

Goal

Minimize the volume of unused (empty) space in the container after placing all required pallets.

Equivalent formulations:
	•	Minimize unused space
	•	Maximize used space (given a fixed set of pallets)

⸻

High-Level Procedure
	1.	Compute a placement (ordering) of boxes that minimizes empty space inside the container.
	2.	Output the remaining unused space volume.
	3.	Compute leftover region dimensions and treat it as a new container:
	•	rerun the model on leftover space
	•	generate recommendations for combinations of boxes that could fill the remaining space.

⸻

Constraints

1. Boxes must be placed in 3D space (horizontal + vertical stacking)
	•	Placement is encoded by the bottom–back–right corner (x, y, z).

⸻

2. Widthwise & Lengthwise feasibility

Boxes placed side-by-side must obey:
	•	Total width of aligned boxes ≤ container width
	•	Total length of aligned boxes ≤ container length

Equivalent to:

The total footprint area of placed boxes must not exceed container footprint area.

⸻

3. Height stacking constraints
	1.	Total stacked height must not exceed container height.
	2.	A box can only be stacked on another box if the lower box has strictly larger dimensions:
lower.len > upper.len
AND
lower.wid > upper.wid

This prevents “floating” boxes and maintains stability.

⸻

4. Rotations allowed (2D only)

Boxes may rotate by swapping their length & width:
	•	rot[p] = 0 → normal
	•	rot[p] = 1 → rotated 90°, i.e., L ↔ W swapped

Height remains unchanged.

Note: Each box type therefore has exactly two possible orientations.

⸻

5. All boxes must be used

Every provided pallet must appear in the final layout.
No skipping or leaving pallets unused.

⸻

6. Container orientation is fixed

No rotation of the container is allowed.

⸻

7. Placement origin & search-space reduction

Placement begins at the container’s back-bottom-right corner.
This:
	•	fixes a consistent reference frame
	•	reduces symmetry (no shifting the same pattern across 8 corners of container)

⸻

8. Symmetry breaking

Important to reduce unnecessary search:
	1.	Identical boxes
	•	Swapping two identical boxes results in the same solution
	•	Use lexicographic ordering to forbid permutations that correspond to identical arrangements
	2.	Symmetric boxes
	•	If length = width (e.g., 3 × 3), rotation adds no new orientation → ignore rotated variant
	3.	Avoid unnecessary permutations
Enforce stable ordering for identical types:
Identical pallets should satisfy a consistent ordering of (x, y, z) to avoid exploring N! permutations.

⸻

9. No overlap

Two boxes cannot occupy the same space.
At least one axis must separate them:
x[p] + wid[p] <= x[q]   OR  x[q] + wid[q] <= x[p]
OR
y[p] + len[p] <= y[q]   OR  y[q] + len[q] <= y[p]
OR
z[p] + hgt[p] <= z[q]   OR  z[q] + hgt[q] <= z[p]

10. Boxes must remain inside the container

For each box:
x[p] + eff_wid[p] <= W
y[p] + eff_len[p] <= L
z[p] + hgt[p]     <= H

Assumptions & Notes
	•	Filling starts at back–bottom–right, builds toward front–top–left.
	•	Box location is defined by its anchor corner (bottom–back–right), after orientation is chosen.
	•	Only parameters needed:
length, width, height of pallets and container.
	•	Volume = L × W × H.
	•	Only 2D rotation (L ↔ W) is allowed.
	•	All pallets are fixed and must be included.
	•	Use global constraints where possible (for solver efficiency).
	•	Output must include the positions of boxes (for reproducibility).

Things that feel “implicit” but MUST be explicitly modeled:
	•	No overlap
	•	Boxes must stay inside container
	•	Stacking feasibility rules
	•	Lexicographic symmetry breaking
	•	Identical-box ordering
	•	Container frame fixed (no shifting)
