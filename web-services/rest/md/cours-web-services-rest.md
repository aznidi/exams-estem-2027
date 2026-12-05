# Développer un service web REST

## 1. Comprendre REST

REST est un style d’architecture dans lequel un client accède à des **ressources** par des identifiants, généralement des URI dans une API HTTP. Une ressource peut être une collection d’étudiants ou un étudiant précis. Le serveur renvoie une **représentation** de cette ressource, au format JSON dans ce cours.

Une requête contient la méthode HTTP, l’URI et les informations dont le serveur a besoin pour la traiter. Pour une écriture, elle peut aussi contenir un corps. Le serveur renvoie un code de statut et, selon l’opération, une représentation ou un message.

| Méthode | URI de la ressource | Opération |
| --- | --- | --- |
| `GET` | `/students` | Lire la liste |
| `GET` | `/students/{id}` | Lire un étudiant |
| `POST` | `/students` | Ajouter un étudiant à la collection |
| `PUT` | `/students/{id}` | Remplacer les valeurs modifiables d’un étudiant |
| `DELETE` | `/students/{id}` | Supprimer un étudiant |

### Lire les en-têtes et les statuts

`Accept: application/json` indique le format de réponse souhaité. `Content-Type: application/json` décrit le format du corps envoyé par le client. Pour un `GET` sans corps, `Accept` suffit.

| Statut | Signification |
| --- | --- |
| `200 OK` | Lecture ou traitement réussi avec réponse |
| `201 Created` | Ressource créée |
| `204 No Content` | Traitement réussi sans corps de réponse |
| `400 Bad Request` | Requête invalide |
| `404 Not Found` | Route ou ressource introuvable |
| `415 Unsupported Media Type` | Format du corps non pris en charge |

Une requête REST est **sans état de session côté serveur** au sens où les informations nécessaires à son traitement accompagnent chaque appel. Les données métier, comme les étudiants, restent stockées en base.

## 2. Créer et déployer une première ressource

### Activer Jakarta REST

Dans Eclipse, configurez un **Dynamic Web Project** avec **WildFly** comme environnement d’exécution. Avec le projet existant, ajoutez simplement son module dans la vue **Servers**. Placez les classes sous `src/main/java`. WildFly fournit l’implémentation Jakarta REST. Pour le CRUD, conservez aussi le pilote JDBC MySQL dans les bibliothèques déployées.

**RestApplication.java**

```java
package ws;

import jakarta.ws.rs.ApplicationPath;
import jakarta.ws.rs.core.Application;

@ApplicationPath("/")
public class RestApplication extends Application {
}
```

**BonjourResource.java**

```java
package ws;

import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;

@Path("/bonjour")
public class BonjourResource {
    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String bonjour() {
        return "Bonjour";
    }
}
```

### Vérifier le déploiement

Démarrez WildFly, publiez le module et relevez son **contexte de déploiement**. L’URL associe l’origine du serveur, le contexte du module, `@ApplicationPath` et `@Path`. Avec le contexte du laboratoire et la ressource ci-dessus, essayez `GET http://localhost:8080/DemoWsRest1/bonjour`. La réponse attendue est `200 OK` avec le texte `Bonjour`.

Pour les ressources JSON, `@Produces` annonce le format de sortie et `@Consumes` annonce le format attendu en entrée.

## 3. Préparer le modèle et la base de données

La couche REST reçoit une requête, le **DAO** applique l’opération JDBC et MySQL conserve les données. La classe `Student` représente un étudiant. Le fournisseur JSON utilise le constructeur sans argument et les accesseurs pour convertir les données.

| Propriété Java et JSON | Type dans le projet | Colonne MySQL |
| --- | --- | --- |
| `idStudent` | `int` | `ID_STUDENT` |
| `firstNameStudent` | `String` | `FIRST_NAME_STUDENT` |
| `lastNameStudent` | `String` | `LAST_NAME_STUDENT` |
| `dateBirthStudent` | `java.sql.Date` | `DATE_BIRTH_STUDENT` |

