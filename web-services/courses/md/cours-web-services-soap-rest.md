# Services Web · SOAP, REST et SOA

## Corrigé · Examen 2024–2025

**Q1 : Expliquer via un schéma le principe d’un système distribué.**

**Réponse :** Les composants d’un système distribué s’exécutent sur plusieurs machines reliées par un réseau. Le client envoie une requête au serveur, qui exécute le traitement et peut interroger une base de données distante avant de renvoyer la réponse.

```mermaid
flowchart LR
    C["Machine 1 · Client"] <-->|HTTP| S["Machine 2 · Service"]
    S <-->|SQL via le DAO| B["Machine 3 · Base de données"]
```

**Q2 : Donner les acronymes WSDL, UDDI et SOAP.**

**Réponse :** WSDL signifie *Web Services Description Language*, UDDI signifie *Universal Description, Discovery and Integration* et SOAP signifie *Simple Object Access Protocol*.

**Q3 : Comparer un Web Service JAX-RS et un Web Service JAX-WS.**

| Critère | JAX-WS · SOAP | JAX-RS · REST |
| --- | --- | --- |
| Nature | API Java pour un protocole de messages. | API Java pour un style d’architecture orienté ressources. |
| Appel | Opérations, généralement par POST sur HTTP. | URI et méthodes HTTP comme GET, POST, PUT et DELETE. |
| Échange | Enveloppe XML comprenant la requête, la réponse ou un SOAP Fault. | Représentations JSON, XML ou texte et statuts HTTP. |
| Contrat | WSDL décrit les opérations et l’adresse de l’endpoint. | WADL ou OpenAPI peuvent décrire les ressources et leurs échanges. |

**Réponse :** JAX-WS convient lorsqu’un partenaire impose un échange SOAP et un contrat WSDL. JAX-RS convient pour exposer des ressources accessibles par HTTP à des clients Web ou mobiles.

**Q4 : Donner la démarche de développement, de déploiement et de consommation d’un service JAX-WS.**

**Réponse :** Développer le DAO et la logique métier, puis déclarer le service avec `@WebService` et ses opérations avec `@WebMethod`. Générer les artefacts serveur avec `wsgen` selon la démarche du cours. Déployer le service et récupérer le WSDL. Le client Java utilise `wsimport` pour générer ses classes, puis appelle l’opération via le port obtenu.

**Q5 : Citer deux frameworks Java utilisés pour développer un service REST.**

**Réponse :** RESTEasy et Jersey sont deux implémentations de JAX-RS.

**Exercice :** Les réponses aux deux questions sur `BanqueService` et `web.xml` figurent dans le corrigé pratique commun.

## Corrigé · Examens 2025–2026

### Sujet 2025–2026

Les Q1, Q3 et Q4 reprennent le système distribué, la comparaison JAX-RS/JAX-WS et la démarche JAX-WS du sujet 2024–2025. L’exercice reprend la version de `BanqueService` avec DAO.

**Q2 : Décrire les concepts WSDL, UDDI et SOAP.**

**Réponse :** WSDL décrit le contrat du service, notamment ses opérations, ses types de données et son adresse. UDDI est un annuaire pour publier et rechercher des services. SOAP est un protocole d’échange qui structure les messages en XML.

**Q5 : Citer deux avantages de l’architecture distribuée.**

**Réponse :** Elle permet de répartir la charge entre plusieurs machines et d’ajouter des instances lorsque le nombre de requêtes augmente.

### Sujet 2025–2026 I

Les Q2 et Q3 reprennent le système distribué et la comparaison JAX-RS/JAX-WS du sujet 2024–2025. Dans l’exercice, la variante ajoute le type de compte. L’énoncé fournit l’entité `Compte`. Le corrigé utilise une liste en mémoire pour illustrer les trois routes.

**Q1 : Citer trois technologies middleware.**

