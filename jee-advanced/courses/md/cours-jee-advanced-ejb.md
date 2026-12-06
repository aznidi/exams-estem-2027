# JEE avancé · Travaux pratiques et questions de cours

## TP 1 · Créer le projet et configurer Maven

**Étapes 0 à 2 : Créer un projet Jakarta EE Maven au format WAR dans IntelliJ IDEA.**

**Réponse :** Utiliser un JDK 17 ou plus récent et un serveur WildFly compatible Jakarta EE 10. Dans IntelliJ IDEA, choisir **New Project → Maven Archetype**, puis `org.apache.maven.archetypes:maven-archetype-webapp` en version `1.4`, avec `ma.ecole` comme groupId et `gestion-ecole` comme artifactId. Créer `src/main/java` sous `src/main`.

Supprimer le `web.xml` ancien généré par l’archetype pour ce TP basé sur les annotations, puis recharger Maven après avoir modifié le `pom.xml`.

**pom.xml**

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>ma.ecole</groupId>
  <artifactId>gestion-ecole</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>war</packaging>

  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <dependency>
      <groupId>jakarta.platform</groupId>
      <artifactId>jakarta.jakartaee-api</artifactId>
      <version>10.0.0</version>
      <scope>provided</scope>
    </dependency>
  </dependencies>

  <build>
    <finalName>gestion-ecole</finalName>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.11.0</version>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-war-plugin</artifactId>
        <version>3.4.0</version>
      </plugin>
    </plugins>
  </build>
</project>
```

## TP 1 · Écrire la servlet Bonjour

**Étape 3 : Écrire la servlet /bonjour qui lit le paramètre nom.**

**Réponse :** Créer `BonjourServlet.java` dans `src/main/java/ma/ecole/web`. Sans nom, la réponse affiche « Bonjour, inconnu ». `doPost` permet aussi de traiter le formulaire de la question 4.

```java
package ma.ecole.web;

import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;

@WebServlet("/bonjour")
public class BonjourServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws IOException {
        String nom = req.getParameter("nom");
        if (nom == null || nom.isBlank()) {
            nom = "inconnu";
        }

        resp.setContentType("text/html;charset=UTF-8");
        try (PrintWriter out = resp.getWriter()) {
            out.println("<!DOCTYPE html>");
            out.println("<html><head><title>Bonjour</title></head><body>");
            out.println("<h1>Bonjour, " + echapper(nom) + "</h1>");
            out.println("</body></html>");
        }
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws IOException {
        req.setCharacterEncoding("UTF-8");
        doGet(req, resp);
    }

    private String echapper(String texte) {
        return texte.replace("&", "&amp;").replace("<", "&lt;")
                    .replace(">", "&gt;");
    }
}
```

## TP 1 · Déployer, tester et répondre aux questions

**Étapes 4 à 6 : Construire le WAR, le déployer sur WildFly et relever le context root.**

**Réponse :** Dans la fenêtre Maven, lancer `clean` puis `package`. Après `BUILD SUCCESS`, récupérer `target/gestion-ecole.war`. Depuis le terminal d’IntelliJ, adapter le chemin de WildFly et lancer le serveur. Effectuer la copie dans un deuxième terminal.

```text
C:\wildfly\bin\standalone.bat
copy target\gestion-ecole.war C:\wildfly\standalone\deployments\
```

Le marqueur `gestion-ecole.war.deployed` indique que le déploiement a réussi. Un fichier `.failed` signale une erreur à consulter avec les journaux. Le context root attendu est `/gestion-ecole`.

| Requête | Résultat attendu |
| --- | --- |
| `GET /gestion-ecole/bonjour?nom=Amal` | Bonjour, Amal |
| `GET /gestion-ecole/bonjour` | Bonjour, inconnu |
| `POST /gestion-ecole/bonjour` avec `nom=Amal` | Bonjour, Amal |

**Q1 : Que se passe-t-il si l’on retire `<scope>provided</scope>` ? Comparez la taille du WAR.**

**Réponse :** Maven utilise le scope `compile` par défaut et embarque la dépendance et ses dépendances de compilation dans `WEB-INF/lib`. Le WAR grossit et ces bibliothèques peuvent dupliquer celles de WildFly. Comparer les tailles après deux constructions avec `clean package`.

**Q2 : Renommez `<finalName>` en `ecole`. Quelle est la nouvelle URL de la servlet ?**

**Réponse :** Après déploiement de `ecole.war`, l’URL par défaut est `http://localhost:8080/ecole/bonjour?nom=Amal`.