### Initialiser la table de laboratoire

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

L’application source cible `webservice` sur MySQL local. Vérifiez que le pilote est déployé et configurez les identifiants de connexion pour votre environnement. La date envoyée dans les exemples Bruno a le format `AAAA-MM-JJ`.

### Relier le DAO à JDBC

Le DAO utilise `SELECT` pour les lectures, puis `INSERT`, `UPDATE` et `DELETE` pour les écritures. Les opérations sur un étudiant ciblent `ID_STUDENT`. Les lectures transforment chaque ligne du `ResultSet` en objet `Student`.

### Exemple JDBC · Insérer un étudiant

Dans le DAO, exécutez la requête sur une connexion `connection` déjà ouverte. Les trois paramètres correspondent aux colonnes de l’insertion.

```java
String sql = "INSERT INTO STUDENTS "
    + "(FIRST_NAME_STUDENT, LAST_NAME_STUDENT, DATE_BIRTH_STUDENT) "
    + "VALUES (?, ?, ?)";
try (PreparedStatement ps = connection.prepareStatement(sql)) {
    ps.setString(1, student.getFirstNameStudent());
    ps.setString(2, student.getLastNameStudent());
    ps.setDate(3, student.getDateBirthStudent());
    int lignesInserees = ps.executeUpdate();
}
```

## 4. Exposer les opérations CRUD

Cette ressource reprend le DAO et le modèle de l’exercice. Déclarez la ressource sous `/students`. Le gabarit `/{id}` donne à `@PathParam("id")` la valeur de l’identifiant dans l’URL.

**StudentService.java**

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

Le test `idStudent == 0` correspond au DAO REST lu, qui peut retourner un objet vide en l’absence de ligne.

## 5. Tester le CRUD avec Bruno

Ouvrez la collection REST avec Bruno. Les requêtes existantes utilisent `http://localhost:8080/DemoWsRest1/students`. Les identifiants enregistrés dans la collection sont des exemples. Pour les tests d’écriture, utilisez un étudiant créé pour l’exercice.

| Ordre | Requête | Contrôle attendu |
| --- | --- | --- |
| 1 | `POST /students` | `201` et message `created` |
| 2 | `GET /students` | `200` et liste contenant l’étudiant. Relever son `idStudent` |
| 3 | `GET /students/{id}` | `200` et données de cet étudiant |
| 4 | `PUT /students/{id}` | `200` et message `updated`. Relire pour vérifier les valeurs |
| 5 | `DELETE /students/{id}` | `200` et message `deleted` |
| 6 | `GET /students/{id}` | `404` après suppression |

### Corps JSON pour créer ou modifier

Dans Bruno, sélectionnez **Body → JSON** pour `POST` et `PUT`. Le type de contenu attendu est `application/json`. Pour l’étape de modification, changez le nom ou la date dans le corps et placez l’identifiant réel dans l’URL.

```json
{
  "firstNameStudent": "Yasmine",
  "lastNameStudent": "Martin",
  "dateBirthStudent": "2000-01-15"
}
```

### Diagnostiquer les écarts

Un `404` sur toute la collection invite à contrôler le contexte et la publication du module. Sur un identifiant précis, vérifiez l’existence de l’étudiant et le gabarit `/{id}` dans la ressource. Un `415` indique qu’il faut vérifier le type de corps et `Content-Type`.

Le DAO REST de l’exercice intercepte certaines erreurs JDBC et les journalise. Un message `created`, `updated` ou `deleted` doit donc être confirmé par une relecture. Une API qui doit garantir le succès remonte les erreurs de persistance et vérifie le résultat de l’écriture avant de répondre.

Dans cette implémentation, les messages courts sont des chaînes. Pour garantir un corps JSON, renvoyez un objet avec une propriété `message`. Pour un corps texte, déclarez `text/plain`.