**Réponse :** RMI permet d’appeler une méthode sur un objet Java distant. CORBA permet à des objets distribués de communiquer entre environnements différents. EJB fournit un conteneur pour exécuter les composants métier Java.

**Q4 : Décrire la démarche pour développer et consommer un service JAX-RS.**

**Réponse :** Créer la ressource Java, déclarer ses URI et ses méthodes HTTP avec `@Path` et `@GET` ou les autres annotations utiles, puis préciser les formats. Configurer RESTEasy, déployer le WAR et tester les requêtes HTTP. Le client appelle l’URI avec la méthode attendue et traite le code de réponse et le corps.

## Corrigé pratique · BanqueService avec DAO

**Exercice Q1 : Donner le code Java de la classe BanqueService.**

**Réponse :** Ce corrigé utilise les méthodes DAO demandées et expose une réponse texte, un compte en JSON et un tableau HTML. Les imports `javax.ws.rs` correspondent au document autorisé du sujet.

```java
package ws;

import dao.Compte;
import dao.DaoImpl;
import javax.ws.rs.*;
import javax.ws.rs.core.MediaType;

@Path("/banque")
public class BanqueService {
    private final DaoImpl dao = new DaoImpl();

    @GET
    @Path("/accueil")
    @Produces(MediaType.TEXT_PLAIN)
    public String accueil(@QueryParam("nom") String nom) {
        return "Bonjour le client : " + nom;
    }

    @GET
    @Path("/compte/{num}")
    @Produces(MediaType.APPLICATION_JSON)
    public Compte getCompte(@PathParam("num") int num) {
        Compte compte = dao.getCompteByID(num);
        if (compte == null) {
            throw new NotFoundException();
        }
        return compte;
    }

    @GET
    @Path("/comptes")
    @Produces(MediaType.TEXT_HTML)
    public String getAllComptes() {
        StringBuilder html = new StringBuilder("<table border='1'>");
        html.append("<tr><th>Numéro</th><th>Date de création</th>")
            .append("<th>Solde</th></tr>");
        for (Compte c : dao.getAllCompte()) {
            html.append("<tr><td>").append(c.getNumero())
                .append("</td><td>").append(c.getDateCreation())
                .append("</td><td>").append(c.getSolde()).append("</td></tr>");
        }
        return html.append("</table>").toString();
    }
}
```

## Corrigé pratique · Variante avec type de compte

**Exercice Q1, sujet 2025–2026 I : Adapter la classe BanqueService.**

**Réponse :** Conserver le package, `@Path("/banque")` et la méthode `accueil` de la solution précédente. Remplacer le DAO et son import par une liste initialisée. Le constructeur utilisé ci-dessous suppose l’ordre numéro, date, solde, type. Adapter la signature à la classe `Compte` fournie.

```java
// Ajouter les imports java.sql.Date, java.util.Arrays et java.util.List.
private final List<Compte> comptes = Arrays.asList(
    new Compte(1, Date.valueOf("2025-01-10"), 2500.0, "Courant"),
    new Compte(2, Date.valueOf("2025-04-22"), 4100.0, "Épargne")
);

@GET
@Path("/compte/{num}")
@Produces(MediaType.APPLICATION_JSON)
public Compte getCompte(@PathParam("num") int num) {
    for (Compte c : comptes) {
        if (c.getNumero() == num) {
            return c;
        }
    }
    throw new NotFoundException();
}

@GET
@Path("/comptes")
@Produces(MediaType.TEXT_HTML)
public String getAllComptes() {
    StringBuilder html = new StringBuilder("<table border='1'>");
    html.append("<tr><th>Numéro</th><th>Date de création</th>")
        .append("<th>Solde</th><th>Type</th></tr>");
    for (Compte c : comptes) {
        html.append("<tr><td>").append(c.getNumero())
            .append("</td><td>").append(c.getDateCreation())
            .append("</td><td>").append(c.getSolde())
            .append("</td><td>").append(c.getType()).append("</td></tr>");
    }
    return html.append("</table>").toString();
}
```

