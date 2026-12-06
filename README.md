<div align="center">
  <h1>GodiForge — Data Engineer & AI Infrastructure</h1>
  <p>
    <strong>De la modélisation de données et l'audit décisionnel au déploiement de systèmes RAG scalables</strong>
  </p>
  <p>
    <a href="https://github.com/GodiForge"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
    <a href="https://linkedin.com/in/votre-profil"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="mailto:votre.email@domaine.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  </p>
</div>

---

### À propos
Data Engineer orienté **mise en production, qualité des données et architectures scalables**. Mon parcours couvre l'ensemble du cycle de vie de la donnée : exploration statistique, conception de bases relationnelles, audit d'environnements BI/OLAP et industrialisation de pipelines IA (NLP & bases vectorielles).

---

### Projet Phare : Passage d'un Chatbot RAG du POC au MVP Scalable (P13 — Puls-Events)
> **Enjeu métier :** Transformer un prototype de recherche sémantique d'événements culturels (Open Agenda) en un service de production robuste, personnalisé et maîtrisé financièrement.

* **Architecture & Défis relevés :**
  * **Mémoire conversationnelle :** Gestion de l'historique utilisateur pour des recommandations contextuelles multi-tours.
  * **Contexte géographique optimisé :** Filtrage spatio-temporel des événements selon la localisation de l'utilisateur.
  * **Recherche web temps réel :** Intégration d'agents IA (`smolagents`) pour enrichir les réponses au-delà de l'index statique.
  * **Observabilité & FinOps :** Monitoring de la latence/satisfaction utilisateur et modélisation des coûts **BUILD** et **RUN (OPEX)** sur le cloud.
* **Stack :** `Python` • `Vector DB` • `NLP / RAG` • `smolagents` • `Docker` • `Cloud` • `CI/CD`

```mermaid
flowchart LR
    U[Utilisateur + GPS] --> API[API Backend]
    API --> MEM[(Mémoire Session)]
    API --> ORCH{Agent Orchestrateur\nsmolagents}
    ORCH --> VDB[(Base Vectorielle\nOpen Agenda)]
    ORCH --> WEB[Recherche Web\nTemps Réel]
    VDB & WEB --> LLM[Génération RAG]
    LLM --> MON[Monitoring & Logs]
    LLM --> U
