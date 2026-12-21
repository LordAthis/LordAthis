# 🤖 AI & Multi-Purpose Homelab Cluster (`@LordAthis`)

<p>
  <a href="#-english-overview">🇬🇧 English</a> &nbsp;|&nbsp; <a href="#-magyar-%C3%B6sszefoglal%C3%B3">🇭🇺 Magyar</a> &nbsp;|&nbsp; <a href="../README.md">🇬🇧 Profile</a> &nbsp;|&nbsp; <a href="../README.hu.md">🇭🇺 Profil</a>
</p>

---

## 🇬🇧 English Overview

This public article series documents the design, construction, testing, and operation of a **self-hosted, cost-effective AI and multi-purpose server cluster** built largely from legacy enterprise hardware.

### 🏗️ Architecture & Key Design Decisions
* **Heterogeneous Compute Infrastructure:** Combining x86_64 enterprise servers (e.g., Dell XS23-TY3) with **multi-GPU compute nodes** (NVIDIA Tesla K80 cards exceeding **100+ GB total VRAM**) alongside **SUN SPARC T3-2** servers (6 CPUs, 512 GB RAM).
* **Smart Role Separation (x86_64 vs. SPARC64):** SPARC nodes operate as dedicated high-throughput database (TimescaleDB/PostgreSQL), API preprocessing, and storage nodes integrated via NFS/Ceph.
* **OS & Low-Latency Kernel:** Running **Debian 13** on x86_64 nodes with the **`PREEMPT_RT` real-time kernel** (`linux-image-rt-amd64`) targeting `<100 µs` latency, paired with Docker and Kubernetes.
* **Resilience & Monitoring:** **Ceph** (3x replication), daily **Restic** incremental backups with integrity checks (`restic check`), and **Prometheus + Grafana** monitoring.

### 📚 Published Articles (Logout.hu Series — in Hungarian)
1. **[Ismét egy "Idióta" A.I. Projekt, hogy meglovagolja az aktuális trendeket...](https://logout.hu/bejegyzes/ismet_egy_idiota_a_i_projekt_hogy_meglovagolja_az.html)**
2. **[AI (és másra is használt) Cluster építése – Második Cikk](https://logout.hu/bejegyzes/ai_es_masra_is_hasznalt_cluster_epitese_masodik_ci.html)**
3. **[AI Kérdés érkezett – 3600 soros Spagetti kód refaktorálása és budget](https://logout.hu/bejegyzes/ai_kerdes_erkezett_3600_soros_spagetti_kod_refakto.html)**

---

## 🇭🇺 Magyar összefoglaló

Ez a nyilvános cikksorozat egy **saját üzemeltetésű, költséghatékony AI- és többcélú szerverklaszter** tervezését, megépítését és üzemeltetését dokumentálja, használt nagyvállalati (enterprise) hardverekre alapozva.

### 🏗️ Architektúra és főbb műszaki megoldások
* **Heterogén számítási infrastruktúra:** x86_64-es szerverek (pl. Dell XS23-TY3) és **multi-GPU csomópontok** (NVIDIA Tesla K80 kártyák, összesen **100+ GB VRAM**) kombinálása **SUN SPARC T3-2** szerverekkel (6 CPU, 512 GB RAM).
* **Tudatos szerepkör-megosztás:** A SPARC gépek dedikált adatbázis- (TimescaleDB/PostgreSQL), API-előfeldolgozó és tároló node-ként működnek NFS/Ceph integrációval.
* **Alaprendszer és valós idejű kernel:** **Debian 13** + **`PREEMPT_RT`** kernel (`linux-image-rt-amd64`) a `<100 µs` alatti válaszidőért, Docker és Kubernetes alapokon.
* **Adatbiztonság és monitorozás:** Háromszoros replikációjú **Ceph**, napi **Restic** mentések integritás-ellenőrzéssel (`restic check`), valamint **Prometheus + Grafana**.

### 📚 Megjelent cikkek (Logout.hu sorozat)
1. **[Ismét egy "Idióta" A.I. Projekt, hogy meglovagolja az aktuális trendeket...](https://logout.hu/bejegyzes/ismet_egy_idiota_a_i_projekt_hogy_meglovagolja_az.html)**
2. **[AI (és másra is használt) Cluster építése – Második Cikk](https://logout.hu/bejegyzes/ai_es_masra_is_hasznalt_cluster_epitese_masodik_ci.html)**
3. **[AI Kérdés érkezett – 3600 soros Spagetti kód refaktorálása és budget](https://logout.hu/bejegyzes/ai_kerdes_erkezett_3600_soros_spagetti_kod_refakto.html)**
