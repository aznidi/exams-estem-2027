# Développer un service web SOAP

## 1. Comprendre SOAP et le contrat WSDL

SOAP est un **protocole d’échange de messages XML**. Dans ce cours, le client envoie une enveloppe SOAP 1.1 par HTTP. Le nom de l’opération et ses paramètres figurent dans le corps XML. Plusieurs opérations peuvent ainsi partager une même URL de service.

| Élément | Rôle |
| --- | --- |
| `Envelope` | Élément racine du message SOAP |
| `Header` | Informations additionnelles, facultatives ici |
| `Body` | Appel d’opération ou réponse du service |
| `Fault` | Erreur SOAP transportée dans le corps |
| WSDL | Contrat décrivant les opérations, les messages, le binding et l’adresse |
| XSD | Définition de la structure et des types XML |

### Lire un contrat

Ouvrez le WSDL avant de construire une requête. Identifiez l’adresse du service dans `soap:address`, puis l’opération et le binding. Relevez l’espace de noms et les éléments attendus dans le schéma, ainsi que le paramètre `SOAPAction` défini pour l’opération. Le préfixe XML est un alias. Sa valeur textuelle peut changer tant que l’URI d’espace de noms associée reste correcte.

### Les rôles de Jakarta XML Web Services et JAXB

Jakarta XML Web Services permet de déclarer des opérations SOAP dans une classe Java. **Metro** fournit l’implémentation utilisée dans l’exercice. **JAXB** assure la conversion entre les objets Java et leur représentation XML.

## 2. Écrire le service et préparer le WAR

Créez ou ouvrez un projet Maven de type `war` dans Eclipse. Les classes sont sous `src/main/java` et les descripteurs de déploiement sous `src/main/webapp/WEB-INF`. Le projet de laboratoire compile avec un JDK 17 et s’exécute sur Tomcat 10.1.

| Dépendance Maven utilisée | Rôle |
| --- | --- |
| `jakarta.jws:jakarta.jws-api:3.0.0` | Annotations de service web |
| `com.sun.xml.ws:jaxws-rt:4.0.0` | Runtime Metro pour traiter les appels SOAP |
| `mysql:mysql-connector-java:8.0.13` | Pilote employé par le DAO du laboratoire |

Déclarez ces dépendances dans `<dependencies>` de `pom.xml`. Le runtime Metro doit être disponible dans le WAR déployé sur Tomcat.

**ExempleJaxWs.java**

```java
package soapdemo;

import jakarta.jws.WebMethod;
import jakarta.jws.WebParam;
import jakarta.jws.WebService;

@WebService
public class ExempleJaxWs {
    @WebMethod
    public String seeHello() {
        return "Hi All!!";
    }

    @WebMethod
    public double changeEuroToDh(@WebParam(name = "Montant") double montant) {
        return montant * 11.05;
    }
}
```

`@WebService` déclare la classe de service. `@WebMethod` identifie les opérations exposées dans l’exemple. `@WebParam(name = "Montant")` fixe le nom de l’élément XML transmis par le client. Le taux `11.05` sert uniquement au calcul de démonstration.

## 3. Configurer Metro et vérifier le WSDL

**WEB-INF/sun-jaxws.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<endpoints xmlns="http://java.sun.com/xml/ns/jax-ws/ri/runtime"
           version="2.0">
    <endpoint name="Demo1WsSoap"
              implementation="soapdemo.ExempleJaxWs"
              url-pattern="/demoWsSoap" />
</endpoints>
```

**WEB-INF/web.xml**

```xml
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee" version="5.0">
    <listener>
        <listener-class>
            com.sun.xml.ws.transport.http.servlet.WSServletContextListener
        </listener-class>
    </listener>
    <servlet>
        <servlet-name>Demo1WsSoap</servlet-name>
        <servlet-class>
            com.sun.xml.ws.transport.http.servlet.WSServlet
        </servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>Demo1WsSoap</servlet-name>
        <url-pattern>/demoWsSoap</url-pattern>
    </servlet-mapping>
</web-app>
```

### Publier dans Eclipse

Ajoutez le module au serveur Tomcat dans la vue **Servers**, puis démarrez et publiez le serveur. Le contexte de déploiement de l’exercice est `/demosoap`. Si le serveur attribue un autre contexte au WAR, utilisez celui affiché dans Eclipse.

Ouvrez `http://localhost:8080/demosoap/demoWsSoap?wsdl`. Vérifiez que le contrat expose `seeHello` et `changeEuroToDh`. Les requêtes SOAP se transmettent à la même adresse **sans** `?wsdl`. Si l’URL du WSDL échoue, vérifiez le contexte, la publication du WAR et la correspondance des deux `url-pattern`.

## 4. Relier le service aux données des étudiants

Le service SOAP délègue les opérations à `DaoImp`. Le DAO JDBC lu cible actuellement la base MySQL `webservice`. Les deux exercices peuvent donc utiliser la même table si leurs connexions restent configurées ainsi.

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

`Student` expose les propriétés `idStudent`, `firstNameStudent`, `lastNameStudent` et `dateBirthStudent` via des accesseurs publics et un constructeur sans argument. MySQL attribue l’identifiant à l’insertion. Le DAO utilise des `PreparedStatement` pour lier les paramètres, puis mappe les résultats SQL vers des objets `Student`.

### Adapter la date SQL au XML