**Q3 : Quelle différence y a-t-il entre un serveur d’applications (WildFly) et un conteneur Web (Tomcat) ?**

**Réponse :** Tomcat fournit le conteneur Web pour les servlets et les JSP. WildFly fournit aussi les services de la plateforme Jakarta EE, dont un conteneur EJB et la gestion des transactions.

**Q4 : Ajoutez une méthode doPost et un formulaire HTML dans index.jsp qui envoie le nom en POST.**

**Réponse :** La méthode `doPost` de `BonjourServlet` fixe l’encodage et réutilise le traitement de `doGet`. Créer `src/main/webapp/index.jsp` avec le formulaire suivant.

```html
<form method="post" action="bonjour">
    <label>Nom <input type="text" name="nom"></label>
    <button type="submit">Envoyer</button>
</form>
```

## TP 2 · Compter les visites avec une servlet

**Étapes 1 et 2 : Écrire la servlet /compteur avec un compteur de session et un compteur d’application.**

**Réponse :** Reprendre le projet du TP 1. La session conserve les visites du navigateur. Le contexte d’application conserve le total commun. La servlet transmet la requête à la JSP avec `forward`.

**CompteurServlet.java**

```java
package ma.ecole.web;

import jakarta.servlet.ServletContext;
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import java.io.IOException;

@WebServlet("/compteur")
public class CompteurServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws IOException, ServletException {
        HttpSession session = req.getSession();
        synchronized (session) {
            Integer visites = (Integer) session.getAttribute("visitesSession");
            visites = visites == null ? 1 : visites + 1;
            session.setAttribute("visitesSession", visites);
        }

        ServletContext application = getServletContext();
        synchronized (application) {
            Integer total = (Integer) application.getAttribute("visitesTotal");
            total = total == null ? 1 : total + 1;
            application.setAttribute("visitesTotal", total);
        }

        req.getRequestDispatcher("/WEB-INF/compteur.jsp").forward(req, resp);
    }
}
```

Chaque bloc `synchronized` protège une opération de lecture, incrément et écriture contre des requêtes concurrentes dans le même contexte.

## TP 2 · Afficher les compteurs et journaliser les requêtes

**Étape 3 : Afficher les deux compteurs dans une JSP sous WEB-INF avec EL.**

**Réponse :** `src/main/webapp/WEB-INF/compteur.jsp`

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head><title>Compteur de visites</title></head>
<body>
    <h1>Compteur de visites</h1>
    <p>Vos visites : ${sessionScope.visitesSession}</p>
    <p>Total des visites : ${applicationScope.visitesTotal}</p>
    <p>Identifiant de session : ${pageContext.session.id}</p>
</body>
</html>
```

**Étape 4 : Écrire un filtre LogFilter sur /* qui affiche la méthode HTTP, l’URI et la durée.**

**Réponse :** `src/main/java/ma/ecole/web/LogFilter.java`

```java
package ma.ecole.web;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebFilter;
import jakarta.servlet.http.HttpFilter;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebFilter("/*")
public class LogFilter extends HttpFilter {
    @Override
    protected void doFilter(HttpServletRequest req, HttpServletResponse resp,
                            FilterChain chain)
            throws IOException, ServletException {
        String methode = req.getMethod();
        String uri = req.getRequestURI();
        long debut = System.nanoTime();
        try {
            chain.doFilter(req, resp);
        } finally {
            long duree = (System.nanoTime() - debut) / 1_000_000;
            System.out.println("[LogFilter] " + methode + " " + uri
                    + " - " + duree + " ms");
        }
    }
}
```

Le filtre relève l’URI avant le passage dans la chaîne pour journaliser la requête d’origine.

## TP 2 · Tester les portées request, session et application

**Étape 5 : Tester le compteur dans deux navigateurs et expliquer les résultats.**

**Réponse :** Reconstruire, redéployer et ouvrir `http://localhost:8080/gestion-ecole/compteur`. À partir d’un déploiement neuf, effectuer trois visites dans le navigateur A, puis deux visites dans le navigateur B. Les deux navigateurs utilisent des sessions différentes.

