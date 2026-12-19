# 🤖 AI & Multi-Purpose Homelab Cluster (`@LordAthis`)

<p>
  <a href="#-english-overview">🇬🇧 English</a> &nbsp;|&nbsp; <a href="#-magyar-%C3%B6sszefoglal%C3%B3">🇭🇺 Magyar</a> &nbsp;|&nbsp; <a href="../README.md">⬅️ Back to Profile</a>
</p>

---

## 🇬🇧 English Overview

This project documents the design, construction, testing, and operation of a **self-hosted, cost-effective AI and multi-purpose server cluster** built largely from legacy enterprise hardware. The core philosophy is maximizing real-world compute capacity, VRAM pool size, fault tolerance, and full data sovereignty without relying on expensive cloud server rentals.

### 🏗️ Architecture & Key Design Decisions

* **Heterogeneous Compute Infrastructure:** Combining x86_64 enterprise servers (e.g., Dell XS23-TY3) with **multi-GPU compute nodes** (NVIDIA Tesla K80 cards exceeding **100+ GB total VRAM**) alongside **SUN SPARC T3-2** servers (6 CPUs, 512 GB RAM, massive thread density).
* **Smart Role Separation (x86_64 vs. SPARC64):** Rather than forcing unstable SPARC64 container builds into the main Kubernetes scheduler, SPARC nodes operate as dedicated high-throughput database (e.g., TimescaleDB/PostgreSQL), API preprocessing, and storage nodes integrated via NFS/Ceph.
* **OS & Low-Latency Kernel:** Running **Debian 13** on x86_64 nodes with the **`PREEMPT_RT` real-time kernel** (`linux-image-rt-amd64`) targeting `<100 µs` latency for real-time API and AI inference pipelines, paired with Docker and Kubernetes orchestration.
* **Resilience, Storage & Monitoring:**
  * **Ceph** distributed storage with 3x replication.
  * Daily incremental backups via **Restic** to external NAS / cloud (e.g., Backblaze B2) with automated integrity verification (`restic check` / CRC & hash checks).
  * Hardware health and telemetry monitoring with **Prometheus & Grafana**.
* **Pragmatic AI Strategy:** Running pre-trained models (7B–16B+ parameters via model parallelism across the 100+ GB VRAM pool) and multi-agent AI workflows locally, reserving cloud GPU instances strictly for heavy training bursts if ever needed.

### 📚 Published Articles (Logout.hu Series — in Hungarian)

