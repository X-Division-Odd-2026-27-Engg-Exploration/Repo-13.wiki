# 2. Conceptual Design and Product Architecture
 
## 2.1 Establishing Functions
 
The main function of the product is to clean a comb effectively by removing hair, dust, dirt, and other particles without damaging the comb.
 
| No. | Function |
|-----|----------|
| 1 | Hold the comb properly |
| 2 | Position the comb for cleaning |
| 3 | Rotate or move the cleaning mechanism |
| 4 | Remove trapped hair |
| 5 | Remove dust from the comb |
| 6 | Remove dirt and other particles |
| 7 | Clean between the comb teeth |
| 8 | Reach different areas of the comb |
| 9 | Apply suitable cleaning force |
| 10 | Prevent damage to the comb |
| 11 | Separate the removed waste |
| 12 | Collect the removed hair and dirt |
 
## 2.2 Functional tree

```mermaid
graph TD
    A[Clean Comb Automatically]

    A --> B[Hold & Position]
    A --> C[Drive Mechanism]
    A --> D[Clean Comb]
    A --> E[Reach & Apply Cleaning]
    A --> F[Manage Waste]

    B --> B1[Hold comb]
    B1 ~~~ B2[Position comb]

    C --> C1[Rotate]
    C1 ~~~ C2[Move]

    D --> D1[Remove hair]
    D1 ~~~ D2[Remove dust]
    D2 ~~~ D3[Remove dirt]
    D3 ~~~ D4[Clean between teeth]

    E --> E1[Reach all areas]
    E1 ~~~ E2[Apply force]
    E2 ~~~ E3[Prevent damage]

    F --> F1[Separate waste]
    F1 ~~~ F2[Collect waste]
```

I removed the hidden placeholder nodes from the last version, since they can break rendering on GitHub. The sub-functions now stack vertically under each branch, which keeps the tree compact and close to square.




### 2.3 Functional Clustering Diagram

```mermaid
flowchart TD

    C1["Comb Holding & Positioning"]
    C2["Cleaning Mechanism"]
    C3["Drive & Motion"]
    C4["Force & Protection"]
    C5["Waste Management"]

    C1 --> F1["Hold the comb properly"]
    C1 --> F2["Position the comb for cleaning"]

    C2 --> F3["Remove trapped hair"]
    C2 --> F4["Remove dust"]
    C2 --> F5["Remove dirt and particles"]
    C2 --> F6["Clean between comb teeth"]

    C3 --> F7["Rotate or move the cleaning mechanism"]
    C3 --> F8["Reach different areas of the comb"]

    C4 --> F9["Apply suitable cleaning force"]
    C4 --> F10["Prevent damage to the comb"]

    C5 --> F11["Separate removed waste"]
    C5 --> F12["Collect hair and dirt"]
```




## 2.4 Subsystems Identified
 
### 1. Comb Holding Subsystem

Securely holds and positions the comb during the cleaning operation.
 
- Hold the comb properly
- Position the comb for cleaning
- Prevent unwanted movement

### 2. Cleaning Mechanism Subsystem
Physically removes hair, dust, dirt, and other particles from the comb.
 
- Remove trapped hair
- Remove dust
- Remove dirt and other particles
- Clean between comb teeth
- Reach different areas of the comb

### 3. Drive & Motion Subsystem
Provides and controls the movement required by the cleaning mechanism.
 
- Rotate the cleaning mechanism
- Move the cleaning mechanism
- Control the cleaning motion
- Apply suitable cleaning force

### 4. Waste Collection Subsystem
Collects and contains the waste removed from the comb.
 
- Separate removed waste
- Collect hair
- Collect dust and dirt
- Prevent waste from spreading

### Overall Product Architecture
 
```mermaid
graph TD
    P[Automatic Comb Cleaner]
 
    P --> H[Comb Holding Subsystem]
    P --> CM[Cleaning Mechanism Subsystem]
    P --> W[Waste Collection Subsystem]
    P --> D[Drive & Motion Subsystem]
 
    D -->|drives| CM
    H -->|positions comb for| CM
    CM -->|removed waste to| W
    H -.->|holding / motion coordination| D
    D -.->|motion coordination| W
```
 