| Dernière requête | Visites de la session | Total de l’application |
| --- | --- | --- |
| Troisième visite dans A | 3 | 3 |
| Deuxième visite dans B | 2 | 5 |

Le cookie `JSESSIONID` identifie la session côté serveur. Le compteur de l’application est partagé par les deux navigateurs. La console contient une ligne du type `[LogFilter] GET /gestion-ecole/compteur - 2 ms`.

| Portée | Objet Java | Accès dans la JSP | Durée de vie |
| --- | --- | --- | --- |
| Requête | `HttpServletRequest` | `requestScope` | Une requête, y compris son `forward` |
| Session | `HttpSession` | `sessionScope` | Jusqu’à expiration ou invalidation |
| Application | `ServletContext` | `applicationScope` | Durée du déploiement de l’application |

**Question : Pourquoi accéder à la JSP par la servlet ?**

**Réponse :** Une ressource dans `WEB-INF` est inaccessible directement au navigateur. La servlet traite la requête et transmet l’affichage à la JSP avec `RequestDispatcher.forward`.

## TP 3 · Exercice 1 · Bean sans état

**Question : Appeler plusieurs fois addition(a, b) du CalculService et observer les résultats.**

**Réponse :** Créer `CalculService.java` dans `ma.ensa.ejb` et `Exo1_Stateless.java` dans `ma.ensa.ejb.demo`. Le projet Maven du TP 1 peut accueillir ces classes ou servir de modèle à un projet séparé.

**CalculService.java**

```java
package ma.ensa.ejb;

import jakarta.ejb.Stateless;

@Stateless
public class CalculService {
    public int addition(int a, int b) {
        return a + b;
    }
}
```

**Exo1_Stateless.java**

```java
package ma.ensa.ejb.demo;

import ma.ensa.ejb.CalculService;

public class Exo1_Stateless {
    public static void main(String[] args) {
        CalculService calcul = new CalculService();
        System.out.println(calcul.addition(2, 3));
        System.out.println(calcul.addition(10, 7));
        System.out.println(calcul.addition(-4, 4));
    }
}
```

**Résultat :** Le programme affiche `5`, `17` et `0`.

**Question : Pourquoi addition(2, 3) donne-t-il toujours 5, quel que soit l’appel précédent ?**

**Réponse :** Le résultat dépend uniquement des paramètres de l’appel. Avec un EJB `@Stateless` déployé, le conteneur peut réutiliser ses instances pour différents clients.

## TP 3 · Exercice 2 · Bean avec état

**Question : Créer deux paniers, ajouter des articles à chacun, puis afficher leur contenu.**

**Réponse :** Chaque instance de `PanierBean` possède sa propre liste d’articles.

**PanierBean.java**

```java
package ma.ensa.ejb;

import jakarta.ejb.Stateful;
import java.util.ArrayList;
import java.util.List;

@Stateful
public class PanierBean {
    private final List<String> articles = new ArrayList<>();

    public void ajouter(String article) {
        articles.add(article);
    }

    public List<String> lister() {
        return List.copyOf(articles);
    }
}
```

**Exo2_Stateful.java**

```java
package ma.ensa.ejb.demo;

import ma.ensa.ejb.PanierBean;

public class Exo2_Stateful {
    public static void main(String[] args) {
        PanierBean clientA = new PanierBean();
        clientA.ajouter("Clavier");
        clientA.ajouter("Souris");

        PanierBean clientB = new PanierBean();
        clientB.ajouter("Ecran");

        System.out.println("Panier A : " + clientA.lister());
        System.out.println("Panier B : " + clientB.lister());
    }
}
```