Sur le getter `getDateBirthStudent()`, ajoutez `@XmlJavaTypeAdapter(DateAdapter.class)` et importez `jakarta.xml.bind.annotation.adapters.XmlJavaTypeAdapter`. L’adaptateur convertit la date entre la chaîne ISO `AAAA-MM-JJ` du message et `java.sql.Date`.

**DateAdapter.java**

```java
package dao;

import java.sql.Date;
import jakarta.xml.bind.annotation.adapters.XmlAdapter;

public class DateAdapter extends XmlAdapter<String, Date> {
    @Override
    public Date unmarshal(String value) {
        return value == null ? null : Date.valueOf(value);
    }

    @Override
    public String marshal(Date value) {
        return value == null ? null : value.toString();
    }
}
```

## 5. Ajouter le CRUD au service SOAP

Ajoutez ces méthodes **dans** la classe `ExempleJaxWs`, avec les imports indiqués au niveau du fichier. Elles complètent les deux opérations de la page 2. Chaque opération délègue son traitement au DAO.

```java
import dao.DaoImp;
import dao.Student;
import java.util.List;
```

```java
@WebMethod
public void addStudent(@WebParam(name = "student") Student student) {
    new DaoImp().addStudent(student);
}

@WebMethod
public List<Student> getAllStudent() {
    return new DaoImp().getAllStudent();
}

@WebMethod
public Student getStudentById(@WebParam(name = "id") int id) {
    return new DaoImp().getStudentById(id);
}

@WebMethod
public void updateStudent(@WebParam(name = "id") int id,
                          @WebParam(name = "student") Student student) {
    new DaoImp().updateStudent(id, student);
}

@WebMethod
public void deleteStudent(@WebParam(name = "id") int id) {
    new DaoImp().deleteStudent(id);
}
```

### Vérifier le contrat après publication

Republiez le WAR et rechargez `?wsdl` pour vérifier les noms des cinq opérations. Dans la version étudiée, le DAO SOAP retourne `null` si la recherche par identifiant ne trouve aucune ligne. Le client doit donc vérifier l’absence de résultat dans la réponse XML. Pour une erreur explicitement décrite par le contrat, exposez une faute SOAP dédiée.

Les opérations de modification retournent `void`. Leur réponse ne contient pas l’identifiant créé ni la ligne modifiée. Vérifiez l’effet de chaque appel par une lecture.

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

## 6. Construire une requête SOAP dans Bruno

Dans la collection SOAP, créez ou ouvrez une requête **POST** vers `http://localhost:8080/demosoap/demoWsSoap`. Sélectionnez **Body → XML**. Pour le binding SOAP 1.1 de l’exercice, renseignez les en-têtes ci-dessous.

```text
Content-Type: text/xml; charset=utf-8
SOAPAction: ""
```

### Appeler une opération avec un paramètre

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

Dans la réponse, recherchez `changeEuroToDhResponse`, puis l’élément `return`. Le résultat est numériquement égal à **1 105**. Le test de connexion le plus court consiste à réutiliser l’enveloppe avec `<ws:seeHello/>` dans le corps. La réponse attendue contient `Hi All!!`.

### Distinguer une erreur HTTP d’une erreur SOAP

Si Bruno ne se connecte pas ou si le serveur renvoie `404`, contrôlez l’URL et l’état du déploiement. Si le corps contient `Fault`, lisez son message et comparez l’opération, les noms des paramètres et leurs espaces de noms avec le WSDL. Une date invalide ou une erreur JDBC peut aussi faire échouer le traitement.

## 7. Tester le CRUD SOAP dans Bruno

L’URL et la méthode HTTP restent identiques pour les cinq requêtes. Le contenu de `Body` sélectionne l’opération. Dans la collection fournie, ouvrez les requêtes nommées `addStudent`, `getAllStudent`, `getStudentById`, `updateStudent` et `deleteStudent`.

### Créer un étudiant

```xml
<env:Envelope xmlns:env="http://schemas.xmlsoap.org/soap/envelope/"
              xmlns:ws="http://soapdemo/">
  <env:Body>
    <ws:addStudent>
      <student>
        <firstNameStudent>Yasmine</firstNameStudent>
        <lastNameStudent>Martin</lastNameStudent>
        <dateBirthStudent>2000-01-15</dateBirthStudent>
      </student>
    </ws:addStudent>
  </env:Body>
</env:Envelope>
```

### Enchaîner les appels et contrôler les résultats

| Ordre | Élément d’opération dans `Body` | Contrôle attendu |
| --- | --- | --- |
| 1 | `addStudent` avec `student` | Réponse sans `Fault` |
| 2 | `getAllStudent`, sans paramètre | Retrouver l’étudiant et relever son `idStudent` |
| 3 | `getStudentById` avec `id` | Retrouver l’étudiant correspondant |
| 4 | `updateStudent` avec `id` et `student` | Relire l’étudiant et vérifier les champs modifiés |
| 5 | `deleteStudent` avec `id` | Relire la liste et vérifier que l’identifiant n’y figure plus |

Pour une recherche, placez par exemple `<id>1</id>` à l’intérieur de `<ws:getStudentById>`. Pour modifier, utilisez `<ws:updateStudent>` avec `id` puis `student` comme éléments enfants. Remplacez les identifiants de la collection par celui de l’étudiant créé pour votre test.