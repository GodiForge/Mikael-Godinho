<!-- Bannière d'en-tête (remplacez par votre propre image ou gardez un titre épuré) -->
<div align="center">
  <h1>Prénom NOM — Data Engineer & AI Infrastructure</h1>
  <p>
    <strong>Conception de pipelines scalables • Architectures Cloud • Systèmes RAG en production</strong>
  </p>
  <p>
    <a href="https://linkedin.com/in/votre-profil"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
    <a href="mailto:votre.email@domaine.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  </p>
</div>

---

### À propos
Data Engineer spécialisé dans la mise en production de solutions data et d'intelligence artificielle. Mon approche combine **rigueur d'ingénierie logicielle**, **optimisation des coûts cloud (FinOps)** et **création de valeur métier**.

---

### Projet Phare : Passage d'un Chatbot RAG du POC au MVP Scalable (Puls-Events)
> **Contexte :** Industrialisation d'un moteur de recommandation d'événements culturels en temps réel basé sur le NLP et une base vectorielle.

* **Défis relevés :** Implémentation d'une mémoire conversationnelle, filtrage géolocalisé, recherche web temps réel (agents IA), monitoring des performances et estimation des coûts BUILD/RUN.
* **Stack :** `Python` • `LangChain / smolagents` • `Vector DB` • `Docker` • `Cloud (AWS/GCP/Azure)` • `CI/CD`
* **Valeur ajoutée :** Architecture scalable prête pour la montée en charge avec suivi de la latence et de la satisfaction utilisateur.

```mermaid
flowchart LR
    U[Utilisateur + GPS] --> API[API Gateway / Backend]
    API --> MEM[(Mémoire Session)]
    API --> ORCH{Agent Orchestrateur}
    ORCH --> VDB[(Base Vectorielle\nÉvénements)]
    ORCH --> WEB[Recherche Web\nTemps Réel]
    VDB & WEB --> LLM[Génération RAG]
    LLM --> MON[Monitoring & Logs]
    LLM --> U
