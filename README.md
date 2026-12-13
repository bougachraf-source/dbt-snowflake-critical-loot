# dbt + Snowflake: Star Schema für „Critical Loot“

Datenmodellierung mit **dbt** auf **Snowflake** für einen fiktiven Online-Händler für Games und Merchandise („Critical Loot“). Projekt aus Modul 4 (*Snowflake, dbt und n8n*) meiner Weiterbildung **KI & Data Science** am Data Science Institute.

## Ziel
Die Verkäufe sollen sich einfach auswerten lassen: Welche Produkte werden verkauft, welche Kunden bestellen und wie viel Umsatz entsteht? Dafür werden Rohdaten aus ERP und CRM in ein **Star Schema** überführt.

## Architektur
```
Snowflake RAW_ERP / RAW_CRM  →  staging (Views)  →  intermediate (Views)  →  marts (Tabellen)
```

| Schicht | Modelle | Aufgabe |
| --- | --- | --- |
| Staging | `stg_orders`, `stg_order_items`, `stg_customers`, `stg_products`, `stg_franchises`, `stg_product_categories`, `stg_platforms` | Spalten auswählen, umbenennen, Datentypen anpassen |
| Intermediate | `int_order_items` | Netto- und Bruttoumsatz pro Bestellposition berechnen |
| Marts | `fct_order_items`, `dim_customer`, `dim_products` | Faktentabelle und Dimensionen mit Surrogatschlüsseln (MD5) |

## Star Schema
```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FCT_ORDER_ITEMS : "CUSTOMER_KEY"
    DIM_PRODUCTS ||--o{ FCT_ORDER_ITEMS : "PRODUCT_KEY"
    FCT_ORDER_ITEMS {
        string ORDER_ITEM_ID
        string CUSTOMER_KEY
        string PRODUCT_KEY
        date ORDER_DATE
        number MENGE
        number NETTOUMSATZ
        number BRUTTOUMSATZ
    }
    DIM_CUSTOMER {
        string CUSTOMER_KEY
        string CUSTOMER_ID
        string SEGMENT_ID
    }
    DIM_PRODUCTS {
        string PRODUCT_KEY
        string SKU
        string PRODUCT_NAME
        string FRANCHISE_NAME
        string CATEGORY_NAME
        string PLATFORM_NAME
    }
```

## Datenqualität (dbt-Tests)
In `models/marts/star_schema.yml`:
- `unique` und `not_null` auf allen Schlüsseln
- `relationships`: Jede Bestellposition verweist auf einen existierenden Kunden und ein existierendes Produkt

Zusätzlich prüfe ich in `lab/leb.sql` per SQL, ob alle Positionen einem Kunden und Produkt zugeordnet sind und ob die Zeilenzahlen stimmen.

## Projektstruktur
```
dbt_CL/
├── dbt_project.yml        # Staging/Intermediate als Views, Marts als Tabellen
├── models/
│   ├── staging/           # quelle.yml + stg_*.sql
│   ├── intermediate/      # int_order_items.sql
│   └── marts/             # fct_*/dim_* + star_schema.yml (Tests)
lab/
├── leb.sql                # Schemas, Rechte, Prüfabfragen
└── git_api.sql            # Snowflake ↔ GitHub-Integration
```

## Tools
Snowflake · dbt · SQL · Git & GitHub

## Hinweis
Die Daten wurden im Kurs bereitgestellt und sind nicht enthalten. `profiles.yml` enthält keine Zugangsdaten.