1. **[Ismét egy "Idióta" A.I. Projekt, hogy meglovagolja az aktuális trendeket...](https://logout.hu/bejegyzes/ismet_egy_idiota_a_i_projekt_hogy_meglovagolja_az.html)**  
   *Part 1:* Introducing the vision, motivation, and kickoff of the home-built AI cluster project.
2. **[AI (és másra is használt) Cluster építése – Második Cikk](https://logout.hu/bejegyzes/ai_es_masra_is_hasznalt_cluster_epitese_masodik_ci.html)**  
   *Part 2:* Hardware-software architecture, legacy hardware trade-offs, SUN SPARC T3-2 integration strategies, Debian 13 + `PREEMPT_RT` kernel configuration, CUDA/VRAM planning (100+ GB), Ceph, and Restic backup integrity.
3. **[AI Kérdés érkezett – 3600 soros Spagetti kód refaktorálása és budget](https://logout.hu/bejegyzes/ai_kerdes_erkezett_3600_soros_spagetti_kod_refakto.html)**  
   *Part 3:* Practical comparison and debate-starter on using budget-friendly AI tools and multi-agent workflows (e.g., Grok, Fetch.ai / ASI:One, Claude, iterative chunking, cross-checking models) to refactor a 3,600-line legacy codebase.

### 🗺️ Planned Roadmap

* Project goals & architectural rationale
* Complete hardware inventory & topology
* Hardware stress-testing & firmware verification
* Segmented internal, terminal, and isolated internet networking
* Debian 13, Kubernetes, Docker, VM quotas, monitoring, and automated backup deployment
* Lessons learned & troubleshooting log

---

## 🇭🇺 Magyar összefoglaló

Ez a projekt egy **saját üzemeltetésű, költséghatékony AI- és többcélú szerverklaszter** tervezését, megépítését, tesztelését és üzemeltetését dokumentálja, nagyrészt használt nagyvállalati (enterprise) hardverekre alapozva. A cél a maximális VRAM-kapacitás, a hibatűrés és a teljes adatszuverenitás elérése anélkül, hogy méregdrága felhős szerverbérlésre lenne szükség.

### 🏗️ Architektúra és főbb műszaki megoldások

* **Heterogén számítási infrastruktúra:** x86_64-es szerverek (pl. Dell XS23-TY3) és **multi-GPU csomópontok** (NVIDIA Tesla K80 kártyák, összesen **100+ GB VRAM**) kombinálása **SUN SPARC T3-2** szerverekkel (6 CPU, 512 GB RAM, kiemelkedő szálkezelési kapacitás).
* **Tudatos szerepkör-megosztás (x86_64 vs. SPARC64):** Mivel a SPARC64 (big-endian RISC) architektúrára nem kifizetődő natív Docker/Kubernetes image-eket karbantartani, a SPARC gépek dedikált adatbázis- (pl. TimescaleDB/PostgreSQL), API-előfeldolgozó és tároló node-ként működnek, NFS vagy Ceph segítségével integrálva a klaszterbe.
* **Alaprendszer és valós idejű kernel:** **Debian 13** az x86_64 csomópontokon **`PREEMPT_RT`** kernellel (`linux-image-rt-amd64`) a `<100 µs` alatti válaszidőért a valós idejű API-feldolgozásnál, Docker és Kubernetes alapokon.
* **Adatbiztonság, tárolás és monitorozás:**
  * **Ceph** elosztott tároló háromszoros replikációval.
  * Napi inkrementális mentések **Restic** segítségével külső NAS-ra vagy felhőbe (pl. Backblaze B2), rendszeres integritás-ellenőrzéssel (`restic check`, CRC/hash).
  * Folyamatos hardver- és rendszer-egészségügyi monitorozás **Prometheus + Grafana** párossal.
* **Pragmatikus AI-stratégia:** Előtanított modellek (7B–16B+ paraméter, akár model parallelismmel a 100+ GB VRAM-on) és többágenses (multi-agent) munkafolyamatok helyi futtatása, míg extrém tanítási igényeknél opcionálisan csak a tiszta számítási kapacitás bérlése.

### 📚 Megjelent cikkek (Logout.hu sorozat)

1. **[Ismét egy "Idióta" A.I. Projekt, hogy meglovagolja az aktuális trendeket...](https://logout.hu/bejegyzes/ismet_egy_idiota_a_i_projekt_hogy_meglovagolja_az.html)**  
   *1. cikk:* A projekt indítása, alapötlete és motivációja.
2. **[AI (és másra is használt) Cluster építése – Második Cikk](https://logout.hu/bejegyzes/ai_es_masra_is_hasznalt_cluster_epitese_masodik_ci.html)**  
   *2. cikk:* Hardver-szoftver struktúrák, régebbi enterprise vasak kihívásai, SUN SPARC T3-2 integráció, Debian 13 + `PREEMPT_RT` kernel, CUDA/VRAM stratégia (100+ GB), Ceph és Restic mentési rendszer.
3. **[AI Kérdés érkezett – 3600 soros Spagetti kód refaktorálása és budget](https://logout.hu/bejegyzes/ai_kerdes_erkezett_3600_soros_spagetti_kod_refakto.html)**  
   *3. cikk:* Szakmai vitaindító és összehasonlítás arról, hogyan bízható költséghatékonyan több AI-eszközre és ügynök-alapú munkafolyamatra (pl. Grok, Fetch.ai / ASI:One, Claude, darabolás és keresztellenőrzés) egy 3600 soros spagetti kód refaktorálása.

### 🗺️ Tervezett folytatás

* A projekt céljai és a klaszter felépítésének részletes indoklása
* Teljes hardverösszesítő és hálózati topológia
* Hardvertesztelés és firmware-ellenőrzés
* Elkülönített belső, terminál- és internetes hálózatok konfigurálása
* Debian 13, Kubernetes, Docker, VM-kvóták, monitorozás és automatizált mentések élesítése
* A megvalósítás során felmerült hibák és megoldásaik gyűjteménye
