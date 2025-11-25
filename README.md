# Manuscrit Check - n8n Workflow

**Nom du workflow :** `manuscrit-check`  
**Version :** 1.0  
**Auteur :** [Ton Nom]  
**Description :** Ce workflow automatise la gestion et le traitement des fichiers PDF de manuscrits. Il analyse les documents, extrait des métadonnées et interagit avec Airtable pour classer les fichiers acceptés ou refusés.  

---

## ⚙️ Fonctionnalités

1. **Surveillance de dossier local**
   - Détecte automatiquement les nouveaux fichiers ajoutés dans `/data/n8n-files`.
   - Prend en charge uniquement les fichiers PDF.

2. **Extraction et analyse**
   - Lit le contenu du fichier.
   - Extrait le texte brut.
   - Limite le texte aux 5000 premiers caractères pour l’analyse.
   - Passe le texte à un modèle LLM via Ollama pour identifier :
     - Auteur
     - Genre littéraire
     - Titre (s’il est mentionné)

3. **Calcul des métadonnées**
   - Nombre de caractères
   - Nombre de mots
   - Estimation du nombre de pages (1 page ≈ 2000 caractères)

4. **Gestion des fichiers**
   - Les fichiers acceptés sont copiés dans `/data/n8n-selected` et supprimés du dossier initial.
   - Les fichiers refusés sont copiés dans `/data/n8n-rejected` et également supprimés du dossier initial.

5. **Intégration Airtable**
   - Création de nouveaux enregistrements dans les tables :
     - `acceptés` → Manuscrits validés
     - `refusé` → Manuscrits rejetés
   - Vérification automatique des doublons pour éviter les insertions multiples.
  
6. 💡 **Extension IA :** Ce workflow utilise actuellement un modèle Ollama léger (`phi3:mini`) pour extraire auteur, titre et genre. Il est possible de remplacer ce modèle par un agent IA plus puissant, capable de réaliser des analyses plus complexes, comme résumer le manuscrit, détecter le style d’écriture, identifier des thèmes récurrents, ou même proposer une classification plus fine. Cela permet d’enrichir considérablement les métadonnées


---

## 🛠️ Prérequis

- n8n >= 1.0
- Accès local aux dossiers :
  - `/data/n8n-files`
  - `/data/n8n-selected`
  - `/data/n8n-rejected`
- Compte Airtable avec API token et accès aux bases suivantes :
  - `Manuscrits` avec tables `acceptés` et `refusé`
- Ollama Model (par ex. `phi3:mini`) configuré avec vos identifiants
- Node.js et dépendances n8n installés

---

## 🔧 Configuration

1. **Airtable**
   - Remplacer `YOUR_ID` et `YOUR_AIRTABLE` par vos identifiants Airtable dans les nodes correspondants.
   - S’assurer que la structure des colonnes correspond à celle du workflow.

2. **Ollama**
   - Configurer vos credentials Ollama pour le node `Ollama Model`.

3. **Dossiers locaux**
   - Créer les dossiers :
     ```bash
     mkdir -p /data/n8n-files
     mkdir -p /data/n8n-selected
     mkdir -p /data/n8n-rejected
     ```

---

## 📂 Structure du workflow

| Node | Fonction |
|------|----------|
| `Local File Trigger` | Détecte les fichiers ajoutés |
| `is pdf ?` | Vérifie que le fichier est un PDF |
| `Read/Write Files from Disk` | Lit le fichier et prépare les données |
| `Extract from File` | Extraction du texte brut |
| `Code in JavaScript1` | Tronque le texte à 5000 caractères |
| `Ollama Model` + `Basic LLM Chain1` | Analyse LLM pour extraire auteur, titre, genre |
| `get metadata` | Calcule nombre de mots, caractères, pages estimées |
| `setup metada` | Assemble les données pour Airtable |
| `If charcount > 10.000` | Vérifie si le manuscrit dépasse la limite de caractères |
| `Create a record` / `Create a record1` | Enregistre les données dans Airtable |
| `Read/Write Files from Disk[1-5]` | Gestion et déplacement des fichiers |
| `E
