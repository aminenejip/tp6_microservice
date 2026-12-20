# Sommaire

- [Partie 1 — TP5 : Configuration centralisée avec Spring Cloud Config](#tp5)
- [Partie 2 — TP6 : gRPC et Protocol Buffers](#tp6)

<a id="tp5"></a>

# Partie 1 — TP5 : Configuration centralisée avec Spring Cloud Config

## Présentation et architecture

Ce projet prolonge le TP4 : Spring Cloud Config centralise dans un dépôt Git voisin les propriétés métier et les réglages partagés. Les clients récupèrent leur configuration au démarrage et peuvent la recharger avec Actuator. Le projet comprend cinq modules Maven et s’exécute en six programmes, car `calcul-service` a deux instances.

| Programme | Port | Profil / rôle |
|---|---:|---|
| `eureka-service` | 8761 | Annuaire Eureka |
| `config-service` | 9999 | Serveur Spring Cloud Config, adossé au dépôt Git |
| `gateway-service` | 8888 | Passerelle et routage vers les services |
| `calcul-service` | 8081 | Instance du profil `dev` |
| `calcul-service` | 8083 | Instance du profil `prod` |
| `historique-service` | 8082 | Profil `dev` |

Les modules utilisent Java 21, Spring Boot 4.0.9 et Spring Cloud 2025.1.2. Démarrer dans l’ordre : Eureka, Config Server, les deux instances de calcul, historique, puis la passerelle.

Depuis la racine du projet, le Config Server utilise par défaut le dépôt voisin `file:../calculatrice-config-repo`, la branche `master` et le chemin de recherche `.`. Ces valeurs peuvent être remplacées par variables d’environnement :

| Variable | Valeur par défaut |
|---|---|
| `CONFIG_GIT_URI` | `file:../calculatrice-config-repo` |
| `CONFIG_GIT_DEFAULT_LABEL` | `master` |
| `CONFIG_GIT_SEARCH_PATHS` | `.` |
| `EUREKA_SERVICE_URL` | `http://localhost:8761/eureka` |

Le Config Server clone le dépôt au démarrage : une URI invalide ou un dépôt inaccessible empêche son démarrage. Pour un dépôt privé, fournir `SPRING_CLOUD_CONFIG_SERVER_GIT_USERNAME` et `SPRING_CLOUD_CONFIG_SERVER_GIT_PASSWORD` comme secrets d’environnement, jamais dans l’URI ni dans les fichiers suivis.

## Historique Git du dépôt de configuration

Sortie réelle de `git -C ..\calculatrice-config-repo log --oneline` :

```text
2771121 TP6: config par defaut et publication port gRPC dans Eureka
7e7763d Restaure la limite par defaut de calcul-service
b3eedc5 Limite d'historique-service abaissee a 2, nom d'equipe modifie
7fda00e Limite de calcul-service relevee a 2000
3b0b1a8 Configuration initiale de la calculatrice
```

Le dépôt de configuration voisin est également fourni sous forme d’archive `calculatrice-config-repo.zip` à la racine du projet.

## Captures d’écran — résultats finaux uniquement

Déposer les cinq images dans `captures/` :

1. Tableau de bord Eureka : quatre services enregistrés et deux instances `CALCUL-SERVICE`.

   ![Tableau de bord Eureka](captures/01-eureka.png)

2. Fenêtre Services ou consoles : les six ports démarrés et `Located environment` indiquant les profils `dev` et `prod`.

   ![Consoles des six programmes et profils actifs](captures/02-consoles.png)

3. Swagger UI : réponse de `POST /actuator/refresh` et changement de configuration.

   ![Refresh Actuator et configuration mise à jour](captures/03-refresh-swagger.png)

4. Passerelle : deux réponses alternant entre `GET /calcul-service/calcul/config` en profil `dev` (8081) et `prod` (8083).

   ![Configurations dev et prod via la passerelle](captures/04-gateway-profils.png)

5. Swagger UI de `historique-service` en profil `dev` : `maxOperations=3` ou erreur HTTP `409` lorsque la limite est atteinte.

   ![Historique en profil dev et limite d’opérations](captures/05-historique-dev.png)

## Réponses aux questions du TP5

### Partie A — A.4 : questions 1 à 3

1. `historique-service` doit connaître l’adresse du Config Server avant de pouvoir lui demander sa configuration. Eureka ne peut pas fournir cette adresse à ce stade : pour découvrir des services dans Eureka, le client doit déjà disposer de la configuration lui indiquant comment joindre l’annuaire.
2. Si le Config Server tombe après le démarrage, les calculs continuent avec la configuration déjà chargée en mémoire. En revanche, un redémarrage pendant la panne ne peut pas récupérer la configuration distante ; avec `optional:`, l’import est ignoré, mais les propriétés obligatoires absentes peuvent ensuite faire échouer le démarrage (par exemple lors de l’injection de `calcul.max-operande`).
3. Après le refresh de 8081, cette instance renvoie la nouvelle configuration, tandis que 8083 garde l’ancienne. La passerelle peut router vers l’une ou l’autre : ses réponses alternent donc entre deux états, ce qui crée une incohérence temporaire jusqu’au refresh de 8083.

### Partie B — B.1

La propriété partagée `eureka.instance.instance-id=${spring.application.name}:${server.port}` est interpolée par chaque client avec son environnement local : les instances déclarent respectivement `calcul-service:8081` et `calcul-service:8083`. Le nom et le port sont définis localement ou par arguments de lancement, pas substitués par le Config Server.

### Partie C — C.1 et C.2

- **C.1** : en profil `dev`, le client retient `calcul.max-operande=100` dans `calcul-service-dev.properties`, plutôt que `1000` dans `calcul-service.properties`. La source la plus spécifique au profil prime sur la source générale.
- **C.2** : ne pas renvoyer d’erreur pour un service inconnu permet une configuration commune et des déploiements souples. En contrepartie, une faute dans `spring.application.name` peut empêcher le chargement des propriétés propres au service et n’être détectée que plus tard, par exemple si une propriété requise manque.

### Partie D — D.1 à D.3

- **D.1** : `server.port` et `spring.application.name` ne figurent pas dans les sources Git actuelles. La réponse Config Server pour `calcul-service` ne fournit donc pas ces propriétés ; le client conserve les valeurs de sa configuration locale et de ses arguments de lancement.
- **D.2** : avec le Config Server arrêté, `optional:` autorise l’application à poursuivre le chargement sans configuration distante ; elle échoue ensuite si une propriété requise n’est pas disponible. Sans `optional:`, le chargement de la configuration échoue immédiatement, avant la création du contexte applicatif, avec une erreur de ressource/config distante introuvable. `optional:` tolère une panne au démarrage de l’import, mais ne garantit pas que l’application puisse fonctionner sans les propriétés nécessaires.
- **D.3** : ne pas exposer de route publique vers `config-service` par la passerelle et protéger l’accès au serveur par authentification/autorisation. Pour les secrets stockés dans Git, utiliser les valeurs `{cipher}` et garder la clé de chiffrement hors du dépôt. Le Config Server les déchiffre lorsqu’il fournit la configuration : cela protège le dépôt, mais ne remplace pas le contrôle d’accès au serveur.

### Partie E — E.1 à E.3

- **E.1** : le Config Server ne conserve pas un environnement métier à recharger ; il lit le dépôt Git lorsqu’un client demande sa configuration. Le refresh concerne donc le client, qui redemande les propriétés et reconstruit son environnement.
- **E.2** :

  | Façon de lire une propriété | Valeur après `POST /actuator/refresh` |
  |---|---|
  | `@Value` dans un bean annoté `@RefreshScope` | Mise à jour après recréation du bean |
  | `@Value` dans un bean ordinaire | Garde la valeur injectée au démarrage |
  | Attribut d’un bean `@ConfigurationProperties` | Rebinding avec la nouvelle configuration |

  Pour un groupe de paramètres susceptible d’évoluer à chaud, préférer un bean `@ConfigurationProperties`; pour quelques valeurs isolées, `@Value` avec `@RefreshScope` convient.
- **E.3** : le backend Git sert la configuration validée dans `HEAD`. Une modification non commitée du répertoire de travail n’apparaît donc pas dans la réponse du serveur, ne change pas `version` et n’est pas appliquée au client par refresh. Après commit, une nouvelle requête puis le refresh du client rendent les valeurs visibles.

### Partie F — F.1 et F.2

- **F.1** : `calculatrice.equipe` et les propriétés `eureka.instance.*` proviennent de `application.properties` commun dans le dépôt. Elles sont fusionnées avec les propriétés de `calcul-service-prod.properties` et n’ont pas à être recopiées dans le fichier de profil.
- **F.2** : créer `application-prod.properties` dans le dépôt et y mettre :

  ```properties
  eureka.instance.lease-renewal-interval-in-seconds=30
  ```

  Cette propriété propre au profil `prod` remplace la valeur commune de 5 secondes sans modifier les autres profils.

### Questions de synthèse — 1 à 11

1. **Différences TP4/TP5 et étapes observées** : ajout de `config-service` et du dépôt Git (B.1, C.1) ; dépendances Config Client et Actuator (D.1, D.5) ; déplacement des propriétés vers Git et centralisation des réglages communs (B.1, D.2) ; modification à chaud et refresh (E.1–E.3) ; profils `dev`/`prod` (F.1–F.2) ; versionnement et historique Git (B.2, E.1) ; lecture via `@RefreshScope` et `@ConfigurationProperties` (D.3, D.5, E.2) ; Actuator sur les clients et nouvel ordre de lancement (D.2, E.2, F.3).
2. **Démarrage d’`historique-service` en `dev`** : l’application lit ses propriétés locales, dont `spring.application.name`, `server.port`, le profil et `spring.config.import`. Elle contacte ensuite Config Server sur 9999, qui lit le dépôt et renvoie les sources applicables : `historique-service-dev.properties`, `historique-service.properties`, puis `application.properties`. La valeur prioritaire est `historique.max-operations=3`, issue du fichier `dev`. Avec les réglages Eureka ainsi reçus, le client s’enregistre ensuite auprès d’Eureka sur 8761 avec l’identifiant `historique-service:8082`, puis termine son démarrage.
3. **Propriétés à garder en local** : `spring.application.name` identifie le service demandé au Config Server ; `spring.config.import` indique comment joindre ce serveur avant que les propriétés distantes soient chargées ; `server.port` fixe le port d’écoute local et distingue les instances (8081 et 8083).
4. **Préfixe `optional:`** : avantage, l’import distant manquant ne bloque pas immédiatement le chargement de l’application ; inconvénient, l’application peut démarrer sans configuration nécessaire ou échouer plus tard sur une propriété manquante. En production, choisir le démarrage fail-fast sans `optional:` lorsque la configuration centrale est indispensable.
5. **Spring Cloud Bus** : ajouter Spring Cloud Bus et un broker partagé tel que RabbitMQ ou Kafka. Un appel à `POST /actuator/busrefresh` diffuse la demande de rafraîchissement aux instances abonnées, au lieu d’appeler `/actuator/refresh` sur chacune.
6. **`@Value` et `@ConfigurationProperties`** : `@Value` est simple pour quelques valeurs, convertit les types usuels et nécessite `@RefreshScope` pour être recréé au refresh. `@ConfigurationProperties` regroupe des paramètres typés, permet le binding hiérarchique et la validation, et est rebindé au refresh. Préférer cette dernière approche pour une configuration structurée ; employer `@Value` pour une valeur isolée.
7. **Chiffrement** : la clé (symétrique ou clé privée d’un keystore) est détenue et configurée côté serveur, pas dans Git. Les valeurs chiffrées avec `/encrypt` sont stockées avec le préfixe `{cipher}` ; Config Server les déchiffre avant de les transmettre aux clients. `/decrypt` sert à déchiffrer une valeur via le serveur et doit lui aussi être protégé.
8. **Passerelle et annuaire** : pour centraliser la configuration de la passerelle, ajouter `spring-cloud-starter-config`, définir localement `spring.application.name=gateway-service` et `spring.config.import=optional:configserver:http://localhost:9999` dans `application.yml`, puis ajouter ses réglages à `gateway-service.properties` dans le dépôt. Cela permet de centraliser et de modifier ses réglages sans rebâtir le JAR. Eureka pourrait techniquement être configuré ainsi, mais ce n’est pas souhaitable : il doit être disponible avant le Config Server et ne peut dépendre d’un service dont le démarrage dépend de lui.
9. **Retour arrière** : exécuter `git revert <hash>` pour créer un nouveau commit qui annule la mauvaise modification sans réécrire l’historique, puis rafraîchir chaque instance concernée. Il faut donc une requête par instance (`POST /actuator/refresh`), sauf si Spring Cloud Bus diffuse le refresh.
10. **Mode `native`** : il permet au Config Server de lire un répertoire sans Git, ce qui peut suffire pour un développement local simple. On perd notamment les commits, l’auteur et la date des changements, les branches/tags, la traçabilité et le retour arrière direct par `git revert`.
11. **Construction et lancement sans IntelliJ** : depuis la racine, une seule commande Maven construit les cinq modules. Lancer ensuite les six JAR dans six terminaux, dans cet ordre :

    ```bash
    mvn clean package

    java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
    java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.profiles.active=prod
    java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
    java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
    ```

<a id="tp6"></a>

# Partie 2 — TP6 : gRPC et Protocol Buffers

## Présentation et architecture TP6

Dans le TP5, `historique-service` appelait `calcul-service` en REST via OpenFeign. Le TP6 remplace cet appel interne par gRPC : le contrat `calcul.proto` génère les messages et les stubs Java, et les instances de calcul publient leur port gRPC dans les métadonnées Eureka (`grpc.port`). Les API REST, Swagger UI et les routes de la passerelle restent inchangées ; seuls les échanges entre les deux microservices passent en gRPC/Protobuf sur HTTP/2.

Six programmes tournent simultanément. Chaque instance de `calcul-service` garde son port REST Tomcat et ouvre en plus un port gRPC :

| Programme | Port REST | Port gRPC | Rôle |
|---|---:|---:|---|
| `eureka-service` | 8761 | — | Annuaire des services et métadonnées d’instances |
| `config-service` | 9999 | — | Configuration centralisée depuis Git |
| `gateway-service` | 8888 | — | Passerelle HTTP/REST |
| `calcul-service` — instance 1 | 8081 | 9091 | Calcul REST et serveur gRPC |
| `calcul-service` — instance 2 | 8083 | 9093 | Deuxième instance REST et gRPC |
| `historique-service` | 8082 | — | API REST d’historique, cliente gRPC |

Ordre de lancement : Eureka, Config Server, les deux instances de calcul, historique, puis la passerelle. Le port `spring.grpc.server.port` reste local à chaque instance ; `eureka.instance.metadata-map.grpc.port=${spring.grpc.server.port}` est partagé par le dépôt de configuration.

## Captures d’écran finales du TP6

Déposer les cinq captures dans `captures/` :

1. Six services démarrés ; les instances 8081/9091 et 8083/9093 affichent `Tomcat started` et `gRPC Server started`.

   ![Six services démarrés, avec Tomcat et gRPC sur les deux instances calcul](captures/tp6-01-consoles.png)

2. `http://localhost:8761/eureka/apps/CALCUL-SERVICE` montre les métadonnées `<grpc.port>9091</grpc.port>` et `<grpc.port>9093</grpc.port>`.

   ![Métadonnées gRPC des deux instances dans Eureka](captures/tp6-02-eureka-metadata.png)

3. Postman en mode gRPC sur `localhost:9091` montre les méthodes découvertes par réflexion et le statut `3 INVALID_ARGUMENT` pour une division par zéro.

   ![Postman gRPC, réflexion et erreur INVALID_ARGUMENT](captures/tp6-03-postman-grpc.png)

4. Les consoles montrent l’alternance des appels gRPC entre les ports 9091 et 9093.

   ![Alternance round-robin gRPC entre les deux instances](captures/tp6-04-historique-roundrobin.png)

5. Swagger UI de la passerelle sur le port 8888 montre `POST /historique-service/operations` avec `201 Created`.

   ![Création d’une opération via Swagger UI de la passerelle](captures/tp6-05-gateway-swagger.png)

## Réponses aux questions du TP6

### Partie A — A.4 : questions 1 à 4

1. Le contrat commun est `calcul.proto` : il est compilé en classes Java et les usages incompatibles avec ces classes sont détectés à la compilation. Deux versions divergentes compilées séparément peuvent toutefois rester incompatibles sur le fil et ne révéler l’erreur qu’à l’exécution.
2. `calcul-service` publie `grpc.port` dans les métadonnées Eureka ; `historique-service` le lit via `DiscoveryClient`. Sans cette métadonnée, le client utilise son port de repli 9090 et l’appel échoue si aucun serveur n’y écoute.
3. Non : l’API REST continue d’écouter sur ses ports habituels et la passerelle ne change pas. Cette séparation permet de choisir un protocole interne plus efficace sans modifier les clients externes.
4. Le port gRPC, différent pour chaque instance, reste local comme `server.port`. La ligne de publication peut être centralisée dans Git, car chaque instance résout `${spring.grpc.server.port}` avec sa propre valeur.

### Partie B — B.1 et B.2

- **B.1** — Protobuf transmet les numéros et types des champs, pas leurs noms. Renuméroter `resultat` et `b` change leur signification sur le fil et casse la compatibilité ; renommer `resultat` sans changer son numéro ni son type est compatible. Ne jamais réutiliser les numéros supprimés.
- **B.2** — Copier le `.proto` dans deux modules crée un risque de divergence entre contrats et de messages incompatibles. Un module Maven commun `calcul-api`, qui contient le contrat et génère les classes, peut être dépendu par les deux services.

### Partie C — C.1 à C.3

- **C.1** — `CalculController` et `CalculGrpcService` exposent la même logique `Calculatrice`, mais avec des contrats, formats, transports, erreurs et outils de test différents. Garder la logique métier dans `Calculatrice` évite de dupliquer les calculs ; la validation d’opérandes et le dispatch des opérateurs pourraient eux aussi être extraits dans un service métier commun.
- **C.2** — Le message d’erreur est la description du statut gRPC, ici `INVALID_ARGUMENT`. Le client la lit avec `StatusRuntimeException.getStatus().getDescription()`.
- **C.3** — Le serveur expose la réflexion gRPC grâce au service `grpc-services` ; Postman l’interroge pour récupérer la description des services et méthodes sans fichier `.proto` local. En production, la réflexion devrait être désactivée sauf besoin explicite (`spring.grpc.server.reflection.enabled=false`).

### Partie D — D.1 à D.4

- **D.1** — Six appels alternent entre les deux instances ; `historique-service` trace six appels `gRPC -> ...` et crée deux canaux, un par adresse, conservés dans la map. Le mécanisme de sélection round-robin est désormais celui de `CalculGrpcClient`.
- **D.2** — Avec la clé fautive `grpc.prt`, le client prend le port de repli 9090. Aucun serveur n’y écoute dans cette configuration : l’appel échoue en gRPC `UNAVAILABLE`, renvoyé par l’API REST comme HTTP `503 Service Unavailable`.
- **D.3** — Le contrôleur remplace l’appel OpenFeign par `CalculGrpcClient` et construit/lit les messages Protobuf typés. La conversion du résultat texte en `double` disparaît, car le résultat arrive directement comme champ numérique `double`.
- **D.4** — Réessayer sur une autre instance en cas de `UNAVAILABLE` et activer le contrôle de santé gRPC côté client éviteraient de choisir une instance défaillante. Au TP4, Spring Cloud LoadBalancer fournissait la sélection d’instance et le round-robin, mais une découverte/cache périmé pouvait encore faire choisir une instance récemment arrêtée ; il n’éliminait pas à lui seul cette fenêtre d’indisponibilité.

### Partie E — E.1 à E.4

- **E.1** — Pas avec la passerelle de ce TP : elle route HTTP et ne relaie pas le protocole gRPC. Il faudrait notamment un proxy HTTP/2 compatible et/ou une passerelle gRPC-Web (par exemple Envoy) qui traduit gRPC-Web vers gRPC.
- **E.2** — `Environment` relit la propriété à chaque appel et voit la valeur après refresh sans proxy `@RefreshScope`, ce qui convient à un bean gRPC qui doit rester le vrai `BindableService`. Le coût est une recherche de propriété répétée ; une valeur mise en cache convient mieux si elle est consultée à très haute fréquence.
- **E.3** — REST direct : client externe, contrat URI/HTTP, adresse du service ou passerelle. OpenFeign : ancien appel interne REST, contrat d’interface Feign et découverte Eureka. gRPC : `historique-service`, contrat `.proto` et adresse/port gRPC découverts via les métadonnées Eureka. Pour n’en garder que deux, conserver REST externe et gRPC interne, et supprimer l’ancien chemin OpenFeign devenu redondant.
- **E.4** — En REST, on pourrait envoyer une requête par résultat ou utiliser SSE/WebSocket pour pousser le flux sans multiplier les requêtes. Un flux client gRPC serait utile pour transmettre en continu une grande série d’opérations ou d’opérandes à calculer.

### Questions de synthèse — 1 à 12

1. Contrat et format Protobuf : B.1–B.2 ; transport HTTP/2 et stub généré : B.2 puis D.1–D.2 ; choix d’instance : D.2–D.4 ; port et métadonnée Eureka : C.3 ; statuts d’erreur côté service/client : C.2 et D.3 ; test direct REST/gRPC : C.5 ; dépendances Maven : B.2 et D.1 ; configuration centralisée et limite rafraîchie : C.3 et E.2. L’API REST, Swagger et la passerelle inchangés sont vérifiés en E.1.
2. Le client envoie `POST :8888/historique-service/operations` en HTTP/JSON. La passerelle découvre `historique-service` dans Eureka et lui transmet l’appel REST ; `historique-service` découvre `calcul-service`, choisit une instance et lit `grpc.port` dans ses métadonnées. Il envoie `CalculRequest` en Protobuf/gRPC sur HTTP/2 ; `calcul-service` répond avec `CalculReponse`, puis l’historique est enregistré et renvoyé au client en HTTP/JSON avec `201 Created`.
3. Le nom d’une méthode RPC inexistante, un champ Protobuf inexistant et l’emploi d’un type Java incompatible avec un champ typé sont détectés en compilant les classes générées et leurs usages. Les modifications incompatibles de numéros/champs dans deux contrats compilés séparément peuvent, elles, ne se révéler qu’à l’exécution.
4. Le tour de rôle choisit une instance de la liste Eureka reçue et réutilise un canal par adresse ; il ne fait ni vérification active de santé, ni réessai, ni statistiques. Spring Cloud LoadBalancer fournissait le round-robin et son cache d’instances ; santé et réessais exigent également une configuration adaptée, et une liste mise en cache peut encore contenir une instance récemment arrêtée.
5. Eureka publie l’adresse et le port HTTP ; `grpc.port` annonce le port distinct du serveur gRPC. Deux instances sur la même machine ne peuvent pas écouter sur le même port gRPC : la seconde échoue à l’ouverture du socket.
6. `spring.grpc.server.port` reste local, car il varie par instance et doit être connu au démarrage. La publication `eureka.instance.metadata-map.grpc.port=${spring.grpc.server.port}` peut être dans le dépôt ; chaque instance résout sa propre valeur. La limite centralisée s’applique après refresh parce que `CalculGrpcService` la relit depuis `Environment` à chaque appel.
7. Ajouter l’opération dans `Calculatrice`, puis l’exposer dans `CalculController` (REST), `CalculGrpcService` (dispatch gRPC), la validation de `OperationController` et les tests. Le contrat actuel transporte l’opérateur comme chaîne, donc aucun changement au `.proto` ni code généré n’est nécessaire ; seuls une nouvelle méthode RPC ou de nouveaux champs exigeraient de modifier le `.proto` et de régénérer les classes.
8. REST/JSON reste adapté aux clients Web/publics et aux API CRUD simples ou aux systèmes devant traverser des proxys HTTP courants. gRPC convient aux appels internes fréquents/typés et au streaming. Dans cette calculatrice, la frontière est à la passerelle : REST vers l’extérieur, gRPC entre `historique-service` et `calcul-service`.
9. Côté serveur, `CalculGrpc.CalculImplBase` est la classe générée à étendre ; côté client, `CalculGrpc.CalculBlockingStub` fournit l’appel synchrone. Toutes deux sont générées à partir de `calcul.proto` par `protoc` et `protoc-gen-grpc-java`.
10. Depuis la racine, construire les modules et générer les sources avec `mvn clean package`, puis lancer les six programmes dans cet ordre, dans des consoles distinctes :

    ```bash
    mvn clean package

    java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
    java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.grpc.server.port=9093
    java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar
    java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
    ```

11. Sans TLS, le trafic et les données peuvent être interceptés ou modifiés : activer TLS avec les SSL bundles de Spring Boot/Spring gRPC. Sans authentification, un tiers pouvant joindre le port peut invoquer le service : protéger les appels avec Spring Security. La réflexion révèle le contrat et les méthodes disponibles : la désactiver avec `spring.grpc.server.reflection.enabled=false` en production si elle n’est pas nécessaire.
12. Le segment externe client → passerelle → `historique-service` reste en HTTP/REST et JSON, avec la même API visible du client. Seul l’appel interne `historique-service` → `calcul-service` passe de HTTP/REST via OpenFeign à gRPC/Protobuf ; le calcul et la réponse REST vers le client ne changent pas.
"# tp6_microservice" 