**Résultat :** Le panier A contient `[Clavier, Souris]`. Le panier B contient `[Ecran]`.

**Question : Pourquoi le client A ne voit-il pas l’article du client B ?**

**Réponse :** Le programme crée deux objets, chacun avec sa propre liste. Dans le conteneur EJB, deux références `@Stateful` créées indépendamment permettent deux conversations distinctes.

## TP 3 · Exercice 3 · Bean singleton

**Question : Simuler trois visites avec un seul CompteurVisites et relever les résultats.**

**Réponse :** Les trois appels modifient le même compteur.

**CompteurVisites.java**

```java
package ma.ensa.ejb;

import jakarta.ejb.Singleton;
import jakarta.ejb.Startup;

@Singleton
@Startup
public class CompteurVisites {
    private int total;

    public int visiter() {
        return ++total;
    }

    public int getTotal() {
        return total;
    }
}
```

**Exo3_Singleton.java**

```java
package ma.ensa.ejb.demo;

import ma.ensa.ejb.CompteurVisites;

public class Exo3_Singleton {
    public static void main(String[] args) {
        CompteurVisites compteur = new CompteurVisites();
        System.out.println(compteur.visiter());
        System.out.println(compteur.visiter());
        System.out.println(compteur.visiter());
        System.out.println("Total : " + compteur.getTotal());
    }
}
```

**Résultat :** Le programme affiche `1`, `2`, `3`, puis `Total : 3`.

**Question : Pourquoi le total augmente-t-il au lieu de repartir de 1 ?**

**Réponse :** Les appels utilisent le même objet. Un singleton EJB déployé partage son instance entre les clients de la même application dans une JVM.

**Question : Qu’observe-t-on en exécutant les trois main dans IntelliJ ?**

**Réponse :** `new` crée des objets Java ordinaires. Pour observer l’injection, la création du singleton et la gestion des appels par le conteneur, déployer le WAR et utiliser des références EJB gérées.

## Exemple complémentaire · Injecter un EJB dans une servlet

**Question : Écrire une servlet qui affiche « Bonjour, Amal Benali » en passant par un bean `@Stateless` injecté avec `@EJB`.**

**Réponse :** La servlet lit `nom` et `prenom`, puis le service construit le message. Déployer les deux classes dans le même WAR.

**BonjourService.java**

```java
package ma.ecole.web.services;

import jakarta.ejb.Stateless;

@Stateless
public class BonjourService {
    public String direBonjour(String nom, String prenom) {
        if (nom == null || prenom == null || nom.isBlank() || prenom.isBlank()) {
            return "Veuillez renseigner le nom et le prénom.";
        }
        return "Bonjour, " + prenom.strip() + " " + nom.strip();
    }
}
```

**BonjourEjbServlet.java**

```java
package ma.ecole.web;

import jakarta.ejb.EJB;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import ma.ecole.web.services.BonjourService;
import java.io.IOException;

@WebServlet("/bonjour-ejb")
public class BonjourEjbServlet extends HttpServlet {
    @EJB
    private BonjourService service;

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws IOException {
        String nom = req.getParameter("nom");
        String prenom = req.getParameter("prenom");
        resp.setContentType("text/plain;charset=UTF-8");
        resp.getWriter().println(service.direBonjour(nom, prenom));
    }
}
```

**Résultat attendu :** `GET /gestion-ecole/bonjour-ejb?nom=Benali&prenom=Amal` affiche « Bonjour, Amal Benali ».

## Exemple complémentaire · Planifier une tâche avec @Schedule

**Question : Écrire un bean qui journalise un message au début de chaque minute.**

**Réponse :** Le conteneur crée automatiquement un timer pour la méthode annotée et l’appelle à chaque échéance.

**TachePlanifiee.java**

```java
package ma.ecole.ejb;

import jakarta.ejb.Schedule;
import jakarta.ejb.Stateless;

@Stateless
public class TachePlanifiee {
    @Schedule(hour = "*", minute = "*", second = "0", persistent = false)
    public void verifier() {
        System.out.println("Vérification effectuée.");
    }
}
```

