# Class Diagram

## Purpose
Show the key classes, interfaces, and relationships in the system design.

## Design Note
To follow the object-oriented design principle of *depending on abstractions*, the class diagram is split into sub-diagrams based on packages/components.  
Each layer depends on interfaces, enabling extension with minimal coupling.

## Sub-Diagram A — Domain + Routing Model
<img width="751" height="531" alt="Screenshot 2026-02-24 at 8 46 46 PM" src="https://github.com/user-attachments/assets/4a6e190f-b843-4d3f-aeef-3e67f9fe1aa9" />

## Sub-Diagram B — Application Services (Abstraction-driven)
<img width="1321" height="220" alt="Screenshot 2026-02-24 at 8 59 10 PM" src="https://github.com/user-attachments/assets/4e7bd53b-e00d-44bd-898e-f3b1e2099585" />

## Sub-Diagram C — Infrastructure (Repositories + Providers) Implements Abstractions
Because the infrastructure layer contains many elements, we present it as two focused sub-diagrams:

<img width="1324" height="131" alt="Screenshot 2026-02-24 at 9 15 39 PM" src="https://github.com/user-attachments/assets/e8eb5bc1-1c21-4ab4-9a13-29deac8921c7" />

<img width="1323" height="209" alt="Screenshot 2026-02-24 at 9 20 54 PM" src="https://github.com/user-attachments/assets/aeb4a052-9107-4567-b6f8-814c27cac0e5" />

- **C1:** Repository implementations and how they implement service abstractions.
- **C2:** External integrations/providers hidden behind interfaces to reduce coupling and support extension.