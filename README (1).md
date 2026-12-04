# Electrical Floor Plan (AutoCAD)

A 2D electrical floor plan for a 12' × 16' room, drafted in AutoCAD and plotted as a construction-style sheet (E-1) at 1/4" = 1'-0".

![Electrical floor plan, sheet E-1](Xie_Electrical_Floor_Plan_E-1.png)

📄 **[View the PDF](Xie_Electrical_Floor_Plan_E-1.pdf)**

## What's on the Sheet

- **Architecture:** 6" walls, a 3'-0" door with its swing, and two 4'-0" windows
- **Power:** 7 duplex receptacles around the room
- **Lighting:** a ceiling light fixture controlled by a single-pole switch
- **Circuiting:** branch circuit wiring with panel and circuit tags (LP-1, CKT 1 and CKT 3)
- **Annotation:** a symbol legend, room dimensions, and a title block

## Design Decisions

**Receptacle spacing (NEC 210.52):** in dwelling-unit living spaces, receptacles must be placed so that no point along the wall is more than 6 ft from an outlet. This keeps a lamp or appliance with a standard 6 ft cord within reach of power anywhere along the wall. The 7 receptacles are spaced no more than about 12 ft apart along the wall, including on both sides of the door.

**Switch location:** the light switch is on the **latch side** of the door, so it can be reached when entering the room without the door blocking it.

**Separate lighting and receptacle circuits:** the light is on circuit 1 and the receptacles are on circuit 3, both fed from panel LP-1. If a receptacle circuit is overloaded and its breaker trips, the room's lighting stays on.

**Light placement:** the ceiling fixture is centered in the room for even lighting.

## Drafting Practices

- **AIA layer naming:** architectural layers use the `A-` prefix (`A-WALL`, `A-DOOR`, `A-GLAZ`), and electrical layers use `E-` (`E-RECEPT`, `E-SWITCH`, `E-LIGHT`, `E-CIRC`), each with its own color
- **Reusable blocks:** the receptacle, switch, and light symbols are AutoCAD blocks. Their geometry is drawn on layer 0, so each inserted symbol takes on the layer it's placed on.
- **Full-scale drafting:** everything is drawn at real-world size and scaled only at plot time (1/4" = 1'-0")
- **Monochrome plotting:** plotted with `monochrome.ctb`, the black-and-white standard for construction drawings

## Files

| File | Description |
|---|---|
| `Xie_Electrical_Floor_Plan_E-1.dwg` | Editable AutoCAD drawing |
| `Xie_Electrical_Floor_Plan_E-1.pdf` | Plotted sheet |
| `Xie_Electrical_Floor_Plan_E-1.png` | Image preview |

## Tools

AutoCAD (Education version)

## Author

Michelle Xie
