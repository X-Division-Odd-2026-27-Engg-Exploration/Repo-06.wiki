## 4.2 Function Tree 
```mermaid
graph TD
    DFD["Dry Fruit Dispenser (DFD)"]

    %% Main Categories
    DFD --> C1["1. Preservation & Storage"]
    DFD --> C2["2. Dispensing & Portioning"]
    DFD --> C3["3. Organization & Capacity"]
    DFD --> C4["4. Hygiene & Maintenance"]
    DFD --> C5["5. User Interface & Aesthetics"]

    %% Category 1 Sub-functions
    C1 --> C1_1["1.1 Airtight Sealing<br>Blocks air & moisture"]
    C1 --> C1_2["1.2 Oil Oxidation Prevention<br>Protects natural oils"]
    C1 --> C1_3["1.3 Pest Barrier<br>Blocks insects & ants"]

    %% Category 2 Sub-functions
    C2 --> C2_1["2.1 Controlled Portioning<br>Dispenses fixed 20-30g servings"]
    C2 --> C2_2["2.2 Guided Flow<br>Direct chute, reduces spills"]
    C2 --> C2_3["2.3 Simple Actuation<br>Push-button / Twist-knob"]

    %% Category 3 Sub-functions
    C3 --> C3_1["3.1 Multi-Compartment Storage<br>Separates distinct nuts/seeds"]
    C3 --> C3_2["3.2 360° Rotational Access<br>Easy spin mechanism"]
    C3 --> C3_3["3.3 Space Consolidation<br>Replaces multiple individual jars"]

    %% Category 4 Sub-functions
    C4 --> C4_1["4.1 Contactless Dispensing<br>Eliminates hand-to-food contact"]
    C4 --> C4_2["4.2 Integrated Crumb Tray<br>Catches debris"]
    C4 --> C4_3["4.3 Modular Disassembly<br>Removable parts for cleaning"]

    %% Category 5 Sub-functions
    C5 --> C5_1["5.1 Content Visibility<br>Clear food-grade windows"]
    C5 --> C5_2["5.2 Kid-Friendly Access<br>Safe, independent service"]
    C5 --> C5_3["5.3 Countertop Presentation<br>Modern visual display"]

    %% Styling
    style DFD fill:#1f4e78,stroke:#fff,stroke-width:2px,color:#fff
    style C1 fill:#117a65,stroke:#fff,stroke-width:2px,color:#fff
    style C2 fill:#d35400,stroke:#fff,stroke-width:2px,color:#fff
    style C3 fill:#8e44ad,stroke:#fff,stroke-width:2px,color:#fff
    style C4 fill:#16a085,stroke:#fff,stroke-width:2px,color:#fff
    style C5 fill:#c0392b,stroke:#fff,stroke-width:2px,color:#fff