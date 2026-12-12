# MCC - Circuit d'emprunt d'une bibliothèque

```mermaid
flowchart TB
    LECTEUR(["<b>Lecteur</b>"])
    SERVICE(["<b>Service de prêt</b>"])
    RESPONSABLE(["<b>Responsable de la bibliothèque</b>"])

    LECTEUR -->|"F1 : Demande d'emprunt"| SERVICE
    SERVICE -->|"F2 : Avis de prêt"| LECTEUR
    SERVICE -->|"F3 : Avis de refus"| LECTEUR
    LECTEUR -->|"F4 : Fiche de retour"| SERVICE
    SERVICE -->|"F5 : Avis de retard"| LECTEUR
    SERVICE -->|"F6 : État des prêts et retards"| RESPONSABLE
```