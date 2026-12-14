# diagrams

Диаграммы в **Mermaid**: GitHub рисует их прямо в markdown.

## Example: ecosystem flywheel (draft)

```mermaid
flowchart LR
    Payments[Payments] --> Marketplace[Marketplace]
    Marketplace --> Fintech[Credit / BNPL]
    Fintech --> Payments
    Payments --> Data[(Data)]
    Data --> Fintech
```