The structure flows from **Main Function → Functions → Functional Clusters → Subsystems**.



## 2.5 Morphological Chart

The morphological chart lists alternative solutions for each function from Section 2.1. Concepts are formed by combining one option from each row.

| No. | Function | Option 1 | Option 2 | Option 3 | Option 4 |
|-----|----------|----------|----------|----------|----------|
| 1 | Hold the comb properly | Spring-loaded clamp | Slot with side guides | Rubber friction grip | Clips on rotating disc |
| 2 | Position the comb for cleaning | Fixed stopper | Guide rails | Locating pins | Indexing disc |
| 3 | Rotate or move the cleaning mechanism | DC motor | Stepper motor + lead screw | Servo motor | Hand crank |
| 4 | Remove trapped hair | Bristle brush | Pin rake | Scraper blade | Suction |
| 5 | Remove dust | Soft brush | Air blower | Vacuum suction | Microfiber roller |
| 6 | Remove dirt and other particles | Stiff-bristle roller | Sponge / microfiber pad | Ultrasonic bath | Scraper strip |
| 7 | Clean between the comb teeth | Thin bristles | Pins / needles | Thin blade | Air jet |
| 8 | Reach different areas of the comb | Roller across full width | Linear traverse | Rotating disc | Multi-axis arm |
| 9 | Apply suitable cleaning force | Compliant bristles | Spring-loaded brush | Motor torque control | Fixed gap setting |
| 10 | Prevent damage to the comb | Soft bristles | Torque limiter | Limit switches | Rounded pin tips |
| 11 | Separate the removed waste | Gravity fall | Mesh filter | Cyclone separation | Scraper strip |
| 12 | Collect the removed hair and dirt | Removable tray | Filtered dust bin | Disposable bag | Drawer |

### Concept Combinations

| Function | Concept 1: Brush Roller | Concept 2: Pin Rake | Concept 3: Brush + Vacuum | Concept 4: Holder Disc |
|----------|------------------------|---------------------|---------------------------|------------------------|
| Hold comb | Spring-loaded clamp | Spring-loaded clamp | Slot with side guides | Clips on rotating disc |
| Position comb | Fixed stopper | Guide rails | Guide rails | Indexing disc |
| Drive | DC motor | Stepper + lead screw | DC motor + fan | DC motor + belt |
| Remove hair | Bristle brush | Pin rake | Bristle brush + suction | Bristle brush |
| Remove dust | Soft brush | Soft brush | Vacuum suction | Soft brush |
| Remove dirt | Stiff-bristle roller | Scraper strip | Stiff-bristle roller | Stiff-bristle roller |
| Between teeth | Thin bristles | Pins / needles | Thin bristles | Thin bristles |
| Reach areas | Roller across full width | Linear traverse | Roller across full width | Rotating disc |
| Cleaning force | Compliant bristles | Motor torque control | Compliant bristles | Fixed gap setting |
| Prevent damage | Soft bristles | Rounded pin tips | Soft bristles | Soft bristles |
| Separate waste | Gravity fall | Scraper strip | Mesh filter | Gravity fall |
| Collect waste | Removable tray | Removable tray | Filtered dust bin | Drawer |

### Concept Generation 

## Concept 1

<img width="1600" height="1092" alt="WhatsApp Image 2026-10-06 at 9 09 02 PM" src="https://github.com/user-attachments/assets/07826e73-9776-421a-86b6-07b59d922356" />

## Concept 2
<img width="1600" height="1024" alt="WhatsApp Image 2026-10-06 at 9 09 04 PM" src="https://github.com/user-attachments/assets/52bf2a85-9461-4b74-b292-50e8074c8293" />

## Concept 3
<img width="1600" height="930" alt="WhatsApp Image 2026-10-06 at 9 09 03 PM (1)" src="https://github.com/user-attachments/assets/f3c8cae4-84c2-4846-a2aa-d2fe19653f55" />

## Concept 4
<img width="1600" height="1048" alt="WhatsApp Image 2026-10-06 at 9 09 03 PM" src="https://github.com/user-attachments/assets/97e8aac6-0bba-4549-b87b-6698e9296c8b" />
