```mermaid
flowchart TB
    LECTEUR["<b>LECTEUR</b><hr/><u>id_lecteur</u><br/>nom_lecteur<br/>prenom_lecteur<br/>coordonnees_lecteur"]
    EXEMPLAIRE["<b>EXEMPLAIRE</b><hr/><u>id_exemplaire</u><br/>titre_ouvrage"]
    PRET["<b>PRÊT</b><hr/><u>id_pret</u><br/>date_pret<br/>date_restitution_prevue<br/>date_restitution_effective"]

    EFFECTUER(["EFFECTUER"])
    CONCERNER(["CONCERNER"])

    LECTEUR ---|"0,N"| EFFECTUER
    EFFECTUER ---|"1,1"| PRET
    EXEMPLAIRE ---|"0,N"| CONCERNER
    CONCERNER ---|"1,1"| PRET

    classDef entite fill:#E8F1FA,stroke:#1B3A4B,stroke-width:2px,color:#1B3A4B
    classDef assoc fill:#FFFFFF,stroke:#0B6E69,stroke-width:2px,color:#0B6E69
    class LECTEUR,EXEMPLAIRE,PRET entite
    class EFFECTUER,CONCERNER assoc
```