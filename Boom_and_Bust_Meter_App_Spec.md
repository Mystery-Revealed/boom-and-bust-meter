# "Boom-and-Bust Meter" — App Specification
### Unit 6 Interactive App · *Common Build Standards apply (Pattern B — Standalone Widget)*

## 1. At a Glance
| **TEKS** | 7.7B (define and trace boom-and-bust across industries — this app IS the standard), 7.21A (interpret graphs) | **Type** | Interactive timeline-graph widget — single HTML, Pages, Wix |
|---|---|---|---|
| **Interaction** | A big needle-gauge ("BOOM ↔ BUST") plus a scrubbing timeline (1866–2000s); drag the scrubber and watch three industry lines (Cattle 🐄, Cotton 🌱, Oil 🛢️) rise and fall; tap any marked swing for its story card |

## 2. Content Inventory (the marked swings)
**Cattle:** boom 1867–early 1880s (trail-and-railhead gold years) → bust mid-1880s (fences, quarantines, the die-up winters, crashed beef prices). **Cotton:** the steady giant — king crop by 1900 → busts with 1890s prices and the 1930s Depression; the boll weevil's long chew. **Oil:** BOOM 1901 Spindletop → bust the glut (3¢ oil) → boom the 1930s East Texas field → managed by prorationing → the great 1970s boom (world prices) → the **1980s bust** (banks, real estate, and jobs down with the price of crude) → the diversification lesson: Texas builds tech, medicine, and aerospace so one needle can't sink the whole ship (bridge to Unit 7).
Each card ends with the same refrain, the outline's definition made memorable: *"Boom: everybody's hiring. Bust: everybody remembers why you save."*

## 3. Build Notes
Data: `{series:[{industry, points:[{year, value, cardId?}]}], cards:[…]}`. Lines draw progressively with the scrubber; the needle averages the three (the "whole state" feel). Read the dataviz skill before building the chart styling. Higgsfield: one gauge/hero frame + tiny industry icons; the graph itself is SVG. Fable cards → Sonnet build (with dataviz skill) → Pages → Wix. The concept spine for Wildcatter and the Unit 6 test.
