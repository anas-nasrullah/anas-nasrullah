# Anas Nasrullah

**Information Systems Developer · Data Analytics**

I build web applications for small teams and use their operational data to answer practical questions. My work spans PHP and MySQL applications, Python analysis, and deployment on a self-hosted Debian server.

[Portfolio](https://anasnasrullah.my.id/) · [Interactive demos](https://anasnasrullah.my.id/#proyek) · [Research paper](https://doi.org/10.36341/rabit.v11i2.8365)

## Featured work

### [Net income forecasting for a medical practice](https://anasnasrullah.my.id/#case-prediksi-pendapatan-praktik-mandiri)

I built a financial reporting application and used 49 months of records to model monthly net income. The multiple linear regression model uses patient visits, operating expenses, and days open.

| Evaluation | Mean absolute percentage error |
| --- | ---: |
| Published model fitted to all 49 months | 7.88% |
| Follow-up test on the last 12 months using actual input values | 13.83% |

The second test assumes the month's visits, expenses, and days open are known. Forecasting those inputs in advance introduces additional uncertainty.

[Read the RABIT article](https://jurnal.univrab.ac.id/index.php/rabit/article/view/8365/3446) · Python, RapidMiner, PHP, MySQL

### [SIM Ananta · Practice management](https://anasnasrullah.my.id/#case-sim-ananta)

I expanded the finance application to connect registration, consultations, prescriptions, and payments in a single visit record.

One reporting problem involved patients who registered before a shift change and paid afterward. I assigned revenue to the registration shift while preserving the payment time for cash reconciliation.

PHP, MySQL, Docker, Python

## More projects

| Project | What I built |
| --- | --- |
| [Mora Lighting](https://anasnasrullah.my.id/#case-e-commerce-hiro-takashi-mura) | A product recommender that ranks similar lights using TF-IDF and cosine similarity, keeping price and availability separate from technical features. |
| [MRTC · Penilaian Khotib](https://anasnasrullah.my.id/#case-mrtc) | A review workflow where five evaluators assess recorded sermons and speakers receive a summary of their feedback. |
| [WhatsApp automation](https://anasnasrullah.my.id/#case-whatsapp-n8n) | An n8n workflow that routes text and images from WAHA and looks up answers in SQL. |
| [Dell OptiPlex home server](https://anasnasrullah.my.id/#case-server-dell) | A Proxmox host running Debian and Docker for my portfolio, databases, and automation workflows. |

The case studies include interactive examples so visitors can explore the workflows without access to internal systems.