**Question : Comment exécuter la méthode chaque jour à 8 h 30 ?**

**Réponse :** Déclarer les valeurs de l’heure, de la minute et de la seconde. Le fuseau peut être fixé explicitement.

```java
@Schedule(hour = "8", minute = "30", second = "0",
          timezone = "Africa/Casablanca", persistent = false)
```

## Exemples complémentaires · Choisir un type de bean

**Q1 : Écrire un service qui convertit une température sans mémoriser la valeur précédente.**

**Réponse :** `TemperatureService.java`

```java
package ma.ecole.ejb;

import jakarta.ejb.Stateless;

@Stateless
public class TemperatureService {
    public double versFahrenheit(double celsius) {
        return celsius * 9.0 / 5.0 + 32.0;
    }
}
```

**Q2 : Écrire un bean qui mémorise le nom entre deux étapes d’une inscription.**

**Réponse :** `InscriptionService.java`

```java
package ma.ecole.ejb;

import jakarta.ejb.Stateful;

@Stateful
public class InscriptionService {
    private String nom;

    public void renseignerNom(String nom) {
        this.nom = nom;
    }

    public String lireNom() {
        return nom;
    }
}
```

**Q3 : Écrire un bean qui partage un réglage entre plusieurs clients.**

**Réponse :** `ConfigurationService.java`

```java
package ma.ecole.ejb;

import jakarta.ejb.Singleton;

@Singleton
public class ConfigurationService {
    private int limite = 20;

    public int lireLimite() {
        return limite;
    }

    public void modifierLimite(int limite) {
        this.limite = limite;
    }
}
```

## Questions de cours · Architecture Jakarta EE et déploiement

**Q1 : Quelles sont les trois couches d’une application Jakarta EE ?**

**Réponse :** La couche présentation reçoit les requêtes HTTP et produit la réponse, par exemple avec une servlet et une JSP. La couche métier applique les règles de l’application. La couche données gère l’accès à la base, par exemple avec un DAO et JDBC ou avec JPA.

**Q2 : Qu’est-ce qu’une architecture n-tiers ?**

**Réponse :** Elle répartit les responsabilités entre plusieurs niveaux, qui peuvent être déployés séparément et communiquer par des interfaces. Une couche désigne une séparation logique du code. Un tier désigne un niveau distinct dans l’architecture.

**Q3 : Quelle différence entre JAR et WAR ?**

**Réponse :** Un JAR regroupe des classes et des ressources Java. Un WAR contient une application Web avec ses classes, ses bibliothèques et ses ressources. Dans ce TP, WildFly déploie le WAR.

**Q4 : Quel est le rôle de Maven et quelles sont les phases à retenir ?**

**Réponse :** Maven résout les dépendances et construit le projet décrit par `pom.xml`. Les principales phases sont `validate`, `compile`, `test`, `package`, `verify`, `install` et `deploy`. `package` construit le WAR. `install` publie l’artefact dans le dépôt Maven local et `deploy` le publie dans un dépôt distant.

**Q5 : À quoi servent le scope provided et le context root ?**

**Réponse :** `provided` rend l’API disponible pour compiler. Le serveur la fournit à l’exécution. Le context root identifie l’application dans l’URL. Par défaut, le nom du WAR donne le context root, sauf configuration explicite.

**Q6 : Qu’est-ce qu’un descripteur de déploiement ?**

**Réponse :** C’est un fichier XML de configuration lu au déploiement. Dans une application Web, `WEB-INF/web.xml` peut déclarer les servlets, les filtres et leurs associations d’URL. Les annotations peuvent déclarer ces éléments dans les classes.

## Questions de cours · Servlets, JSP et accès aux données

**Q1 : Quel est le rôle d’une servlet et d’une JSP ?**

**Réponse :** La servlet reçoit la requête HTTP, traite les paramètres et prépare la réponse. La JSP présente les données et peut les lire avec EL. Dans le TP 2, la servlet réalise le traitement et transmet la requête à la JSP.

