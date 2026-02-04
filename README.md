# Projet de Fin de Cours - IA Generative Bachelor 3A (2025)

Bienvenue sur le depot officiel pour la soumission du projet de fin de cours sur l'IA Generative pour les etudiants de Bachelor 3A.

## Instructions de Soumission

1.  **Forkez ce depot :** Chaque groupe doit creer un "fork" de ce depot pour y travailler.
2.  **Creez un dossier pour votre groupe :** A la racine de votre fork, creez un dossier unique pour votre groupe (ex: `groupe-alpha`, `projet-rag-chatbot`, etc.).
3.  **Placez vos livrables :** Tous vos livrables (code, `README.md` de votre projet, slides, etc.) doivent etre places a l'interieur de ce dossier.
4.  **Soumettez via une Pull Request :** Une fois votre projet termine, creez une Pull Request depuis votre fork vers le depot principal. La PR doit etre soumise au plus tard **le 25 fevrier 2026** (avant-veille de la soutenance).

## Date de Soutenance

**27 fevrier 2026**

## Sujets Proposes

Voici quelques pistes de sujets. Vous etes encourages a proposer les votres.

### Categorie : Agents et Systemes Intelligents

1.  **Agent RAG pour la documentation du cours**
    *   Description : Creer un chatbot capable de repondre aux questions des etudiants sur le contenu du cours en se basant sur les supports fournis (notebooks, slides).
    *   Technologies cles : RAG, Base de donnees vectorielle, LangChain/Semantic Kernel.
    *   Difficulte : ★★ (Intermediaire)

