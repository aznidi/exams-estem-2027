# SOAP · Examens corrigés et questions de cours

## Examens · Questions JAX-WS corrigées

### Examen 2024–2025

**Q2 : Donner les acronymes suivants : WSDL, UDDI et SOAP.**

**Réponse :** WSDL signifie *Web Services Description Language*. UDDI signifie *Universal Description, Discovery and Integration*. SOAP signifie *Simple Object Access Protocol*.

**Q3 : Comparer un Web Service JAX-RS et un Web Service JAX-WS.**

**Réponse :** JAX-RS expose des ressources avec des URI et des méthodes HTTP. Il peut renvoyer du JSON, du XML ou du texte. JAX-WS expose des opérations SOAP dans un WSDL. Les échanges se font avec des enveloppes XML.

**Q4 : Donner la démarche de développement, de déploiement et de consommation d’un Web Service JAX-WS.**

**Réponse :** Développer et tester le DAO et la couche métier. Écrire la classe du service avec `@WebService` et `@WebMethod`, puis générer les artefacts serveur avec `wsgen` selon la démarche du cours. Déployer le service et tester une requête XML. Récupérer le WSDL, générer les stubs du client avec `wsimport`, puis appeler les opérations via le port généré.

### Examen 2025–2026 · Version 2

**Q2 : Décrire les concepts suivants : WSDL, UDDI et SOAP.**

**Réponse :** SOAP est le protocole d’échange de messages XML. WSDL est la description XML du contrat, des opérations, des types et de l’adresse du service. UDDI définit un annuaire permettant la publication et la recherche de services.

La version 2 reprend aussi la comparaison JAX-RS/JAX-WS et la démarche JAX-WS. Le corrigé REST contient les autres questions des trois sujets. L’exercice pratique des scans est REST. La version SOAP ci-dessous provient du document autorisé.

## BanqueService SOAP · Opérations du document autorisé

**Question : Écrire la version SOAP de BanqueService avec le DAO fourni.**

**Réponse :** Déclarer les opérations `accueil`, `getCompteByID`, `getAllCompte` et `afficherComptesHTML`. Le tableau HTML est une chaîne contenue dans la réponse SOAP XML.

```java
package demosoap.ws;

import demosoap.dao.Compte;
import demosoap.dao.DaoImpl;
import jakarta.jws.WebMethod;
import jakarta.jws.WebParam;
import jakarta.jws.WebService;
import java.util.List;

@WebService
public class BanqueService {
    private final DaoImpl dao = new DaoImpl();

    @WebMethod
    public String accueil(@WebParam(name = "nom") String nom) {
        return "Bonjour le client : " + nom;
    }

    @WebMethod
    public Compte getCompteByID(@WebParam(name = "num") int num) {
        return dao.getCompteByID(num);
    }

    @WebMethod
    public List<Compte> getAllCompte() {
        return dao.getAllCompte();
    }

    @WebMethod
    public String afficherComptesHTML() {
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

## BanqueService SOAP · Déployer avec Metro et tester

**Question : Écrire web.xml et sun-jaxws.xml pour publier le service SOAP.**

**Réponse :** Placer les deux descripteurs dans `WEB-INF` et inclure le runtime Metro dans le WAR pour le déploiement sur Tomcat. Le nom de la classe dans `sun-jaxws.xml` et les deux chemins doivent correspondre au service.

**WEB-INF/web.xml**

```xml
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee" version="5.0">
    <listener>
        <listener-class>com.sun.xml.ws.transport.http.servlet.WSServletContextListener</listener-class>
    </listener>
    <servlet>
        <servlet-name>BanqueSoap</servlet-name>
        <servlet-class>com.sun.xml.ws.transport.http.servlet.WSServlet</servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>BanqueSoap</servlet-name>
        <url-pattern>/banqueSoap</url-pattern>
    </servlet-mapping>
</web-app>
```

**WEB-INF/sun-jaxws.xml**

```xml
<endpoints xmlns="http://java.sun.com/xml/ns/jax-ws/ri/runtime"
           version="2.0">
    <endpoint name="BanqueSoap"
              implementation="demosoap.ws.BanqueService"
              url-pattern="/banqueSoap" />
</endpoints>
```

**Question : Comment vérifier la recherche d’un compte ?**

**Réponse :** Ouvrir `/banqueSoap?wsdl` sous le contexte du WAR pour relever l’adresse, l’espace de noms et le binding. Envoyer ensuite un POST à `/banqueSoap`. Avec le package et le binding SOAP 1.1 de cet exemple, le corps est le suivant, avec `Content-Type: text/xml; charset=utf-8` et `SOAPAction: ""` si l’action du WSDL est vide.

```xml
<env:Envelope xmlns:env="http://schemas.xmlsoap.org/soap/envelope/"
              xmlns:ws="http://ws.demosoap/">
  <env:Body>
    <ws:getCompteByID><num>1</num></ws:getCompteByID>
  </env:Body>