Le type apparaît dans le tableau HTML et peut être sérialisé en JSON par le fournisseur JSON si l’entité expose la propriété `type`, par exemple avec `getType()`.

## Corrigé pratique · Déploiement RESTEasy

**Exercice Q2, commun aux trois sujets : Donner le fichier web.xml.**

**Réponse :** Placer le descripteur dans `WEB-INF/web.xml`. Cette configuration reprend le modèle RESTEasy du document autorisé, prévu pour l’environnement `javax`. Le listener amorce RESTEasy et le dispatcher reçoit les requêtes correspondant au mapping.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="4.0">
    <context-param>
        <param-name>resteasy.scan</param-name>
        <param-value>true</param-value>
    </context-param>
    <listener>
        <listener-class>
            org.jboss.resteasy.plugins.server.servlet.ResteasyBootstrap
        </listener-class>
    </listener>
    <servlet>
        <servlet-name>Resteasy</servlet-name>
        <servlet-class>
            org.jboss.resteasy.plugins.server.servlet.HttpServletDispatcher
        </servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>Resteasy</servlet-name>
        <url-pattern>/*</url-pattern>
    </servlet-mapping>
</web-app>
```

| Requête sous le contexte du WAR | Résultat attendu |
| --- | --- |
| `GET /banque/accueil?nom=Amal%20Benali` | Texte « Bonjour le client : Amal Benali ». |
| `GET /banque/compte/1` | Compte JSON si le numéro existe. Le service propose le statut 404 si le compte est absent. |
| `GET /banque/comptes` | Tableau HTML des comptes, avec la colonne Type pour le sujet I. |

Pour que la réponse d’un objet `Compte` soit produite en JSON, l’environnement doit fournir un sérialiseur JSON. Dans le projet REST du TP, le préfixe est déclaré avec `@ApplicationPath("/")` et les imports sont `jakarta.ws.rs`.

## 1. Distribution · Réseau, couches et échanges

**Q1 : Que font le stub, le skeleton et la sérialisation ?**

**Réponse :** Dans un appel distant de type RMI, le *stub* est le représentant local qui transmet l’appel. Côté serveur, le mécanisme de réception, historiquement appelé *skeleton*, remet l’appel au composant distant. La **sérialisation** transforme les données en un format transmissible. La désérialisation les reconstitue à la réception.

**Q2 : Quel est le rôle des protocoles et des sockets ?**

| Élément | Rôle |
| --- | --- |
| Socket | Point de communication qu’un programme utilise pour envoyer ou recevoir des données. |
| IP et TCP | IP achemine les paquets. TCP fournit un flux d’octets fiable et ordonné. |
| UDP | Transporte des datagrammes sans garantie de livraison ni d’ordre. |
| HTTP | Protocole applicatif d’échange de requêtes et de réponses. |

**Q3 : Quelles couches trouve-t-on dans l’application du cours ?**

| Couche | Rôle et exemples |
| --- | --- |
| Web | Présente les données à l’utilisateur. Servlet, JSP. |
| Service | Expose des opérations ou des ressources aux applications distantes. JAX-WS, JAX-RS. |
| Métier | Applique les règles de gestion. EJB, service Java. |
| DAO et données | Accède aux données avec JDBC ou JPA. Le SGBD gère leur stockage. |

**Q4 : Qu’attend-on d’une application distribuée ?**

**Réponse :** Les exigences fonctionnelles portent sur les besoins métier. Les exigences techniques concernent notamment la sécurité, la disponibilité, les performances et l’évolution. Un client léger confie l’essentiel du traitement au serveur. Un client lourd effectue davantage de traitements localement. La distribution facilite le partage des ressources et la répartition de la charge. Elle implique aussi des délais réseau et des pannes partielles.

**Q5 : Qu’est-ce qu’un service Web et comment échange-t-il des données ?**

**Réponse :** C’est une interface accessible sur un réseau pour utiliser une fonctionnalité distante. Un **middleware** facilite ces échanges. RPC désigne l’appel d’une procédure distante. RMI vise les objets Java. CORBA utilise un ORB pour relier des objets dont les interfaces sont décrites en IDL. Un service Web favorise l’interopérabilité grâce à des protocoles et formats communs à plusieurs langages.

**Formats.** XML représente les données avec des balises et peut être validé par un schéma XSD. JSON les représente avec des objets, des tableaux et des valeurs, par exemple `{"numero":1}`.

## 2. SOA · Organisation et propriétés des services

**Architecture et intégration.** L’architecture décrit les composants visibles d’un système et leurs relations. L’architecte fixe les choix et règles de construction. La SOA aide à réutiliser des fonctions dispersées dans plusieurs applications. L’encapsulation d’un objet facilite l’organisation du code interne. Pour partager une fonction entre applications, le service fournit en plus un contrat explicite et des échanges par messages.

**Q6 : Qu’est-ce que la SOA ?**

**Réponse :** La SOA, ou architecture orientée services, organise un système d’information autour de **services métier** accessibles par des contrats. Par exemple, un service de paiement peut être utilisé par une application Web et un guichet. Le service expose la fonction. La SOA organise l’ensemble des services et leurs interactions.

| Principe | Explication |
| --- | --- |
| Contrat | Définit les opérations ou ressources accessibles et les formats des échanges. |
| Couplage faible | Le client dépend du contrat publié. L’implémentation peut évoluer tant que ce contrat reste compatible. |
| Autonomie | Le service maîtrise le traitement et les ressources dont il a la responsabilité. |
| Réutilisation et composition | Plusieurs applications peuvent réutiliser un service. Plusieurs services peuvent aussi être combinés pour accomplir un processus métier. |

**Q7 : Quelle différence entre orchestration et chorégraphie ?**

**Réponse :** En orchestration, un composant pilote le processus, par exemple commande → paiement → livraison. En chorégraphie, les participants suivent des règles communes d’échange. Chacun réagit aux messages qu’il reçoit.

**Q8 : Comment se structure un composant de service ?**

**Réponse :** Une interface expose le contrat. L’implémentation applique les règles métier et gère l’accès aux ressources. Les **données d’échange** transitent dans les messages prévus par le contrat. Les **données persistantes** sont conservées, par exemple, en base. Dans une SOA, les canaux clients utilisent les processus métier, lesquels composent des services qui s’appuient sur les applications et leurs données.

**Q9 : Quelle différence entre un service avec état et un service sans état ?**

**Réponse :** Un service avec état conserve un contexte de conversation entre étapes. Avec un service sans état conversationnel, la requête fournit les éléments nécessaires à sa reprise. Un panier peut par exemple être une ressource enregistrée en base et désignée par son identifiant. Le cycle général d’un service va de l’identification au déploiement, puis à l’exploitation, l’évolution et au retrait.
## 3. Démarche SOA et outillage

**Q10 : Comment identifier les services d’une architecture SOA ?**

| Approche | Point de départ | Résultat |
| --- | --- | --- |
| Top-down | Processus métier, activités et cas d’usage. | Fonctionnalités à exposer sous forme de services. |
| Bottom-up | Applications, interfaces et bases existantes. | Fonctions et services réutilisables. |
| Meet in the middle | Comparaison des besoins et de l’existant. | Services à réutiliser, à composer ou à créer. |

**Q11 : Quelles sont les étapes essentielles du Meet in the Middle ?**

**Réponse :** Décrire le processus et les domaines du SI concernés. Identifier les services disponibles, composites ou nouveaux. Associer les services aux activités, puis traiter les cas alternatifs. Une fois le modèle validé, définir les contrats et préparer le déploiement.

**Exemple :** Pour une commande en ligne, on peut réutiliser le service de stock, composer la confirmation avec le paiement et créer une fonction de suivi si elle manque. Un paiement refusé constitue un cas alternatif.

**Q12 : Quels outils servent à modéliser et intégrer les services ?**

**Réponse :** Dans le support, **MOM** désigne le *Modèle d’Objet Métier*, qui décrit les entités, leurs attributs et leurs relations, comme Client et Commande. Le **POS** cartographie les domaines et les échanges du système d’information. Le **BPM** organise la modélisation, l’exécution et le suivi des processus métier. Dans un contexte de messagerie, MOM peut aussi désigner un *Message Oriented Middleware*, dont JMS est une API Java. Un **ESB** peut acheminer et transformer les échanges entre services. Une **passerelle d’API** expose un point d’accès et peut gérer le routage et le contrôle d’accès.

**Vérifier le découpage.** Un processus relie activités, règles de décision, entrées et sorties. Le MOM aide à choisir une granularité métier cohérente. Le POS aide à repérer les domaines concernés. Décrire aussi les échecs, comme un paiement refusé, avant de valider les contrats et le prototype.

## 4. SoaML et modélisation dirigée par les modèles

**Q13 : À quoi sert SoaML ?**

**Réponse :** SoaML, *Service oriented architecture Modeling Language*, étend UML pour modéliser les participants, les services et leurs contrats. Il relie la conception des services aux besoins métier.

| Diagramme | Ce qu’il montre |
| --- | --- |
| Participants | Les fournisseurs et consommateurs d’un service, par exemple Client et Transporteur. |
| Ports et interfaces | Les points d’accès et les fonctions accessibles. |
| Contrat de service | Les rôles et obligations de chaque participant. |
| Composition | L’enchaînement de plusieurs services dans un processus. |

**Référentiels associés.** UML décrit la structure et les interactions. BPMN représente les processus métier. BMM formalise les motivations de l’entreprise, notamment les buts et les stratégies. SoaML est un standard de l’OMG issu d’une démarche de normalisation lancée dans les années 2000.

**Q14 : Qu’est-ce que le MDA ?**

**Réponse :** Le *Model-Driven Architecture* sépare les besoins métier des choix techniques. On précise progressivement les modèles, puis on les utilise pour guider l’implémentation.

| Modèle | Niveau | Exemple |
| --- | --- | --- |
| CIM | Indépendant de l’informatique. | Décrire le processus de prise de commande en BPMN. |
| PIM | Indépendant de la plateforme. | Définir les rôles, le contrat et les interactions des services. |
| PSM | Spécifique à une plateforme. | Décrire leur implémentation avec Jakarta EE. |

## 5. SOAP · Enveloppe, WSDL et UDDI

**Q1 : Comment distinguer le contrat, le schéma des données et l’annuaire ?**

**Réponse :** Le **WSDL** décrit comment appeler le service. Le **XSD** décrit les types et contraintes des données XML. L’**UDDI** peut référencer le fournisseur, les services et leurs liaisons. Les entrées sont traditionnellement présentées comme pages blanches, jaunes ou vertes selon qu’elles décrivent l’entreprise, son activité ou les détails techniques.

**Q2 : Que contient un message SOAP ?**

| Élément | Rôle |
| --- | --- |
| `Envelope` | Racine obligatoire qui contient le message. |
| `Header` | Bloc facultatif contenant des informations de traitement, comme des métadonnées de sécurité. |
| `Body` | Bloc obligatoire contenant la demande, la réponse ou un `Fault`. |
| `Fault` | Erreur structurée transportée dans le corps SOAP. |

**Q3 : Comment lire un WSDL 1.1 ?**

| Partie | Rôle |
| --- | --- |
| `types` | Décrit les données, généralement à l’aide d’un schéma XSD. |
| `message` | Déclare les données échangées. |
| `portType` | Déclare les opérations et leurs messages d’entrée et de sortie. |
| `binding` | Lie les opérations à un protocole et à un format concret. |
| `service` et `port` | Indiquent les points d’accès, dont l’adresse du service SOAP. |

**Q4 : Dans quel ordre utilise-t-on ces éléments ?**

**Réponse :** Le fournisseur déploie le service et peut le publier dans un annuaire. Le client le découvre ou obtient directement son adresse, lit le WSDL, puis envoie une requête SOAP compatible. UDDI intervient dans la découverte. Un service existant peut fournir son WSDL à l’adresse de l’endpoint suivie de `?wsdl`, comme dans le TP.

**Liaison et transport.** En style `document`, le corps transporte des éléments XML décrits par le schéma. En style `rpc`, il représente un appel d’opération avec ses paramètres. L’option `use="literal"` demande de suivre le schéma XML. SOAP peut être lié à différents transports. Le TP utilise HTTP POST.

## 6. JAX-WS · Annotations, outils et déploiement

**Q5 : Quel est le rôle de JAX-WS et de ses annotations ?**

**Réponse :** JAX-WS fournit l’API Java pour les services SOAP. JAXB assure la conversion entre Java et XML, par exemple `int` vers `xs:int`.

| Annotation | Rôle |
| --- | --- |
| `@WebService` | Déclare le service. `serviceName` et `targetNamespace` personnalisent son nom et son espace de noms. |
| `@WebMethod` | Permet de renommer une opération avec `operationName` ou de l’exclure avec `exclude = true`. |
| `@WebParam`, `@WebResult` | Précisent les noms des paramètres et du résultat dans le contrat. |
| `@Oneway` | Déclare une opération sans message de réponse métier. La méthode Java retourne `void`. |

**Q6 : Quels outils interviennent côté serveur et côté client ?**

**Réponse :** `wsgen` part de l’implémentation Java et génère les artefacts serveur. Son option `-wsdl` peut générer le contrat. `wsimport` part du WSDL et génère les classes du client. Son option `-keep` conserve les fichiers source générés. Ces outils ne sont plus livrés avec le JDK depuis Java 11. Le TP utilise une implémentation externe, Metro.

**Q7 : Comment publier et tester le service ?**

**Réponse :** `Endpoint.publish` peut exposer un service Java autonome avec une implémentation compatible. Dans le projet Tomcat–Metro, `web.xml` déclare `WSServletContextListener` et `WSServlet`. `sun-jaxws.xml` associe la classe annotée au chemin du service. Les mappings doivent correspondre. Un client généré instancie la classe de service, récupère le port, puis appelle l’opération. Bruno ou SoapUI permet aussi d’envoyer directement une enveloppe.

| Version SOAP | Type de contenu sur HTTP | Action |
| --- | --- | --- |
| 1.1 | `text/xml` | En-tête HTTP `SOAPAction`. |
| 1.2 | `application/soap+xml` | Paramètre `action` du type de contenu si utilisé. |

Les espaces de noms de l’enveloppe diffèrent entre ces deux versions. En SOAP 1.2, un `Fault` contient notamment `Code` et `Reason`. Des standards WS-* peuvent compléter SOAP, par exemple WS-Security pour la sécurité du message.

## 7. SOAP · Lire un appel du projet

### Exemple · Conversion euro-dirham

Extrait de `ExempleJaxWs`. Le taux utilisé est celui du TP.

```java
@WebMethod
public double changeEuroToDh(@WebParam(name = "Montant") double mt) {
    return mt * 11.05;
}
```

Dans la collection Bruno, la requête est un `POST /demosoap/demoWsSoap` avec `Content-Type: text/xml; charset=utf-8` et `SOAPAction: ""`. Le contrat est accessible au même chemin avec `?wsdl`.

```xml
<env:Envelope xmlns:env="http://schemas.xmlsoap.org/soap/envelope/"
              xmlns:ws="http://soapdemo/">
    <env:Body>
        <ws:changeEuroToDh>
            <Montant>100</Montant>
        </ws:changeEuroToDh>
    </env:Body>
</env:Envelope>
```

**Résultat attendu.** La réponse contient la valeur **1 105**. Le préfixe `ws` peut changer si l’espace de noms reste identique. Le nom de l’opération et celui du paramètre doivent correspondre au contrat.

**Lire la réponse.** Le corps contient l’élément `changeEuroToDhResponse` avec la valeur `return`. Si le serveur renvoie un `Fault`, lire son code et son motif. En cas d’échec, vérifier d’abord l’endpoint et le déploiement, puis la version SOAP, le nom de l’opération, le namespace et les paramètres du WSDL.

## 8. REST · Ressources et sémantique HTTP

**Q1 : Qu’est-ce que REST ?**

**Réponse :** REST signifie *Representational State Transfer*. C’est un style d’architecture qui identifie les **ressources** par URI et échange leurs **représentations** avec une interface uniforme. Par exemple, `/students/1` identifie un étudiant et le JSON renvoyé décrit son état.

**Q2 : Quelles sont les contraintes de REST ?**

**Réponse :** Séparer le client du serveur, garder les interactions sans état conversationnel côté serveur, définir les réponses qui peuvent être mises en cache, utiliser une interface uniforme et permettre une architecture en couches. Le code à la demande est facultatif. Les représentations peuvent inclure des liens vers les actions possibles.

**Q3 : Que veut dire « sans état » ?**

**Réponse :** En REST, la contrainte s’applique à chaque requête HTTP. Par exemple, pour lire une commande, le client fournit son identifiant dans l’URI et les informations d’authentification nécessaires. Le serveur peut lire la commande en base.

| Méthode | Usage courant | Réponse possible |
| --- | --- | --- |
| GET | Consulter une ressource. | `200 OK` ou `404 Not Found`. |
| POST | Soumettre une demande ou créer un élément dans une collection. | `201 Created` si la ressource est créée. |
| PUT | Remplacer l’état de la ressource à une URI connue. | `200 OK` ou `204 No Content` après modification. |
| PATCH | Appliquer une modification partielle. | `200 OK` ou `204 No Content`. |
| DELETE | Supprimer la ressource. | `200 OK` ou `204 No Content`. |

**Q4 : Quelle différence entre méthode sûre et méthode idempotente ?**

**Réponse :** Une méthode est sûre si le client demande une consultation, comme avec GET. Elle est idempotente si répéter la même requête a le même effet attendu qu’un seul appel. GET, PUT et DELETE sont idempotentes. POST et PATCH ne le garantissent pas.

**Q5 : Quelle différence entre Content-Type et Accept ?**

**Réponse :** `Content-Type` indique le format du corps envoyé. `Accept` indique les formats acceptés en réponse. Un corps d’un format non pris en charge peut donner **415**. Une représentation incompatible avec `Accept` peut donner **406**. Une requête invalide peut donner **400**.

## 9. REST · JAX-RS et exemple du projet

**Q6 : À quoi servent les annotations JAX-RS ?**

| Annotation | Rôle |
| --- | --- |
| `@ApplicationPath` | Définit le préfixe de l’application JAX-RS. |
| `@Path` | Définit le chemin d’une ressource ou d’une méthode. |
| `@GET`, `@POST`, `@PUT`, `@DELETE` | Associent une méthode HTTP à un traitement. |
| `@PathParam` | Lit une valeur du chemin, comme `1` dans `/students/1`. |
| `@QueryParam` | Lit un paramètre après `?`, comme `page` dans `?page=2`. |
| `@Consumes`, `@Produces` | Précisent les types de médias acceptés en entrée et produits en sortie. |

**Q7 : Comment développer et consommer un service REST ?**

**Réponse :** Définir les ressources, les URI, les méthodes HTTP et les réponses. Implémenter les traitements, déployer l’application, puis tester les méthodes et codes de retour. Le client utilise HTTP directement. **Jersey** et **RESTEasy** sont deux implémentations de JAX-RS.

### Exemple · Consulter un étudiant

Extrait de `StudentService`, dont la classe porte `@Path("/students")`.

```java
@GET
@Path("/{id}")
@Produces(MediaType.APPLICATION_JSON)
public Response getStudentById(@PathParam("id") int id) {
    Student s = dao.getStudentById(id);
    if (s == null || s.getIdStudent() == 0) {
        return Response.status(404).entity("not found").build();
    }
    return Response.ok(s).build();
}
```

**Requête Bruno.** `GET /DemoWsRest1/students/1`. Si l’étudiant existe, le service renvoie **200** et sa représentation JSON. Sinon, il renvoie **404**. Le DAO cherche l’étudiant. La ressource choisit la réponse HTTP.

**Lire l’URI.** Dans cet exemple, `/DemoWsRest1` est le contexte du WAR, `/` le préfixe de l’application, `/students` le chemin de la ressource et `1` la valeur de `{id}`. La classe `Response` permet d’indiquer le statut, le corps et les en-têtes. Un fournisseur comme Jackson ou JSON-B sérialise l’objet Java en JSON.

**Variante.** Une recherche `GET /students/search?nom=Alami` reçoit `nom` avec `@QueryParam`. Une méthode qui porte un chemin et renvoie un objet affecté au traitement de la suite de l’URI est un *sub-resource locator*. Elle ne porte pas elle-même de verbe HTTP.

## 10. Clients, serveurs et diagnostic

**Q1 : Comment consommer les services depuis Java ou Android ?**

| Client | SOAP | REST |
| --- | --- | --- |
| Java | Utiliser le port JAX-WS de la section 6. | Construire la cible et appeler le verbe HTTP avec un client JAX-RS. |
| Android | Une bibliothèque comme KSoap2 construit l’enveloppe et lit le résultat. | Une bibliothèque comme Volley envoie la requête, puis traite la réponse ou l’erreur. |
| Outil de test | Bruno ou SoapUI envoie le corps XML. Le navigateur peut afficher le WSDL. | Bruno ou curl teste les méthodes HTTP. Le navigateur permet une lecture simple en GET. |

Pour un client Android sur un autre appareil, utiliser une adresse qui permet de joindre le serveur et déclarer la permission INTERNET.

**Extrait client REST Java.**

```java
try (Client client = ClientBuilder.newClient()) {
    String json = client.target(url)
                        .request(MediaType.APPLICATION_JSON)
                        .get(String.class);
}
```

**Q2 : Quelle différence entre Tomcat et WildFly ?**

**Réponse :** Tomcat fournit le conteneur Web. Dans le TP SOAP, Metro apporte l’implémentation JAX-WS. WildFly fournit un serveur d’applications qui intègre RESTEasy. Les anciens exemples Java EE utilisent `javax.*`. Les projets Jakarta EE 9 et suivants utilisent `jakarta.*` pour les API migrées. Le code, les bibliothèques et le serveur doivent être compatibles.

**Q3 : Comment interpréter les erreurs REST les plus fréquentes ?**

| Réponse | Cause à vérifier |
| --- | --- |
| `404 Not Found` | Contexte ou chemin incorrect, application absente ou ressource introuvable. |
| `405 Method Not Allowed` | La ressource existe, mais le verbe HTTP n’est pas déclaré pour ce chemin. |
| `415 Unsupported Media Type` | Le `Content-Type` du corps ne correspond pas aux formats acceptés. |

**Sécurité et limites.** HTTPS protège le transport. Le serveur authentifie le client et contrôle ses droits sur la ressource. OAuth 2.0 peut encadrer une autorisation d’accès déléguée. Un contrat compatible, des contrôles d’entrée et des erreurs claires facilitent l’intégration entre applications. JAX-RS fournit les annotations. La conception des URI et le choix des méthodes restent à la charge du développeur.
