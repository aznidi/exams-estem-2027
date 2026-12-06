# REST · Examens corrigés et questions de cours

## Examen 2024–2025 · Questions de cours

**Q1 : Expliquer via un schéma le principe d’un système distribué.**

**Réponse :** Les composants d’une application distribuée sont répartis sur plusieurs machines reliées par un réseau. Le client envoie une requête à un service distant. Le serveur exécute le traitement, accède si besoin aux données et renvoie la réponse.

```mermaid
flowchart LR
  C["Machine 1 · Client"] -->|"Requête HTTP"| S["Machine 2 · Service"]
  S -->|"Réponse HTTP"| C
  S <-->|"SQL via le DAO"| D["Machine 3 · Base de données"]
```

**Q2 : Donner les acronymes suivants : WSDL, UDDI et SOAP.**

**Réponse :** WSDL signifie *Web Services Description Language*. UDDI signifie *Universal Description, Discovery and Integration*. SOAP signifie *Simple Object Access Protocol*.

**Q3 : Comparer un Web Service JAX-RS et un Web Service JAX-WS.**

**Réponse :** JAX-RS expose des ressources adressées par URI et utilise les méthodes HTTP, avec des formats comme JSON, XML ou texte. Il utilise notamment `@Path`, `@GET` et `@Produces`. JAX-WS expose des opérations SOAP, échange des enveloppes XML et décrit le contrat avec un WSDL. Il utilise notamment `@WebService`, `@WebMethod` et `@WebParam`. WADL est un format de description REST présenté dans le cours. Son usage est facultatif.

**Q4 : Donner la démarche de développement, de déploiement et de consommation d’un Web Service JAX-WS.**

**Réponse :** Développer et tester les couches DAO et métier, puis écrire la classe annotée JAX-WS. Générer les artefacts serveur avec `wsgen` selon la démarche du cours, déployer le service et récupérer son WSDL. Tester un message avec un client XML, puis utiliser `wsimport` pour générer les stubs du client Java et appeler les opérations.

**Q5 : Citer deux frameworks Java utilisés pour développer un Web Service REST.**

**Réponse :** RESTEasy et Jersey implémentent JAX-RS.

## Examens 2025–2026 · Questions propres aux deux versions

### Version 1

**Q1 : Citer trois technologies middleware.**

**Réponse :** RMI permet d’appeler une méthode d’un objet Java distant. CORBA permet à des objets distribués d’interagir indépendamment de leur langage. EJB permet d’exécuter des composants métier Java dans un conteneur serveur.

**Q4 : Décrire la démarche pour développer et consommer un WS JAX-RS.**

**Réponse :** Créer le projet Web, écrire la ressource Java et définir les chemins et méthodes HTTP avec les annotations JAX-RS. Configurer RESTEasy avec `web.xml` dans le TP, puis déployer le WAR sur JBoss/WildFly. Tester les URL avec un navigateur pour GET ou Bruno pour les autres méthodes. Un client Java Jersey peut invoquer les ressources HTTP.

### Version 2

**Q2 : Décrire les concepts suivants : WSDL, UDDI et SOAP.**

**Réponse :** WSDL décrit le contrat XML du service, ses opérations, ses types et son adresse. UDDI est un annuaire pour publier et rechercher des services. SOAP définit la structure XML des messages échangés entre applications.

**Q5 : Citer deux avantages de l’architecture distribuée.**

**Réponse :** La flexibilité permet de déplacer un service d’un serveur à l’autre à condition de maintenir son accès. L’évolutivité permet d’ajouter des instances ou des services lorsque la demande augmente.

## BanqueService · Avec DAO (2024–2025 et 2025–2026 V2)

**Exercice Q1 : Donner le code Java de la classe BanqueService.**

