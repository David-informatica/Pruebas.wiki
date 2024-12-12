```mermaid
graph TD;
    A[Inicio] --> B{Decisión};
    B -->|Sí| C[Acción Positiva];
    B -->|No| D[Acción Negativa];
    C --> E[Fin];
    D --> E[Fin];
