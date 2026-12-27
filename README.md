<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Cours to CSV — Générateur de Quiz IA

Transforme un cours en cartes de révision : on colle le texte du cours (ou
on importe un fichier), l'IA de Google Gemini en extrait des paires
question/réponse, et on exporte le résultat en CSV, prêt à importer dans
Anki, Quizlet ou Excel.

## Fonctionnalités

- Saisie du cours par copier-coller, ou import d'un fichier `.txt` / `.md`.
- Génération des questions-réponses par Gemini (`@google/genai`), avec
  états de chargement, d'erreur et de succès dans l'interface.
- Aperçu des paires question/réponse générées, avec compteur.
- Export CSV en un clic (`quiz-AAAA-MM-JJ.csv`), bouton de téléchargement
  aussi accessible en bas d'écran sur mobile.
- Interface en français, pensée pour réviser vite à partir de ses notes.

## Lancer en local

Prérequis : Node.js, et une clé API Gemini.

```bash
npm install
```

Créer un fichier `.env.local` à la racine avec la clé :

```
GEMINI_API_KEY=votre-clé-gemini
```

Puis :

```bash
npm run dev        # serveur de développement Vite
npm run build      # build de production dans dist/
npm run preview    # prévisualiser le build
```

L'app a aussi été créée dans AI Studio :
https://ai.studio/apps/drive/1i4oRQP1086mh4_-Stjjo4ZN-BQs2Lc04

## Comment ça marche

1. Coller le contenu pédagogique ou importer un fichier texte.
2. Cliquer sur « Générer les Questions-Réponses » pour extraire les
   concepts clés.
3. Relire les résultats, puis télécharger le CSV.
4. Importer le CSV dans Anki, Quizlet ou Excel.

## Structure du projet

```
Cours-to-csv/
├── App.tsx            # Interface principale (saisie, génération, résultats)
├── index.tsx          # Point d'entrée React
├── index.html         # Page hôte
├── types.ts           # Types (QAPair, GenerationStatus)
├── services/          # Appel à l'API Gemini
├── utils/             # Export CSV
├── vite.config.ts     # Configuration Vite
└── metadata.json      # Métadonnées AI Studio
```

## Stack technique

- React 19 + TypeScript, build avec Vite.
- `@google/genai` pour la génération des questions-réponses via Gemini.
- `lucide-react` pour les icônes.
