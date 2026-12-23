# Voici mon projet **Petory**
Ceci est mon premier projet réalisé dans le cadre de ma formation DWWM, chez EPIE Formation.
Le projet n'est pas encore terminé, je continuerai de l'améliorer au fur et à mesure de ma formation.

## 🔗 Liens du projet
**Gestion de projet (Trello)** [Petory — Suivi Agile](https://trello.com/b/XuMgqWy8/petory-suivi-agile)
**Maquettes & Prototype (Figma)** [Petory_UI-UX_STAN-Teodora](https://www.figma.com/design/IeJ7rbbaUShN8ea6kg87ec/Petory_UI-UX_STAN-Teodora?node-id=43-3337&p=f&t=nI2ttX75Kn55nuU7-0)

## Installation

**Clôner le dépôt :**

    ```bash
    git clone https://github.com/DoraUst/petory-app.git
    cd petory-app
    ```
## Lancement Docker

 **Configurer les variables d'environnement :**
    Dupliquer le fichier `.env.example` en `.env` et renseigner vos identifiants :
    ```bash
    cp .env.example .env
    ```

**Lancer les conteneurs Docker :**
    ```bash
    docker compose up -d
    ```

**Se rendre sur la page d'attente :**
    Ouvrir [http://localhost:8080](http://localhost:8080) dans le navigateur.

**Arrêter les conteneurs :**
    ```bash
    docker compose down
    ```