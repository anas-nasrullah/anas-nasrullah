# Anas Nasrullah

**Information Systems Developer · Data Analytics**  
Tangerang, Indonesia

I started by reconciling daily payments at a medical practice. Today I build PHP and MySQL applications to manage visits and payments, analyze revenue with Python, and deploy services on my own Debian server.

[Portfolio](https://anasnasrullah.my.id/) · [Interactive demos](https://anasnasrullah.my.id/#proyek) · [YouTube](https://www.youtube.com/anasnasrullah) · [Research paper](https://doi.org/10.36341/rabit.v11i2.8365)

## Featured work

### [Net income forecasting for a medical practice](https://anasnasrullah.my.id/proyek.php?slug=prediksi-pendapatan-praktik-mandiri)

I built a financial reporting application that uses multiple linear regression to estimate monthly net income from patient visits, operating expenses, and days open. I checked the Python calculations against RapidMiner.

| Evaluation | Mean absolute percentage error |
| --- | ---: |
| Published model fitted to all 49 months | 7.88% |
| Follow-up study with 52 months of records, tested on the final 12 months using observed inputs | 13.83% |

These figures answer different questions. The first measures fit to historical records. The second measures performance on held-out months with known inputs. Forecasting the inputs adds uncertainty.

[Read the RABIT article](https://jurnal.univrab.ac.id/index.php/rabit/article/view/8365/3446) · Python, RapidMiner, PHP, MySQL

### [SIM Ananta · Practice management](https://anasnasrullah.my.id/proyek.php?slug=sim-ananta)

I expanded the finance application to connect registration, consultations, prescriptions, and payments in a single visit record.

One reporting problem involved patients who registered before a shift change and paid afterward. I assigned revenue to the registration shift while preserving the payment time for cash reconciliation.

**Stack** · PHP, MySQL, Docker, Python

## More projects

| Project | What I built |
| --- | --- |
| [Mora Lighting](https://anasnasrullah.my.id/proyek.php?slug=e-commerce-hiro-takashi-mura) | A product recommender that ranks similar lights using TF-IDF and cosine similarity, keeping price and availability separate from technical features. |
| [MRTC · Penilaian Khotib](https://anasnasrullah.my.id/proyek.php?slug=mrtc) | A review workflow where five evaluators assess recorded sermons and speakers receive a summary of their feedback. |
| [WhatsApp automation](https://anasnasrullah.my.id/proyek.php?slug=whatsapp-n8n) | An n8n workflow that routes text and images from WAHA and looks up answers in SQL. |
| [Dell OptiPlex home server](https://anasnasrullah.my.id/proyek.php?slug=server-dell) | A Proxmox host running Debian and Docker for my portfolio, databases, and automation workflows. |

## Get in touch

For interviews or project inquiries, [contact me through my portfolio](https://anasnasrullah.my.id/#kontak). You can also [try the interactive demos](https://anasnasrullah.my.id/#proyek) using sample data.