**Réponse :** La ressource expose un accueil texte, une recherche JSON et un tableau HTML. L’énoncé fournit la classe `Compte` et les méthodes DAO. Le code utilise les noms de classes et d’accesseurs du document autorisé. L’absence de compte est traitée par une réponse HTTP 404.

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
        String html = "<html><body><table border='1'>";
        html += "<tr><th>Numéro</th><th>Date de création</th>";
        html += "<th>Solde</th></tr>";

        for (Compte c : dao.getAllCompte()) {
            html += "<tr><td>" + c.getNumero() + "</td>";
            html += "<td>" + c.getDateCreation() + "</td>";
            html += "<td>" + c.getSolde() + "</td></tr>";
        }
        return html + "</table></body></html>";
    }
}
```

## BanqueService · Sans DAO et avec type (2025–2026 V1)

**Exercice Q1 : Donner le code Java de la classe BanqueService.**

**Réponse :** Conserver `accueil()` et les annotations de la solution précédente. Retirer le DAO et déclarer une liste de comptes. Ajouter des comptes à cette liste avant le test, avec le constructeur de la classe `Compte` fournie. Initialiser les données dans la classe plutôt que de compter sur une requête précédente, car une ressource JAX-RS est généralement créée par requête.

```java
// Ajouter import java.util.ArrayList; et import java.util.List;
private final List<Compte> comptes = new ArrayList<>();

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
    String html = "<html><body><table border='1'>";
    html += "<tr><th>Numéro</th><th>Date de création</th>";
    html += "<th>Solde</th><th>Type</th></tr>";

    for (Compte c : comptes) {
        html += "<tr><td>" + c.getNumero() + "</td>";
        html += "<td>" + c.getDateCreation() + "</td>";
        html += "<td>" + c.getSolde() + "</td>";
        html += "<td>" + c.getType() + "</td></tr>";
    }
    return html + "</table></body></html>";
}
```

Le type est fourni par `Compte.getType()` et figure dans le tableau HTML. La sérialisation JSON le reprend si la propriété est exposée par son accesseur. Les valeurs prévues sont compte courant et compte épargne.

## BanqueService · Déployer et tester les trois routes

**Exercice Q2 : Donner le code du fichier web.xml pour déployer le Web Service JAX-RS développé avec RESTEasy de JBoss.**

**Réponse :** Le document autorisé utilise la configuration RESTEasy historique avec les imports `javax.ws.rs`. Placer ce fichier dans `WEB-INF/web.xml` avec la version de RESTEasy et le serveur correspondants.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee" version="4.0">
    <display-name>BanqueService</display-name>
    <context-param>
        <param-name>resteasy.scan</param-name>
        <param-value>true</param-value>
    </context-param>
    <listener>
        <listener-class>org.jboss.resteasy.plugins.server.servlet.ResteasyBootstrap</listener-class>
    </listener>
    <servlet>
        <servlet-name>Resteasy</servlet-name>
        <servlet-class>org.jboss.resteasy.plugins.server.servlet.HttpServletDispatcher</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>Resteasy</servlet-name>
        <url-pattern>/*</url-pattern>
    </servlet-mapping>
</web-app>
```

Les chemins ci-dessous s’ajoutent au contexte du WAR. Utiliser un numéro de compte présent dans le DAO ou la liste.

| Requête | Réponse attendue |
| --- | --- |
| `GET /banque/accueil?nom=Amal%20Benali` | Texte « Bonjour le client : Amal Benali » |
| `GET /banque/compte/1` | Compte JSON ou `404` si le numéro est absent |
| `GET /banque/comptes` | Tableau HTML, avec une colonne Type en V1 |

Dans l’atelier existant sur un WildFly Jakarta EE, les imports deviennent `jakarta.ws.rs` et `@ApplicationPath("/")` active les routes. Utiliser cette configuration Jakarta séparément du déploiement historique ci-dessus.

## Atelier REST · CRUD Student du projet Eclipse

**Question : Comment exposer les opérations CRUD du DAO sous /students ?**

**Réponse :** Dans le projet Jakarta, la classe `RestApplication` hérite de `Application` et porte `@ApplicationPath("/")`. La ressource ci-dessous reprend le DAO du projet. Dans le DAO actuel, l’identifiant `0` signale un objet vide.

```java
package ws;

import dao.DaoImp;
import dao.Student;
import jakarta.ws.rs.*;
import jakarta.ws.rs.core.Response;
import java.util.List;

@Path("/students")
@Produces("application/json")
public class StudentService {
    private final DaoImp dao = new DaoImp();

    @GET
    public List<Student> getAllStudents() {
        return dao.getAllStudent();
    }

    @GET
    @Path("/{id}")
    public Response getStudentById(@PathParam("id") int id) {
        Student student = dao.getStudentById(id);
        return absent(student) ? notFound() : Response.ok(student).build();
    }

    @POST
    @Consumes("application/json")
    public Response addStudent(Student student) {
        dao.addStudent(student);
        return Response.status(201).entity("created").build();
    }

    @PUT
    @Path("/{id}")
    @Consumes("application/json")
    public Response updateStudent(@PathParam("id") int id, Student student) {
        if (absent(dao.getStudentById(id))) return notFound();
        dao.updateStudent(id, student);
        return Response.ok("updated").build();
    }

    @DELETE
    @Path("/{id}")
    public Response deleteStudent(@PathParam("id") int id) {
        if (absent(dao.getStudentById(id))) return notFound();
        dao.deleteStudent(id);
        return Response.ok("deleted").build();
    }

    private boolean absent(Student student) {
        return student == null || student.getIdStudent() == 0;
    }

    private Response notFound() {
        return Response.status(404).entity("not found").build();
    }
}
```

## Atelier REST · JDBC et vérification avec Bruno