</env:Envelope>
```

## TP du cours · EtudiantService, couche métier et endpoint

**Étapes 1 à 3 : Reprendre le DAO JDBC et la couche métier, puis écrire EtudiantService.**

**Réponse :** Le DAO lit les étudiants et leurs notes. La couche métier fournit la liste et calcule la moyenne d’un étudiant à partir de son code. Le service délègue à cette couche. Dans la capture du cours, l’opération WSDL `ToutsEtudiant` correspond à la méthode Java `getAllEtudiant`.

```java
package ws;

import dao.Etudiant;
import metier.MetierImpl;
import jakarta.jws.*;
import java.util.List;

@WebService(serviceName = "EtudiantServiceSoap", portName = "EtudiantPort",
            targetNamespace = "http://ws/")
public class EtudiantService {
    private final MetierImpl metier = new MetierImpl();

    @WebMethod(operationName = "ToutsEtudiant")
    public List<Etudiant> getAllEtudiant() {
        return metier.getAllEtudiant();
    }

    @WebMethod
    public double getAverage(@WebParam(name = "codeEtudiant") int code) {
        return metier.calculMoyenneEtudiant(code);
    }
}
```

Les imports du modèle et de `MetierImpl` se règlent selon les packages du TP JDBC. Les noms du service et du port sont fixés dans cet exemple pour repérer les classes générées côté client.

**Étapes 4 et 5 : Générer les artefacts serveur et démarrer le serveur Java.**

**Réponse :** Avec les outils Metro, `wsgen -cp bin -s src -wsdl ws.EtudiantService` part de la classe compilée pour produire les artefacts serveur et le WSDL. Dans un projet Java autonome, publier l’endpoint avec un `main` et le runtime Metro.

```java
package ws;

import jakarta.xml.ws.Endpoint;

public class Serveur {
    public static void main(String[] args) {
        Endpoint.publish("http://localhost:8085/etudiants", new EtudiantService());
    }
}
```

## TP du cours · Tester le message et générer le client

**Étapes 6 à 9 : Tester le service en XML, récupérer le WSDL et générer le client Java.**

**Réponse :** Dans Bruno, envoyer un POST XML à `http://localhost:8085/etudiants` avec `Content-Type: text/xml; charset=utf-8`. L’appel suivant présente la structure de la requête. Il faut utiliser un code connu du DAO.

```xml
<env:Envelope xmlns:env="http://schemas.xmlsoap.org/soap/envelope/"
              xmlns:ws="http://ws/">
  <env:Body>
    <ws:getAverage><codeEtudiant>5</codeEtudiant></ws:getAverage>
  </env:Body>
</env:Envelope>
```

Ouvrir `http://localhost:8085/etudiants?wsdl` et conserver aussi les XSD référencés si l’on enregistre le contrat localement. Avec les outils Metro, utiliser `wsimport` à partir du WSDL.

```text
wsimport -keep -p client http://localhost:8085/etudiants?wsdl
```

Instancier la classe de service générée, récupérer le port, puis invoquer les deux opérations. Utiliser les noms produits par `wsimport` à partir du contrat effectif.

```java
import client.EtudiantServiceSoap;

public class ClientNotes {
    public static void main(String[] args) {
        var port = new EtudiantServiceSoap().getEtudiantPort();
        System.out.println(port.getAverage(5));
        System.out.println(port.toutsEtudiant());
    }
}
```

Avec les JDK récents, `wsgen` et `wsimport` sont fournis par l’outillage Metro. Pour le déploiement Tomcat du cours, empaqueter le service dans un WAR et déclarer son endpoint dans les deux descripteurs, comme dans l’exercice BanqueService.

## Atelier SOAP · Déployer le service du projet Eclipse

**Question : Comment publier le service de démonstration avec Metro et Tomcat ?**

**Réponse :** Le projet Maven est un WAR. Il déclare `com.sun.xml.ws:jaxws-rt:4.0.0` et le pilote JDBC MySQL. Reprendre les deux descripteurs du corrigé BanqueService en configurant `soapdemo.ExempleJaxWs` comme classe d’implémentation, `Demo1WsSoap` comme nom et `/demoWsSoap` comme chemin dans les deux fichiers. Publier le module sous le contexte `/demosoap` dans Eclipse.

**ExempleJaxWs.java · opérations de démonstration**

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

**Question : Comment confirmer le déploiement ?**

**Réponse :** Ouvrir `http://localhost:8080/demosoap/demoWsSoap?wsdl`. Le contrat doit afficher les opérations exposées. Si le WSDL est introuvable, vérifier le contexte, la publication du module et les deux chemins déclarés sous `WEB-INF`.

## Atelier SOAP · Opérations du projet Eclipse

**Question : Comment conserver les opérations de l’atelier Student ?**

