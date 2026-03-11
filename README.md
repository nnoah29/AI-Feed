# AI-Feed : Workflow n8n de Veille IA automatisée

## 📝 Description
Ce workflow n8n automatise la veille technologique axée sur l'Intelligence Artificielle. Il récupère des articles à partir de plusieurs flux RSS, filtre les nouveautés, génère des résumés percutants grâce à l'IA (Google Gemini 2.0 Flash), et diffuse le contenu automatiquement sur WhatsApp et Discord.

## 🚀 Fonctionnement du Workflow

Voici les étapes clés réalisées par ce workflow :

1. **Déclenchement** : Se lance manuellement (via le bouton "Execute workflow").
2. **Récupération des sources** : Lit une liste de liens de flux RSS depuis un fichier Google Sheets (`Tech IA Intelligeance`).
3. **Lecture des flux RSS** : Extrait les derniers articles publiés sur ces sources.
4. **Filtrage par date** : Ne conserve automatiquement que les articles publiés au cours des **7 derniers jours**.
5. **Dédoublonnage (Anti-Spam)** : Compare les articles avec la base de données de l'onglet `Historiques` du Google Sheets pour s'assurer qu'aucun article n'est posté deux fois.
6. **Sauvegarde de l'historique** : Enregistre les nouveaux liens et dates dans l'historique.
7. **Traitement par l'IA (Gemini)** : Utilise un agent IA avancé pour analyser chaque nouvel article et créer :
   - Un **titre accrocheur** orienté innovation ou risque IA (intégrant des emojis comme 🔥🧠⚠️🚀).
   - Un **résumé percutant** de 2 à 3 phrases, mettant en évidence l'impact réel (tech, business, société), en évitant le ton journalistique classique.
8. **Diffusion Multicanal** : Le message formaté est envoyé simultanément sur :
   - 📱 **WhatsApp Business Cloud**
   - 💬 **Discord**

*(Note : Le workflow contient aussi quelques nœuds "Code" de normalisation et dédoublonnage potentiellement désactivés ou destinés à des évolutions futures).*

## 🛠️ Prérequis et Identifiants (Credentials)

Pour que ce workflow fonctionne correctement lors de l'importation dans votre instance n8n, vous devrez configurer les accès suivants :

- **Google Sheets OAuth2 API** : Nécessaire pour lire les flux et écrire l'historique.
- **Google Gemini (PaLM) API** : Clé API pour utiliser le modèle `gemini-2.0-flash`.
- **WhatsApp Business Cloud** : Configuration de l'application Meta pour l'envoi de messages WhatsApp.
- **Discord** : Webhook ou connexion bot pour publier dans le bon canal Discord.

## 📂 Configuration du Google Sheets

Ce workflow repose fortement sur un document Google Sheets spécifique (`Tech IA Intelligeance`). 
Si vous clonez ce workflow, veillez à reproduire la structure suivante :
- **Un onglet source** (ex: `Feuille 2`) listant les flux RSS avec au minimum une colonne contenant "URL du Flux RSS".
- **Un onglet cible** nommé `Historiques` (ou similaire) avec au minimum deux colonnes : `Date` et `Url`.

## 📦 Importation
Depuis l'interface de votre n8n, allez dans **Workflows** > **Import from File...** et sélectionnez le fichier `AI-Feed.json`. Vous serez ensuite invité à reconnecter vos propres identifiants (Credentials).