**Question : Quels champs et quelle base utilise le projet de laboratoire ?**

**Réponse :** Le DAO JDBC utilise la base MySQL locale `webservice`. `ID_STUDENT` correspond à l’identifiant généré. Le DAO stocke le prénom, le nom et la date de naissance dans les champs ci-dessous.

```sql
CREATE DATABASE IF NOT EXISTS webservice;
USE webservice;

CREATE TABLE IF NOT EXISTS STUDENTS (
    ID_STUDENT INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    FIRST_NAME_STUDENT VARCHAR(100) NOT NULL,
    LAST_NAME_STUDENT VARCHAR(100) NOT NULL,
    DATE_BIRTH_STUDENT DATE NOT NULL
);
```

**Question : Comment enchaîner les requêtes Bruno ?**

**Réponse :** Utiliser `http://localhost:8080/DemoWsRest1/students`. Créer un étudiant avec POST et un corps JSON, puis lire la liste et relever son identifiant. Utiliser cet identifiant dans GET, PUT et DELETE. Relire la ressource après chaque écriture pour contrôler son effet.

```json
{
  "firstNameStudent": "Yasmine",
  "lastNameStudent": "Martin",
  "dateBirthStudent": "2000-01-15"
}
```

| Opération du projet | Statut attendu |
| --- | --- |
| GET liste ou détail, PUT ou DELETE réussi | `200` |
| POST réussi | `201` |
| Détail, mise à jour ou suppression d’un ID absent | `404` |

## Questions de cours · Ressources, méthodes et formats

**Q1 : Que désignent REST et JAX-RS ?**

**Réponse :** REST signifie *Representational State Transfer*. C’est un style d’architecture orienté ressources. JAX-RS signifie *Java API for RESTful Web Services* et fournit les types et annotations Java pour développer ces services.

**Q2 : Quel est le rôle des méthodes HTTP ?**

**Réponse :** GET consulte une ressource, POST transmet généralement une création ou une action, PUT remplace l’état d’une ressource identifiée et DELETE la supprime. En REST, la ressource est identifiée par l’URI.

**Q3 : Quelle différence entre @PathParam et @QueryParam ?**

**Réponse :** `@PathParam` lit une variable du chemin, par exemple `num` dans `/compte/1`. `@QueryParam` lit une valeur après le point d’interrogation, par exemple `nom` dans `/accueil?nom=Amal`. `@FormParam` lit un champ d’un formulaire encodé et `@HeaderParam` lit un en-tête HTTP.

**Q4 : À quoi servent @Consumes, @Produces, Content-Type et Accept ?**

**Réponse :** `@Consumes` annonce les types de corps acceptés et `@Produces` les formats qu’une opération peut produire. `Content-Type` indique le format du corps transmis. `Accept` indique les formats souhaités en réponse.

**Q5 : Que veut dire sans état en REST ?**

**Réponse :** Chaque requête fournit les informations nécessaires à son traitement. Le serveur peut conserver les données métier en base.

**Q6 : Quels codes de retour faut-il connaître ?**

**Réponse :** `200` indique un succès avec réponse, `201` une création, `204` un succès sans corps, `400` une requête invalide, `404` une ressource introuvable et `415` un format de corps non pris en charge.

## Questions de cours · Client REST, SOA et modélisation

**Q1 : Comment un client Java ou Android consomme-t-il un service REST ?**

**Réponse :** Le client Java peut utiliser Jersey pour construire une cible, envoyer la méthode HTTP et lire la réponse. L’exemple Android du cours utilise Volley pour lancer la requête et traiter le résultat JSON dans le rappel prévu.

**Q2 : Quelle différence entre un service et une architecture SOA ?**

**Réponse :** Un service expose une capacité par une interface définie. SOA signifie *Service-Oriented Architecture* et organise un système autour de services qui échangent des messages et peuvent être composés selon un besoin métier.

**Q3 : Que signifie couplage faible ?**

**Réponse :** Le consommateur dépend du contrat du service. Le fournisseur peut faire évoluer son implémentation sans modifier le consommateur tant que le contrat reste compatible.

**Q4 : Que désignent composition et chorégraphie ?**

**Réponse :** La composition combine plusieurs services pour réaliser un processus. La chorégraphie décrit l’ordre des échanges entre ces services.

**Q5 : Quelles approches servent à identifier les services d’une SOA ?**

**Réponse :** *Top-down* part des besoins métier. *Bottom-up* part des applications et composants existants. *Meet in the middle* rapproche les besoins métier et les capacités disponibles.

**Q6 : À quoi sert SoaML ?**

**Réponse :** SoaML étend UML pour modéliser les services. Il décrit notamment les participants, les interfaces et ports, les contrats de service et les compositions.