2.  **Tuteur de code adaptatif**
    *   Description : Developper un agent qui aide les etudiants a apprendre un concept de programmation (Python, C#) en posant des questions et en expliquant les erreurs.
    *   Technologies cles : Prompt engineering avance (role, CoT), analyse de code.
    *   Difficulte : ★★★ (Avance)

3.  **Simulateur de Scenario Ludique Multi-Agents**
    *   Description : Concevoir une simulation textuelle (escape game, mini-jeu de role) ou plusieurs agents IA dotes de personnalites distinctes doivent interagir pour atteindre un objectif.
    *   Technologies cles : Semantic Kernel (AgentGroupChat), strategies de conversation.
    *   Difficulte : ★★★ (Avance)

4.  **Agent de Recherche Documentaire Intelligent**
    *   Description : Un agent capable de rechercher, synthetiser et citer des sources sur un sujet donne a partir du web ou d'une base de documents.
    *   Technologies cles : Function Calling, Web Search API, RAG.
    *   Difficulte : ★★ (Intermediaire)

### Categorie : Applications Metier

5.  **Veille Concurrentielle Automatisee**
    *   Description : Creez un agent qui collecte des informations sur des sites web (actualites, produits) et synthetise les informations cles dans un rapport de veille.
    *   Technologies cles : Scraping web, analyse et synthese de texte.
    *   Difficulte : ★★★ (Avance)

6.  **Generateur de Quiz Educatif**
    *   Description : Developpez un outil qui genere automatiquement des QCM ou des questions ouvertes a partir d'un document (cours, article).
    *   Technologies cles : Extraction d'entites, generation de texte, Structured Outputs.
    *   Difficulte : ★★ (Intermediaire)

7.  **Chatbot FAQ pour une Entreprise Fictive**
    *   Description : Concevez un chatbot qui repond aux questions frequentes des clients d'une entreprise en se basant sur une base de connaissances.
    *   Technologies cles : RAG, Prompt Engineering, Semantic Kernel.
    *   Difficulte : ★★ (Intermediaire)

### Categorie : Generation Multimedia et Creative

8.  **Generateur d'histoires multimodales**
    *   Description : Developper une application qui genere une histoire courte et illustre chaque paragraphe avec une image generee.
    *   Technologies cles : API OpenAI (GPT-4o, DALL-E 3) ou modeles locaux.
    *   Difficulte : ★★★ (Avance)

9.  **Createur de Posts pour Reseaux Sociaux**
    *   Description : Un outil qui genere des textes et des visuels adaptes a differentes plateformes (LinkedIn, Instagram, Twitter) a partir d'un brief.
    *   Technologies cles : Generation de texte, generation d'images, adaptation de ton.
    *   Difficulte : ★★ (Intermediaire)

10. **Assistant de Traduction et Localisation**
    *   Description : Developpez un outil qui traduit des textes tout en adaptant le ton et le style culturel pour une audience cible.
    *   Technologies cles : LLM multilingue, prompt engineering pour le style.
    *   Difficulte : ★★ (Intermediaire)

### Categorie : Outils de Developpement et d'Analyse

11. **Analyseur de Sentiments pour Avis Clients**
    *   Description : Concevoir un outil qui analyse les avis clients (texte) et classe les sentiments (positif, negatif, neutre) avec une justification.
    *   Technologies cles : Classification de texte, Structured Outputs.
    *   Difficulte : ★★ (Intermediaire)

12. **Generateur de Tests Unitaires**
    *   Description : Un outil qui prend une fonction en entree et genere automatiquement des tests unitaires pertinents.
    *   Technologies cles : Analyse de code, generation de code, prompt engineering.
    *   Difficulte : ★★★ (Avance)

13. **Assistant de Documentation de Code**
    *   Description : Developpez un agent qui analyse un fichier de code et genere une documentation (docstrings, README).
    *   Technologies cles : Analyse de code, generation de texte.
    *   Difficulte : ★★ (Intermediaire)

### Categorie : IA Hybride et Avancee (Bonus)

Ces sujets sont plus ambitieux et s'appuient sur des notebooks avances du cours. Ils peuvent donner lieu a des bonus de notation.

14. **Agent d'Argumentation Logique**
    *   Description : Utilisez une bibliotheque de logique symbolique (TweetyProject) pour creer un agent capable d'analyser la validite d'arguments.
    *   Technologies cles : TweetyProject (via JPype), LLM pour l'analyse informelle.
    *   Ressources : Notebooks Tweety (D:\dev\CoursIA\MyIA.AI.Notebooks\SymbolicAI\Tweety\)
    *   Difficulte : ★★★★ (Tres avance)

15. **Assistant de Preuve Mathematique**
    *   Description : Explorez l'integration entre LLM et un prouveur de theoremes (Lean) pour assister la construction de preuves.
    *   Technologies cles : Lean 4, LLM (GPT-4 ou Claude), feedback loop.
    *   Ressources : Notebooks Lean (D:\dev\CoursIA\MyIA.AI.Notebooks\SymbolicAI\Lean\)
    *   Difficulte : ★★★★ (Tres avance)

16. **Systeme de Recommandation Probabiliste**
    *   Description : Utilisez la programmation probabiliste (Infer.NET) pour creer un systeme de recommandation bayesien.
    *   Technologies cles : Infer.NET, C#, modeles graphiques.
    *   Ressources : Notebooks Infer (D:\dev\CoursIA\MyIA.AI.Notebooks\Probas\Infer\)
    *   Difficulte : ★★★★ (Tres avance)

---

## Ressources du Cours

Les notebooks du cours sont disponibles dans le depot :
`D:\dev\CoursIA\MyIA.AI.Notebooks\GenAI`

### Notebooks Essentiels

| Notebook | Description |
|----------|-------------|
| `Texte/1_OpenAI_Intro.ipynb` | Introduction a l'API OpenAI |
| `Texte/2_PromptEngineering.ipynb` | Techniques de prompt engineering |
| `Texte/3_Structured_Outputs.ipynb` | Sorties structurees (JSON, schemas) |
| `Texte/4_Function_Calling.ipynb` | Appel de fonctions et agents |
| `Texte/5_RAG_Modern.ipynb` | Retrieval-Augmented Generation |
| `SemanticKernel/01-SemanticKernel-Intro.ipynb` | Introduction a Semantic Kernel |
| `SemanticKernel/03-SemanticKernel-Agents.ipynb` | Agents avec Semantic Kernel |

---

## Criteres d'Evaluation

1. **Fonctionnalite (40%)** : Le projet fonctionne-t-il comme decrit ?
2. **Qualite technique (25%)** : Code propre, bien structure, documente.
3. **Innovation/Creativite (15%)** : Originalite de l'approche ou des fonctionnalites.
4. **Presentation (20%)** : Clarte de la demonstration et du README.

---

Pour toutes les autres informations (planning, details), veuillez vous referer aux supports fournis en cours.

Bon projet a tous !
