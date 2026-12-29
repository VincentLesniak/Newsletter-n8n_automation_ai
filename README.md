# Persona

**Une newsletter personnalisée : chaque abonné reçoit les articles qui correspondent à ses centres d'intérêt, à l'heure qu'il a choisie.**

**Application testée avec 10 000 utilisateurs sur 24h à différentes intensités, plages horaires, etc.**
0.6% d'erreur était des tests de l'ancienne version, 100% reliability
<img width="1314" height="244" alt="image" src="https://github.com/user-attachments/assets/5fefd67a-84e5-4f3c-affc-0594cbc94615" />


Persona récupère l'actualité depuis des flux RSS, demande à une IA locale de noter chaque article par thème, puis envoie à chaque abonné sa propre sélection. Tout fonctionne avec **n8n** et **Docker**, sur une seule machine, sans service d'IA payant.

<img width="1611" height="954" alt="image" src="https://github.com/user-attachments/assets/3f2c9fa2-2106-4c7e-9a73-f8225d946209" />


## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Comment ça marche](#comment-ça-marche)
- [Captures d'écran](#captures-décran)
- [Installation](#installation)
- [Vérifier que tout fonctionne](#vérifier-que-tout-fonctionne)
- [Résultats mesurés](#résultats-mesurés)
- [Choix techniques](#choix-techniques)
- [Limites et améliorations](#limites-et-améliorations)

## Fonctionnalités

- **Inscription par chat**, avec un code PIN envoyé par e-mail.
- **Préférences modifiables** à tout moment : centres d'intérêt, heure de réception, abonnement.
- **Tri par IA locale** : chaque article reçoit une note de 1 à 10 par thème.
- **Envoi à la minute choisie** par chaque abonné.
- **Pertinence visible** : l'e-mail rappelle les goûts de l'abonné et affiche la note de chaque article.
- **Rattrapage automatique** : après une coupure, les abonnés dont l'heure est passée sont servis au redémarrage.

## Comment ça marche

<img width="1253" height="214" alt="image" src="https://github.com/user-attachments/assets/482c5f50-64e8-409b-a183-9cf12a357ba5" />


| Workflow | Rôle |
|---|---|
| `Persona_v2` | Gère l'inscription, la connexion et les préférences dans le chat |
| `Get_Actuality_v2` | Lit les flux RSS et ajoute les nouveaux articles à la base |
| `Sort_Articles_v2` | Fait noter les nouveaux articles par l'IA, thème par thème |
| `Newsletter_Generator_v2` | Compose et envoie les newsletters, chaque minute |

**La règle de sélection :** les articles des dernières 24 heures qui correspondent aux goûts de l'abonné, les mieux notés d'abord, 10 au maximum. À note égale, le plus récent passe devant. Si rien ne correspond, l'abonné reçoit un message qui le lui dit.

### Technologies

| Outil | Utilisation |
|---|---|
| [n8n](https://n8n.io) | Automatisation des quatre workflows |
| [MongoDB](https://www.mongodb.com) | Stockage des abonnés et des articles |
| [Ollama](https://ollama.com) + `qwen2.5:7b` | IA exécutée en local |
| [Mailpit](https://mailpit.axllent.org) | Boîte de réception de test |
| [Docker Compose](https://docs.docker.com/compose/) | Lancement de l'ensemble |

## Captures d'écran

### L'inscription dans le chat

<img width="1784" height="1021" alt="image" src="https://github.com/user-attachments/assets/32977cad-8772-4821-90f8-2f9e6be112e3" />

### Récupération des articles : `Get_Actuality_v2`

<img width="1737" height="196" alt="image" src="https://github.com/user-attachments/assets/2014cce5-ae64-41de-8338-6dfbef5a531c" />

### Tri par l'IA : `Sort_Articles_v2`

<img width="1703" height="319" alt="image" src="https://github.com/user-attachments/assets/37530e4f-c7ad-4c35-9d40-d287d7a202fd" />

### Envoi des newsletters : `Newsletter_Generator_v2`

<img width="1703" height="319" alt="image" src="https://github.com/user-attachments/assets/5e7085ee-4b10-437d-a3b5-c7a6f96fcd9e" />

### Les e-mails reçus dans Mailpit

<img width="1541" height="994" alt="image" src="https://github.com/user-attachments/assets/8f2a353e-65de-4927-af86-a8b115f26366" />

## Installation

### Prérequis

- Docker et Docker Compose
- Linux avec une puce graphique, exposée dans `/dev/dri`. Sans elle, retirez les deux lignes `devices` du service `ollama` et mettez `OLLAMA_IGPU_ENABLE=0` : l'IA utilisera le processeur, plus lentement.
- Quelques gigaoctets libres pour le modèle d'IA

### 1. Préparer les réglages

```bash
git clone <URL_DU_DEPOT> persona
cd persona/docker
cp env.example .env
```

Les ports, le fuseau horaire et les versions se changent dans `.env`. Le projet a été réalisé avec n8n `2.31.5` : pour retrouver le même comportement, mettez `N8N_VERSION=2.31.5`.

### 2. Démarrer les conteneurs et télécharger le modèle

```bash
docker compose up -d
docker exec persona_ollama ollama pull qwen2.5:7b
```

### 3. Créer les accès dans n8n

Ouvrez <http://localhost:5678>, créez votre compte, puis ajoutez trois *credentials* :

| Credential | Réglages |
|---|---|
| MongoDB | Connection string `mongodb://mongo:27017`, base `persona` |
| Ollama | Base URL `http://ollama:11434` |
| SMTP | Hôte `mailpit`, port `1025`, SSL/TLS désactivé, sans identifiant |

### 4. Importer les workflows

Depuis le dossier `docker` :

```bash
docker cp ../workflows persona_n8n:/tmp/workflows
docker exec persona_n8n n8n import:workflow --separate --input=/tmp/workflows
```

> Utilisez cette commande plutôt que l'import de l'interface : elle conserve les identifiants des workflows, dont le démarrage automatique a besoin.

Ouvrez ensuite chaque workflow et choisissez vos *credentials* dans les nœuds MongoDB, Ollama et SMTP, puis enregistrez.

### 5. Publier

```bash
docker compose restart n8n
```

Les quatre workflows sont publiés automatiquement à chaque démarrage de n8n.

## Vérifier que tout fonctionne

1. Dans n8n, ouvrez `Persona_v2`, cliquez sur **Open chat** et inscrivez-vous avec une heure proche.
2. Le code PIN arrive dans Mailpit : <http://localhost:8025>.
3. À l'heure choisie, la newsletter arrive au même endroit.

## Résultats mesurés

| Test | Résultat |
|---|---|
| 50 abonnés servis | 2,4 secondes |
| 500 abonnés servis | 23,3 secondes |
| 2 880 abonnés à servir en même temps | 2 880 servis, par groupes de 500 au maximum |
| Redémarrage de Docker | Les envois reprennent seuls |

Mesures faites sur un PC personnel, avec des abonnés fictifs et Mailpit. Un vrai service d'e-mail impose ses propres limites de débit.

## Choix techniques

- **L'IA travaille une fois par article, pas une fois par abonné.** Son temps de calcul ne dépend donc pas du nombre d'abonnés, et l'envoi ne l'attend jamais.
- **La date du dernier envoi remplace un simple « déjà reçu ».** Il n'y a rien à remettre à zéro à minuit, et un abonné servi aujourd'hui ne l'est pas deux fois.
- **Les abonnés sont sélectionnés dès que leur heure est passée**, et non à la minute exacte. Une coupure ne fait perdre aucun envoi de la journée.
- **L'IA reste en local.** Les données des abonnés ne partent pas vers un service d'IA externe.

<img width="1314" height="244" alt="image" src="https://github.com/user-attachments/assets/88fda805-dee6-49d0-9882-b1078c8877af" />


## Limites et améliorations

- [ ] Réserver les abonnés avant l'envoi : si n8n s'arrête entre l'envoi et l'enregistrement, un abonné peut recevoir deux fois le même e-mail.
- [ ] Protéger MongoDB par un mot de passe avant toute mise en ligne.
- [ ] Remplacer Mailpit par un vrai service d'e-mail.
- [ ] Supprimer automatiquement les anciens articles.

Les notes viennent d'un modèle d'IA : elles expliquent pourquoi un article est proposé, mais elles peuvent se tromper.

## Auteurs

Projet perfectionné par **Vincent Lesniak** et élaboré avec **Alison Dehaies**.
