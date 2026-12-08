# TP6 · gRPC between services

Graduate Java lab replacing an internal REST call with gRPC and Protocol Buffers while retaining the REST API.

## Dépôt et architecture

Dépôt GitHub de ce TP : [Amalkaraoud/TP6-MS](https://github.com/Amalkaraoud/TP6-MS) · Série complète : [dossier TP6-MS](https://github.com/Amalkaraoud/Architecture-Microservices/tree/main/TP6-MS)

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#ffffff','primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','textColor':'#000000','clusterBkg':'#ffffff','clusterBorder':'#000000','edgeLabelBackground':'#ffffff','titleColor':'#000000'}}}%%
flowchart TB
    C["Client"] --> G["gateway-service :8888"]
    G --> S
    subgraph S["Services métier"]
        direction LR
        H["historique-service<br>:8082"] -->|"gRPC"| K["calcul-service<br>:8081 et :8083<br>gRPC :9091 et :9093"]
    end
    S -.->|"inscription"| E["eureka-service :8761<br>(annuaire)"]
    G -.->|"recherche"| E
    R[("Dépôt Git")] --> F["config-service :9999"]
    F -.->|"configuration"| S
```

L'appel entre les deux services métier passe de HTTP à gRPC ; le client lit les instances dans Eureka.

## Portfolio overview

**Problem.** Change the internal calculation call while retaining the application’s REST entry points.

**Implementation.** The history service discovers calculation instances through Eureka, reads gRPC port metadata and calls a generated blocking stub.

**Evidence and scope.** The report documents local unary and streaming tests. It provides implementation evidence within the lab setup.

**Coursework by Amal Karaoud** · [Full course series](https://github.com/Amalkaraoud/Architecture-Microservices)

---

# TP6 — Microservices « Calculatrice » avec gRPC et Protocol Buffers

**Auteure : Amal Karaoud** — Master professionnel systèmes, réseaux et cloud computing, Faculté des sciences de Sfax.
Matière : Architecture MicroServices (MPSRCC1) — enseignantes : Corinne Amel ZAYANI, Amal ABID — 2026-2027.

## Objectif

`calcul-service` expose, à côté de son API REST (inchangée), un serveur gRPC (`calcul.Calcul/Calculer`, plus le flux `Table`). `historique-service` remplace OpenFeign par un client gRPC : il trouve les instances de `calcul-service` dans Eureka, lit leur métadonnée `grpc.port`, les sollicite à tour de rôle et appelle un stub bloquant. La passerelle, le serveur de configuration et Swagger UI ne changent pas.

Réponses aux questions des parties A à E et aux 12 questions de synthèse : **[REPONSES.md](REPONSES.md)**.

| Programme | Port REST | Port gRPC |
|---|---|---|
| eureka-service | 8761 | — |
| config-service | 9999 | — |
| calcul-service (instances 1 et 2) | 8081 / 8083 | 9091 / 9093 |
| historique-service | 8082 | — |
| gateway-service | 8888 | — |

## Prérequis

JDK 17 ou plus, Maven 3.9+ (celui d'IntelliJ IDEA convient), accès Internet à la première compilation (téléchargement de `protoc`), Postman pour gRPC, ports ci-dessus libres. Spring Boot 4.0.9, Spring Cloud 2025.1.2, Spring gRPC 1.0.3.

Le dépôt de configuration `calculatrice-config-repo` est fourni dans `calculatrice-config-repo.zip` (avec son `.git`). Décompressez-le et indiquez son chemin à `config-service` :

```bash
unzip calculatrice-config-repo.zip -d /chemin/cfg
export CONFIG_REPO_URI=file:///chemin/cfg/calculatrice-config-repo      # PowerShell : $env:CONFIG_REPO_URI = 'file:///C:/chemin/cfg/calculatrice-config-repo'
```

## Démarrage rapide

Dans IntelliJ IDEA : une configuration d'exécution par programme (`Calcul-8083` reçoit `--server.port=8083 --spring.grpc.server.port=9093`), lancées dans l'ordre ci-dessous. En ligne de commande :

```bash
mvn clean package -DskipTests
java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.grpc.server.port=9093
java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar
java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
```

Résultats attendus, vérifiés sur ce dépôt (compilation `BUILD SUCCESS`, `mvn test` : 3 tests sans échec) :

| Contrôle | Résultat |
|---|---|
| Consoles de `calcul-service` | `Tomcat started on port 8081`, `gRPC Server started, listening on address: [/0.0.0.0:9091]` (idem 8083 / 9093) |
| `GET :8761/eureka/apps/CALCUL-SERVICE` | `<grpc.port>9091</grpc.port>` et `<grpc.port>9093</grpc.port>` |
| `GET :8081/calcul/config`, `GET :8082/operations/config` | profil `default`, `maxOperande` 2000, `maxOperations` 50 |
| `POST :8082/operations` `{"operateur":"somme","a":8,"b":2}` | `201`, `resultat` 10.0, trace `gRPC -> …:9091` puis `…:9093` en alternance |

## Résultats, dans l'ordre de l'énoncé

### B — Contrat `calcul.proto` et code généré

![protobuf:generate](screenshots/tp6-01-protobuf-generate.jpg)
*`mvn clean compile` : `protobuf:generate` s'exécute avant la compilation Java.*

![BUILD SUCCESS](screenshots/tp6-02-build-success.jpg)
*Les six projets du réacteur sont en `SUCCESS`.*

![CalculGrpc.java](screenshots/tp6-03-code-genere-CalculImplBase.jpg)
*`CalculGrpc.java` ouvert sur `CalculImplBase`, avec les six classes générées.*

### C — `calcul-service` serveur gRPC

![Console 8081](screenshots/tp6-06-console-calcul-8081.jpg)
*Instance 1 : Tomcat sur 8081, service `calcul.Calcul` enregistré, serveur gRPC sur 9091.*

![Console 8083](screenshots/tp6-07-console-calcul-8083.jpg)
*Instance 2 : Tomcat sur 8083, serveur gRPC sur 9093, traces gRPC puis trace REST `somme 2+3`.*

![Eureka](screenshots/tp6-04-eureka-dashboard.jpg)
*Tableau de bord Eureka : `CALCUL-SERVICE` avec deux instances.*

![Métadonnées Eureka](screenshots/tp6-05-eureka-grpc-port.jpg)
*`/eureka/apps/CALCUL-SERVICE` : chaque instance publie sa métadonnée `grpc.port` (9091 et 9093).*

**C.5 — test avec Postman (réflexion du serveur, sans fichier `.proto`)**

| N° | Adresse | Message | Statut | Réponse |
|---|---|---|---|---|
| 1 | :9091 | `somme 8, 2` | 0 OK | 10, port 8081 |
| 2 | :9093 | `produit 6, 7` | 0 OK | 42, port 8083 |
| 3 | :9091 | `division 7, 2` | 0 OK | 3.5 |
| 4 | :9091 | `division 7, 0` | 3 INVALID_ARGUMENT | « Erreur : Division par 0 impossible » |
| 5 | :9091 | `racine 9, 0` | 3 INVALID_ARGUMENT | « Erreur : Operateur inconnu : racine » |
| 6 | :9091 | `somme 5000, 1` | 3 INVALID_ARGUMENT | « Erreur : operande hors limite (max 2000) » |
| 7 | :9091 | `somme` sans `a` ni `b` | 0 OK | 0 (valeurs par défaut de proto3) |

![Réflexion](screenshots/tp6-08-postman-reflexion.jpg)
*Postman liste `calcul.Calcul` et `grpc.health.v1.Health` par réflexion. Même résultat rejoué par un client de réflexion v1 sur le build final : [`logs/reflexion-grpc.txt`](logs/reflexion-grpc.txt) (`Calculer` unaire, `Table` en flux, santé `SERVING`).*

![Requête 1](screenshots/tp6-09-calculer-9091.jpg)
*Requête 1 : `0 OK`, `resultat: 10`, `port: 8081`.*

![Requête 2](screenshots/tp6-10-calculer-9093.jpg)
*Requête 2 : `0 OK`, `resultat: 42`, `port: 8083`.*

![Requête 4](screenshots/tp6-11-invalid-argument-division.jpg)
*Requête 4 : statut `3 INVALID_ARGUMENT` avec le détail de l'erreur, sans message de réponse.*

![Requête 6](screenshots/tp6-12-invalid-argument-limite.jpg)
*Requête 6 : la limite du dépôt de configuration s'applique aussi en gRPC.*

![Requêtes 3, 5 et 7](screenshots/tp6-24-c5-requetes-3-5-7.jpg)
*Requêtes 3, 5 et 7 : `3.5`, opérateur inconnu, valeurs par défaut proto3.*

### D — `historique-service` client gRPC

| N° | Requête sur `:8082/operations` | Statut | Réponse |
|---|---|---|---|
| 1 | POST `somme 8, 2` | 201 | `{"id":1,…,"resultat":10.0}` |
| 2 | POST `produit 6, 7` | 201 | `resultat` 42.0 |
| 3 | POST `division 7, 2` | 201 | `resultat` 3.5 |
| 4 | POST `division 7, 0` | 400 | `{"erreur":"Erreur : Division par 0 impossible"}` |
| 5 | POST `racine 9, 0` | 400 | `{"erreur":"Operateur inconnu : racine"}` (refusé avant tout appel gRPC) |
| 6 | POST `produit 5000, 2` | 400 | `{"erreur":"Erreur : operande hors limite (max 2000)"}` |
| 7 | GET | 200 | les trois opérations |
| 8 | PUT `/2` `somme 6, 7` | 200 | `resultat` 13.0 (recalcul par gRPC) |

![Tableau D.4](screenshots/tp6-14-historique-tableau-d4.jpg)
*Les huit requêtes D.4 : statuts et corps conformes au tableau.*

![Alternance](screenshots/tp6-13-console-historique-alternance.jpg)
*Six appels : `gRPC -> …:9091` puis `…:9093` en alternance stricte, donc deux canaux seulement.*

![Faute grpc.prt](screenshots/tp6-15-d2-faute-503.jpg)
*D.2, clé volontairement fausse `grpc.prt` : `503` « calcul-service injoignable (gRPC UNAVAILABLE) ».*

![Port 9090](screenshots/tp6-16-d2-console-9090.jpg)
*La valeur de repli fait viser le port 9090, où rien n'écoute.*

![Arrêt de 8083](screenshots/tp6-17-d5-arret-8083.jpg)
*D.5 : juste après l'arrêt, `201, 503, 201, 503` ; 40 s plus tard, quatre `201`.*

### E — Passerelle et dépôt de configuration

**E.1 — requêtes par la passerelle** (rejouées sur le build final, journal : [`logs/e1-passerelle.txt`](logs/e1-passerelle.txt))

| N° | Requête (préfixe `http://localhost:8888`) | Statut | Corps obtenu | Qui a travaillé |
|---|---|---|---|---|
| 1 | `POST /historique-service/operations` `{"operateur":"soustraction","a":10,"b":4}` | 201 | `{"id":1,…,"resultat":6.0}` | passerelle → historique → gRPC → instance 8081 (trace `gRPC soustraction 10,4`) |
| 2 | `GET /calcul-service/calcul/somme?a=2&b=3` | 200 | `5` | passerelle → calcul-service en REST (trace `somme 2+3`, sans « gRPC ») |
| 3 | `GET /historique-service/operations` | 200 | tableau JSON des opérations enregistrées | historique-service seul |
| 4 | `GET /actuator/gateway/routes` | 200 | quatre routes `lb://…`, une par service | la passerelle ; aucune URI ne vise un port gRPC (le champ `metadata` de CALCUL-SERVICE recopie seulement `grpc.port` d'Eureka) |

![POST via passerelle](screenshots/tp6-18-gateway-post-201.jpg)
*`POST :8888/historique-service/operations` : `201`, le trajet interne en gRPC est invisible du client.*

![GET via passerelle](screenshots/tp6-19-gateway-get-200.jpg)
*`GET :8888/calcul-service/calcul/somme?a=2&b=3` : `200`, `5` (API REST intacte).*

![Limite 500](screenshots/tp6-20-e2-limite-500.jpg)
*E.2, limite à 500 : une instance sur deux applique la nouvelle limite tant qu'elles ne sont pas toutes rafraîchies, sans redémarrage.*

![Limite 2000](screenshots/tp6-21-e2-limite-2000.jpg)
*Retour à 2000 : les deux instances sont de nouveau cohérentes.*

![Flux Table](screenshots/tp6-22-e3-table-stream.jpg)
*E.3, flux serveur `Table` : dix réponses espacées de 500 ms, puis `0 OK`.*

![Console 8081](screenshots/tp6-23-e3-console-8081.jpg)
*Console de l'instance 8081 : `gRPC table 7 x 1..10` puis les requêtes C.5 3, 5 et 7.*


