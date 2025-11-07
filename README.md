---

# TP 11 : Spring Data REST

---

## Réalisé par

**Abla MARGHOUB**

## Encadré par

**Pr. Mohamed LACHGAR**

## Module

**Techniques de Programmation Avancée**

## Établissement

**École Normale Supérieure - Université Cadi Ayyad**

---
# 1. Objectif du TP

L’objectif principal de ce TP est de:

-Concevoir et implémenter une API RESTful complète pour la gestion des comptes bancaires en utilisant Spring Boot et Spring Data REST.

-Comprendre la création et configuration d’un projet Spring Boot avec Spring Initializr.

-Manipuler la base de données H2 en mémoire via JPA/Hibernate.

-Explorer les fonctionnalités avancées de Spring Data REST (pagination, projections, relations, recherche personnalisée).

-Tester les endpoints REST avec SOAP UI (ou tout client REST).

# 2. Architecture technique
## 2.1 Stack technologique
| Composant           | Technologie utilisée                               |
| ------------------- | -------------------------------------------------- |
| Langage             | **Java 21**                                       |
| Accès aux données   | **Spring Data JPA**                                |
| Base de données     | **H2 (en mémoire)**                                |
| API REST            | **Spring Data REST**                                |
| Outil de génération | **Spring Initializr**                              |
| Outils de test      | **SoapUI**                               |
| Lombok              | Pour la génération automatique des getters/setters |
| Formats d’échange   | **JSON** et **XML**                                |
## 2.2 Structure du TP
<img width="578" height="827" alt="image" src="https://github.com/user-attachments/assets/94c6468c-4d29-44b9-9aeb-b57d9d94a4e6" />

# 3. Base de données
## 3.1 Configuration base de données

L’application utilise une base de données H2 en mémoire, configurée dans application.properties :

<img width="617" height="497" alt="image" src="https://github.com/user-attachments/assets/950f88e6-5544-4322-8caa-8eecdea0f7d9" />

**L’accès à la console H2 se fait via :** http://localhost:8082/h2-console

<img width="555" height="498" alt="image" src="https://github.com/user-attachments/assets/f2d3682f-104f-4fc1-99ea-d560742bfea1" />

## 3.2 Entités Principales
### Compte
<img width="679" height="413" alt="image" src="https://github.com/user-attachments/assets/bdc2edde-91e1-4c23-8f14-e2d57c4b7831" />

### Client
<img width="526" height="390" alt="image" src="https://github.com/user-attachments/assets/145840d6-5cab-4aba-afc5-1514020f7f7a" />

# 4. Fonctionnalités Principales
| Fonctionnalité                 | Méthode HTTP | Endpoint                                            | Description                                                                                            |
| ------------------------------ | ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Lister tous les comptes        | GET          | `/api/comptes`                                      | Récupère la liste de tous les comptes.                                                                 |
| Ajouter un compte              | POST         | `/api/comptes`                                      | Crée un nouveau compte dans la base de données.                                                        |
| Modifier un compte             | PUT          | `/api/comptes/{id}`                                 | Met à jour les informations d’un compte existant.                                                      |
| Supprimer un compte            | DELETE       | `/api/comptes/{id}`                                 | Supprime un compte existant.                                                                           |
| Lister les comptes d’un client | GET          | `/api/clients/{id}/comptes`                         | Récupère tous les comptes associés à un client spécifique.                                             |
| Rechercher par type            | GET          | `/api/comptes/search/byType?t=EPARGNE`              | Retourne tous les comptes d’un type donné (EPARGNE ou COURANT).                                        |
| Projection Solde uniquement    | GET          | `/api/comptes/{id}?projection=solde`                | Affiche uniquement le solde du compte.                                                                 |
| Projection Solde + Type        | GET          | `/api/comptes/{id}?projection=mobile`               | Affiche le solde et le type de compte.                                                                 |
| Projection Client              | GET          | `/api/comptes/{id}/client?projection=clientDetails` | Affiche le nom et l’email du client associé au compte.                                                 |
| Pagination                     | GET          | `/api/comptes?page=0&size=2`                        | Permet de limiter le nombre de comptes retournés par page.                                             |
| Tri                            | GET          | `/api/comptes?page=0&size=2&sort=solde,desc`        | Permet de trier les comptes par un attribut spécifique (ex : solde) en ordre croissant ou décroissant. |

# 5. Tests SOAP
**Test GET – Lister tous les comptes**
<img width="1225" height="731" alt="image" src="https://github.com/user-attachments/assets/e9b823f9-503d-49b1-933f-80785f2664b3" />
**Test POST – Ajouter un compte**
<img width="1174" height="497" alt="image" src="https://github.com/user-attachments/assets/a0bb0259-d965-4de3-b4e5-fa787e412c8e" />

**Test PUT – Modifier un compte**
<img width="1160" height="594" alt="image" src="https://github.com/user-attachments/assets/e6f0d3b2-e9cf-4c2a-aea1-741885138773" />

**Test DELETE – Supprimer un compte**
<img width="1139" height="579" alt="image" src="https://github.com/user-attachments/assets/05825912-65e8-4651-8094-578cfde3b1cb" />

**Test GET – Lister les comptes d’un client**
<img width="1179" height="582" alt="image" src="https://github.com/user-attachments/assets/bccd3b2e-6c75-4cb7-bc53-7ca479b3c200" />

**Test GET – Rechercher les comptes par type**
<img width="1177" height="732" alt="image" src="https://github.com/user-attachments/assets/9700e33d-f90a-44b1-864f-ee4feacb6269" />
<img width="1252" height="644" alt="image" src="https://github.com/user-attachments/assets/9fe23926-7bcc-4b55-9d0d-cb4f4c286ad9" />

**Test GET – Projection solde uniquement**
<img width="1187" height="466" alt="image" src="https://github.com/user-attachments/assets/b4f2ad10-4662-466f-9869-57799ee7833c" />

**Test GET – Projection solde et type**
<img width="1131" height="639" alt="image" src="https://github.com/user-attachments/assets/244965fc-b7a2-4533-bb7c-1b3583a70257" />

**Test GET – Projection client (nom et email)**
<img width="1190" height="517" alt="image" src="https://github.com/user-attachments/assets/8a26bc4b-ea00-4362-95c0-be5f4d88ed2d" />

**Test GET – Pagination des comptes**
<img width="1189" height="669" alt="image" src="https://github.com/user-attachments/assets/32c97ed5-5681-473a-a5cd-4fae6d825e3d" />

**Test GET – Tri des comptes par solde**
<img width="1181" height="740" alt="image" src="https://github.com/user-attachments/assets/62555b6e-cd9f-4258-9341-86ac8700f360" />