**Q2 : Quelle différence entre doGet et doPost ?**

**Réponse :** `doGet` traite une requête GET, généralement utilisée pour consulter une ressource. `doPost` traite une requête POST, qui peut envoyer un corps de formulaire. `getParameter` lit un paramètre de l’URL ou d’un formulaire encodé.

**Q3 : Quelle différence entre forward et sendRedirect ?**

**Réponse :** `forward` transmet la même requête à une autre ressource côté serveur. `sendRedirect` renvoie une redirection au navigateur, qui envoie une nouvelle requête.

**Q4 : Où conserver une donnée de requête, de session ou d’application ?**

**Réponse :** `HttpServletRequest` garde une donnée pendant la requête. `HttpSession` la conserve entre les requêtes qui appartiennent à la même session. `ServletContext` la rend accessible dans toute l’application déployée.

**Q5 : Quel est le rôle d’un filtre ?**

**Réponse :** Un filtre intervient autour du traitement d’une requête. Il peut effectuer une action avant et après `chain.doFilter`. Le filtre du TP journalise la méthode HTTP, l’URI et la durée.

**Q6 : Que désignent POJO, JavaBean et JSF ?**

**Réponse :** Un POJO est une classe Java ordinaire. Un JavaBean suit des conventions de propriétés et d’accesseurs, par exemple `getNom` et `setNom`. JSF, appelé Jakarta Faces, est un framework d’interface Web côté serveur à base de composants.

**Q7 : Quelle différence entre JDBC, JPA et Hibernate ?**

**Réponse :** JDBC permet de se connecter à une base relationnelle et d’exécuter des requêtes SQL. JPA définit une API de persistance pour mapper les objets Java à des tables. Hibernate est une implémentation de JPA.

**Q8 : Que désigne JWT ?**

**Réponse :** JWT est un format de jeton contenant des informations appelées *claims*. Une signature permet de vérifier l’intégrité et l’authenticité de son contenu avec la clé attendue.

## Questions de cours · EJB, injection et temporisation

**Q1 : Qu’est-ce qu’un EJB ?**

**Réponse :** Un EJB est un composant Java qui s’exécute côté serveur et dont le conteneur gère le cycle de vie. Il peut bénéficier de services tels que l’injection, les transactions, la sécurité et la concurrence.

**Q2 : Quelle différence entre Stateless, Stateful et Singleton ?**

**Réponse :** `@Stateless` ne conserve pas d’état conversationnel par client. `@Stateful` conserve un état par conversation sur la même référence EJB. `@Singleton` partage une instance entre les clients d’une application dans une JVM.

**Q3 : Quand utiliser @Remove et @Startup ?**

**Réponse :** `@Remove` termine une conversation stateful lorsque la méthode s’achève normalement. `@Startup` demande l’initialisation d’un singleton pendant le démarrage de l’application.

**Q4 : Que garantit le verrou d’un singleton ?**

**Réponse :** Avec la concurrence gérée par le conteneur, le verrou par défaut est `WRITE`, qui donne un accès exclusif. `@Lock(LockType.READ)` permet de servir plusieurs appels de lecture simultanément lorsqu’aucune écriture ne détient le verrou.

**Q5 : À quoi servent @EJB et JNDI ?**

**Réponse :** `@EJB` injecte une référence vers un bean géré. JNDI est un service de nommage qui permet de rechercher une ressource, par exemple un EJB ou une source de données, à partir de son nom.

**Q6 : Quelle différence entre instancier un bean avec new et appeler un EJB injecté ?**

**Réponse :** `new` crée un objet Java et exécute sa logique ordinaire. Une référence injectée permet au conteneur d’intervenir lors de l’appel, notamment pour la gestion du cycle de vie et des transactions.

**Q7 : À quoi servent @Schedule et persistent ?**

**Réponse :** `@Schedule` déclare un timer automatique. Pour les beans de session, il s’utilise sur un stateless ou un singleton. Un timer est persistant par défaut. Avec `persistent = false`, il est recréé au démarrage et ne rejoue pas les échéances manquées pendant l’arrêt.