**Réponse :** Dans `soapdemo.ExempleJaxWs`, ajouter les méthodes ci-dessous avec les imports du DAO, du modèle et de `List`. Les opérations `seeHello` et `changeEuroToDh` restent exposées par le même endpoint.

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

Dans le projet, `DateAdapter` et `@XmlJavaTypeAdapter` convertissent `java.sql.Date` en chaîne `AAAA-MM-JJ` pour XML. Le DAO utilise la base MySQL locale `webservice`. Après une écriture, relire les données pour confirmer son effet.

## Atelier SOAP · Tester avec Bruno

**Question : Quelle adresse et quels en-têtes utilise la collection du projet ?**

**Réponse :** Les requêtes SOAP utilisent `POST http://localhost:8080/demosoap/demoWsSoap`. Le WSDL se lit en GET sur la même adresse suivie de `?wsdl`.

```text
Content-Type: text/xml; charset=utf-8
SOAPAction: ""
```

**Question : Quel corps envoie la requête changeEuroToDh ?**

**Réponse :** Le nom `Montant` correspond à `@WebParam`. Pour une valeur de 100, le résultat de démonstration est 1 105. Pour vérifier le service sans paramètre, utiliser `<ws:seeHello/>` dans le corps de l’enveloppe.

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

## Atelier SOAP · Requêtes CRUD de la collection

**Question : Quel corps XML utiliser pour ajouter un étudiant ?**

**Réponse :** Envoyer `addStudent` avec les mêmes URL et en-têtes que l’appel de conversion.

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

**Question : Comment vérifier les autres opérations dans Bruno ?**

**Réponse :** Appeler `getAllStudent` pour relever l’identifiant créé. Passer `id` à `getStudentById` pour relire cet étudiant, à `deleteStudent` pour le supprimer, ou passer `id` et `student` à `updateStudent` pour le modifier. Après une écriture, vérifier le résultat par une nouvelle lecture.

## Questions de cours · SOAP, contrat et messages

**Q1 : Que contient une enveloppe SOAP ?**

**Réponse :** `Envelope` est la racine. `Header` porte éventuellement des informations de traitement. `Body` contient l’appel ou la réponse. `Fault`, sous `Body`, décrit une erreur SOAP.

**Q2 : Quelles parties du WSDL faut-il lire ?**

**Réponse :** En WSDL 1.1, `types` décrit les données, souvent avec un XSD. `message` décrit les messages, `portType` regroupe les opérations et `binding` précise le protocole et le format. `service` et `port` permettent d’identifier le point d’accès.

**Q3 : Quelle différence entre WSDL, XSD et UDDI ?**

**Réponse :** WSDL décrit le service, XSD définit la structure et les types des données XML et UDDI sert d’annuaire de découverte.

**Q4 : Quelles sont les étapes du cycle de vie dans le modèle du cours ?**

**Réponse :** Le fournisseur déploie le service, publie sa description dans un annuaire, puis le client le découvre et l’invoque. Dans le TP, le client peut récupérer le WSDL directement avec `?wsdl`.

**Q5 : Quelle différence entre namespace et préfixe XML ?**

**Réponse :** Le namespace identifie le vocabulaire de l’élément. Le préfixe est un alias local associé à cet URI. L’opération et ses paramètres doivent correspondre aux noms et aux espaces de noms du contrat.

## Questions de cours · JAX-WS, outillage et clients

**Q1 : Quel est le rôle de @WebService, @WebMethod, @WebParam et @WebResult ?**

**Réponse :** `@WebService` déclare la classe du service. `@WebMethod` configure l’opération exposée. `@WebParam` nomme ou configure un paramètre XML. `@WebResult` configure le résultat XML.

**Q2 : Quelle différence entre wsgen et wsimport ?**

**Réponse :** `wsgen` travaille à partir de la classe serveur compilée et peut produire le WSDL. `wsimport` lit le WSDL et génère les classes Java de liaison, dont celles utilisées par le client pour accéder au port.

**Q3 : Quel est le rôle de Metro et de JAXB ?**

**Réponse :** Metro implémente JAX-WS et traite les requêtes SOAP. JAXB convertit les objets Java vers XML et reconstruit les objets à partir de XML. Par exemple, `String` correspond à `xsd:string`, `int` à `xsd:int` et `double` à `xsd:double`.

**Q4 : Comment un client Android consomme-t-il le SOAP dans le cours ?**

**Réponse :** Le cours utilise ksoap2 pour construire la requête, envoyer l’enveloppe SOAP et lire la réponse. Le client renseigne l’adresse, le namespace de l’opération, son nom et ses paramètres.

**Q5 : Comment chercher la cause d’un appel SOAP en échec ?**

**Réponse :** Vérifier le déploiement et l’adresse si la connexion échoue ou si le serveur renvoie `404`. Si une enveloppe contient `Fault`, lire son détail puis vérifier le nom de l’opération, les paramètres, les espaces de noms et l’action du binding.