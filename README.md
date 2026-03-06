# Understanding Blockchain Governance: Analyzing Decentralized Voting to Amend DeFi Smart Contracts

This repository shares the scripts and data sets used in the following academic paper:

* [Understanding Blockchain Governance: Analyzing Decentralized Voting to Amend DeFi Smart Contracts](./papers/messias25-governance.pdf). Johnnatan Messias, Vabuk Pahari, Balakrishnan Chandrasekaran, Krishna P. Gummadi, and Patrick Loiseau. 2025

## Dataset Relevant Structure
```mermaid
erDiagram
    EVENTS {
        string id PK
        string slug UK
        string title
        str startDate
        str endDate
        list markets "Nested structural data"
    }

    MARKETS {
        string id PK
        string conditionId UK
        string slug
        string question
        list outcomes
        list events "Nested structural data"
    }

    TRADES {
        string transactionHash PK
        string conditionId FK
        string eventSlug FK
        string proxyWallet
        string side
        float price
        float size
        int timestamp
    }

    EVENTS ||--o{ MARKETS : "contains (via nested lists)"
    MARKETS ||--o{ TRADES : "receives (via conditionId)"
    EVENTS ||--o{ TRADES : "groups (via eventSlug)"
```

## Jupyter Notebook and code
To enable scientific reproducibility of our results we make our **scrips and data set are available for download [./notebook/](./notebook/)** 📥.



## Ask a Question

---

* For reporting bugs please use the [research-proj-governance/issues](https://github.com/johnnatan-messias/research-proj-governance/issues) page.


## License

---

If you find it useful, please consider citing our academic paper:

```
@inproceedings{Messias@Governance25,
  author = {Johnnatan Messias and Vabuk Pahari and Balakrishnan Chandrasekaran and Krishna P. Gummadi and Patrick Loiseau},
  title = {{Understanding Blockchain Governance: Analyzing Decentralized Voting to Amend DeFi Smart Contracts}},
  booktitle = {},
  month = {July},
  year = {2025}
}
```
