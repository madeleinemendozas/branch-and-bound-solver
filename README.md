# Branch & Bound Interactive Solver

A no-build, browser-based teaching tool for the two-variable integer programming problem in the Foundations of Optimization extra-credit prompt.

## Run locally

Open `index.html` in a browser. The included problem is:

```text
Maximize 8x1 + 11x2
Subject to:
  5x1 + 7x2 <= 40
  4x1 + 2x2 <= 24
  x1, x2 >= 0 and integer
```

Edit the coefficients or add/remove constraints, then use **Solve next node** to inspect the search tree one node at a time, or **Run to completion** to finish the search. The model supports `≤`, `≥`, and `=` constraints; variables remain nonnegative integers.

The LP solver enumerates intersections of constraint boundary lines, and the branch-and-bound search is implemented in `app.js`. The tree is generated from the actual nodes explored.

## Publish with GitHub Pages

1. Create a public GitHub repository and add these files to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, then save.
4. Submit the published URL shown in the Pages settings.
