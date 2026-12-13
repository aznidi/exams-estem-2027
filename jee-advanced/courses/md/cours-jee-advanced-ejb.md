# Jakarta EE avancé · EJB et servlets

## TP 1 · Créer et déployer le projet Web

**Q1 : Comment préparer le projet dans IntelliJ ?**

**Réponse :** Créer un projet Maven Web, ajouter les classes sous `src/main/java` et les JSP sous `src/main/webapp`. Si l’archétype a généré un ancien `web.xml` Servlet 2.3, retirer ce fichier pour utiliser les annotations du TP. Recharger Maven après avoir enregistré le `pom.xml`.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>ma.ecole</groupId>
  <artifactId>gestion-ecole</artifactId>
  <version>1.0</version>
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
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.11.0</version>
      </plugin>
      <plugin>
        <artifactId>maven-war-plugin</artifactId>
        <version>3.4.0</version>
        <configuration>
          <failOnMissingWebXml>false</failOnMissingWebXml>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

**Q2 : Comment construire et vérifier le déploiement ?**

**Réponse :** Dans la fenêtre Maven, exécuter `clean` puis `package`. Démarrer WildFly avec `bin\standalone.bat`, puis copier `target\gestion-ecole.war` dans `standalone\deployments`. Le fichier `.deployed` confirme le déploiement. En cas de `.failed`, lire le marqueur et les journaux.

## TP 1 · Corrigé de la servlet Bonjour

**Q3 : Comment afficher « Bonjour, Amal » en GET et en POST ?**

**Réponse :** La servlet lit `nom` avec `getParameter`. Le formulaire POST réutilise le même traitement après avoir fixé l’encodage de la requête.

```java
// BonjourServlet.java
package ma.ecole.web;

import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/bonjour")
public class BonjourServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws IOException {
        String nom = req.getParameter("nom");
        if (nom == null || nom.isBlank()) {
            nom = "inconnu";
        }
        String nomHtml = nom.replace("&", "&amp;")
                .replace("<", "&lt;").replace(">", "&gt;");
        resp.setContentType("text/html;charset=UTF-8");
        resp.getWriter().println("<h1>Bonjour, " + nomHtml + "</h1>");
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws IOException {
        req.setCharacterEncoding("UTF-8");
        doGet(req, resp);
    }
}
```

```jsp
<%-- src/main/webapp/index.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" %>
<form method="post" action="${pageContext.request.contextPath}/bonjour">
    <label>Nom <input name="nom"></label>
    <button type="submit">Envoyer</button>
</form>
```

**Résultat :** `/gestion-ecole/bonjour?nom=Amal` affiche « Bonjour, Amal ». Sans paramètre, la réponse est « Bonjour, inconnu ». Avec un WAR nommé `ecole.war`, le chemin devient par défaut `/ecole/bonjour?nom=Amal`.

**À retenir :** `provided` rend l’API disponible à la compilation. WildFly la fournit à l’exécution. Avec la portée `compile`, Maven peut inclure les API dans `WEB-INF/lib` et alourdir le WAR. Tomcat fournit principalement le conteneur Web. WildFly fournit aussi des services comme EJB et JTA.

## TP 1 · Déclarer BonjourServlet dans web.xml

**Q4 : Le fichier `web.xml` est-il obligatoire ?**

**Réponse :** Avec `@WebServlet("/bonjour")`, le conteneur trouve la servlet et son URL sans descripteur. Si l’énoncé demande une déclaration XML, créer `src/main/webapp/WEB-INF/web.xml` et retirer l’annotation `@WebServlet` de `BonjourServlet`. Le code de `doGet` et `doPost` reste identique.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
                             https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">
    <servlet>
        <servlet-name>BonjourServlet</servlet-name>
        <servlet-class>ma.ecole.web.BonjourServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>BonjourServlet</servlet-name>
        <url-pattern>/bonjour</url-pattern>
    </servlet-mapping>
</web-app>
```

**À retenir :** `servlet-class` contient le nom complet de la classe. Le même `servlet-name` relie la déclaration au mapping. `url-pattern` contient le chemin dans l’application, par exemple `/bonjour`. Le chemin complet est `/gestion-ecole/bonjour?nom=Amal`.

Si `metadata-complete="true"` est ajouté à la racine du descripteur, le conteneur ignore leurs annotations de déploiement.

## TP 2 · Corrigé du compteur de visites

**Q1 : Comment avoir un compteur par session et un total commun ?**

**Réponse :** Conserver le compteur individuel dans `HttpSession` et le total dans `ServletContext`. Le verrou sur la servlet protège la mise à jour des deux compteurs dans cette instance. La servlet transmet ensuite la requête à la JSP.

```java
// CompteurServlet.java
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
        ServletContext application = getServletContext();
        synchronized (this) {
            Integer visites = (Integer) session.getAttribute("visitesSession");
            session.setAttribute("visitesSession", visites == null ? 1 : visites + 1);

            Integer total = (Integer) application.getAttribute("visitesTotal");
            application.setAttribute("visitesTotal", total == null ? 1 : total + 1);
        }

        req.getRequestDispatcher("/WEB-INF/compteur.jsp").forward(req, resp);
    }
}
```

**Q2 : Comment afficher les deux compteurs ?**

**Réponse :** La JSP sous `WEB-INF` est accessible via le `forward`. EL lit les attributs avec `sessionScope` et `applicationScope`.

```jsp
<%-- src/main/webapp/WEB-INF/compteur.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" %>
<h1>Compteur de visites</h1>
<p>Vos visites : ${sessionScope.visitesSession}</p>
<p>Total : ${applicationScope.visitesTotal}</p>
```

## TP 2 · Filtre et vérification

**Q3 : Comment journaliser la méthode HTTP, l’URI et la durée ?**

**Réponse :** `@WebFilter("/*")` applique le filtre aux requêtes entrantes de l’application. Lire la méthode et l’URI avant `chain.doFilter`. Le bloc `finally` journalise la durée même si le traitement échoue.

```java
// LogFilter.java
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
            long dureeMs = (System.nanoTime() - debut) / 1_000_000;
            System.out.println(methode + " " + uri + " - " + dureeMs + " ms");
        }
    }
}
```

**Q4 : Quel résultat obtient-on dans deux sessions distinctes ?**

**Réponse :** Après un déploiement neuf, ouvrir `/gestion-ecole/compteur` trois fois dans A, puis deux fois dans B. Les deux clients ont des sessions distinctes.

| Client | Compteur de sa session | Total au dernier affichage |
| --- | ---: | ---: |
| A après trois requêtes | 3 | 3 |
| B après deux requêtes | 2 | 5 |

Le journal contient des lignes comme `GET /gestion-ecole/compteur - 4 ms`. Le total est stocké en mémoire et repart à zéro après un redéploiement.

## TP 3 · Corrigé de @Stateless

**Q1 : Pourquoi le résultat d’une addition ne dépend-il pas de l’appel précédent ?**

**Réponse :** Le service calcule le résultat avec les deux paramètres reçus. Un EJB `@Stateless` ne conserve pas d’état conversationnel propre à un client. Le conteneur peut réutiliser des instances entre ses clients.

```java
// CalculService.java
package ma.ecole.ejb;

import jakarta.ejb.Stateless;

@Stateless
public class CalculService {
    public int addition(int a, int b) {
        return a + b;
    }
}
```

```java
// Exo1_Stateless.java
package ma.ecole.ejb;

public class Exo1_Stateless {
    public static void main(String[] args) {
        CalculService calcul = new CalculService();
        System.out.println(calcul.addition(2, 3));
        System.out.println(calcul.addition(10, 7));
        System.out.println(calcul.addition(-4, 4));
    }
}
```

**Sortie :** `5`, `17`, puis `0`.

## TP 3 · Corrigé de @Stateful

**Q2 : Pourquoi les articles des deux clients ne se mélangent-ils pas ?**

**Réponse :** Chaque panier possède sa propre liste. Sur le serveur, un EJB `@Stateful` garde l’état d’une conversation entre les appels effectués sur la même référence.

```java
// PanierBean.java
package ma.ecole.ejb;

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

```java
// Exo2_Stateful.java
package ma.ecole.ejb;

public class Exo2_Stateful {
    public static void main(String[] args) {
        PanierBean clientA = new PanierBean();
        clientA.ajouter("Clavier");
        clientA.ajouter("Souris");

        PanierBean clientB = new PanierBean();
        clientB.ajouter("Ecran");

        System.out.println(clientA.lister());
        System.out.println(clientB.lister());
    }
}
```

**Sortie :** A affiche `[Clavier, Souris]` et B affiche `[Ecran]`.

**À retenir :** `HttpSession` est une session Web. L’état d’un EJB `@Stateful` appartient à sa référence. Pour un panier Web, chaque utilisateur doit conserver sa propre référence.

## TP 3 · Corrigé de @Singleton

**Q3 : Pourquoi le compteur passe-t-il de 1 à 3 ?**

**Réponse :** Les trois appels utilisent le même objet, dont le total augmente à chaque visite. En déploiement EJB, `@Singleton` donne une instance de ce bean partagée par l’application dans la JVM.

```java
// CompteurVisites.java
package ma.ecole.ejb;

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

```java
// Exo3_Singleton.java
package ma.ecole.ejb;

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

**Sortie :** `1`, `2`, `3`, puis `Total : 3`.

**À retenir :** `@Startup` initialise le singleton au démarrage. Avec la concurrence gérée par le conteneur, le verrou par défaut est `WRITE`, qui donne un accès exclusif. `@Lock(LockType.READ)` autorise plusieurs lectures simultanées en l’absence d’écriture.

## Cours · Injection d’un EJB dans une servlet

**Q1 : Qu’est-ce qu’un EJB et à quoi sert @EJB ?**

**Réponse :** Un EJB est un composant métier exécuté côté serveur et géré par le conteneur. `@EJB` injecte une référence gérée dans la servlet. Le conteneur peut alors fournir les transactions, la sécurité et la gestion du cycle de vie.

```java
// BonjourService.java
package ma.ecole.ejb;

import jakarta.ejb.Stateless;

@Stateless
public class BonjourService {
    public String saluer(String nom, String prenom) {
        String nomComplet = (valeur(prenom) + " " + valeur(nom)).strip();
        return "Bonjour, " + (nomComplet.isEmpty() ? "inconnu" : nomComplet);
    }

    private String valeur(String texte) {
        return texte == null ? "" : texte.strip();
    }
}
```

```java
// BonjourEjbServlet.java
package ma.ecole.web;

import jakarta.ejb.EJB;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import ma.ecole.ejb.BonjourService;

@WebServlet("/bonjour-ejb")
public class BonjourEjbServlet extends HttpServlet {
    @EJB
    private BonjourService service;

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws IOException {
        resp.setContentType("text/plain;charset=UTF-8");
        resp.getWriter().println(
                service.saluer(req.getParameter("nom"), req.getParameter("prenom")));
    }
}
```

**Résultat :** `/gestion-ecole/bonjour-ejb?nom=Alami&prenom=Amal` affiche « Bonjour, Amal Alami ».

## Cours · Planification avec @Schedule

**Q2 : Comment exécuter une tâche chaque jour à 8 h ?**

**Réponse :** Le service Timer du conteneur invoque la méthode annotée selon son calendrier. Dans cet exemple, le singleton lance la tâche chaque jour à 8 h, heure de Casablanca.

```java
// RapportPlanifie.java
package ma.ecole.ejb;

import jakarta.ejb.Schedule;
import jakarta.ejb.Singleton;

@Singleton
public class RapportPlanifie {
    @Schedule(hour = "8", minute = "0", second = "0",
              timezone = "Africa/Casablanca", persistent = false)
    public void genererRapport() {
        System.out.println("Préparation du rapport quotidien");
    }
}
```

**Q3 : À quoi sert persistent ?**

**Réponse :** Le timer est persistant par défaut. Avec `persistent = false`, ses échéances pendant l’arrêt sont ignorées. Le calendrier automatique est recréé au redémarrage de l’application.

## Cours · @Stateless

**Q4 : Qu’est-ce qu’un bean `@Stateless` ?**

**Réponse :** C’est un bean de session **sans état conversationnel**. Chaque demande est traitée avec les informations disponibles au moment de l’appel. Le conteneur peut réutiliser une instance pour plusieurs clients.

### Exemple · Devis d’assurance auto

L’assureur calcule un devis d’après l’âge du conducteur, la puissance fiscale du véhicule et la garantie choisie. Les montants en DH sont fictifs.

```java
// DevisAuto.java
package ma.ecole.ejb.exemples;

import jakarta.ejb.Stateless;

@Stateless
public class DevisAuto {
    public int calculer(int age, int puissanceFiscale, boolean tousRisques) {
        int prix = 900 + 100 * puissanceFiscale;
        if (age < 25) {
            prix += 300;
        }
        if (tousRisques) {
            prix += 500;
        }
        return prix;
    }
}
```

**Résultat :** `calculer(22, 6, true)` donne **2 300 DH**.

## Cours · @Stateful

**Q5 : Qu’est-ce qu’un bean `@Stateful` ?**

**Réponse :** C’est un bean de session **avec un état propre à une conversation client**. Il conserve les informations d’un appel au suivant tant que le client utilise la même référence et que la conversation est active.

### Exemple · Inscription d’un étudiant

L’étudiant choisit sa formation, puis renseigne son adresse e-mail. Le récapitulatif utilise les informations mémorisées au fil des étapes.

```java
// InscriptionEtudiant.java
package ma.ecole.ejb.exemples;

import jakarta.ejb.Stateful;

@Stateful
public class InscriptionEtudiant {
    private String formation;
    private String email;

    public void choisirFormation(String choix) { formation = choix; }

    public void renseignerEmail(String adresse) { email = adresse; }

    public String recapitulatif() { return formation + " / " + email; }
}
```

**Résultat :** Après `choisirFormation("Licence SI")` puis `renseignerEmail("amal@example.com")`, le récapitulatif affiche **Licence SI / amal@example.com**.

## Cours · @Singleton

**Q6 : Qu’est-ce qu’un bean `@Singleton` ?**

**Réponse :** C’est un bean de session dont **une seule instance est partagée** par les clients de l’application dans une même JVM. Il convient à une donnée ou une règle commune.

### Exemple · Taux de change partagé

Un bureau de change met à jour la contre-valeur d’un euro en dirhams. Les guichets de l’application utilisent le même taux. La valeur de départ est fictive.

```java
// TauxChange.java
package ma.ecole.ejb.exemples;

import jakarta.ejb.Singleton;
import java.math.BigDecimal;

@Singleton
public class TauxChange {
    private BigDecimal dirhamsPourUnEuro = new BigDecimal("11.00");

    public void changerTaux(BigDecimal taux) { dirhamsPourUnEuro = taux; }

    public BigDecimal convertir(BigDecimal euros) {
        return euros.multiply(dirhamsPourUnEuro);
    }
}
```

**Résultat :** Avec un taux mis à **10,50 DH**, convertir **20 €** donne **210 DH** à tous les guichets utilisant ce bean.

## Cours · Questions essentielles

**Q7 : Quelles sont les trois couches d’une application Jakarta EE ?**

**Réponse :** La présentation reçoit la requête HTTP et affiche la réponse avec une servlet ou une JSP. La couche métier applique les règles. La couche données lit et écrit dans la base. Une architecture n-tiers répartit ces responsabilités sur plusieurs niveaux.

**Q8 : Quelle différence entre GET, POST, forward et redirect ?**

**Réponse :** `doGet` traite généralement une consultation. `doPost` reçoit notamment les données d’un formulaire. `forward` transmet la même requête côté serveur. Une redirection demande au navigateur d’envoyer une nouvelle requête.

**Q9 : Quelles sont les trois portées Web ?**

| Portée | Objet | Durée |
| --- | --- | --- |
| Requête | `HttpServletRequest` | Une requête, y compris son `forward`. |
| Session | `HttpSession` | Plusieurs requêtes d’une même session. |
| Application | `ServletContext` | La durée du déploiement, pour tous les utilisateurs. |

**Q10 : À quoi servent Maven, le WAR et web.xml ?**

**Réponse :** Maven gère les dépendances et exécute les phases du build, notamment `compile`, `test` et `package`. `install` place l’artefact dans le dépôt local. `deploy` l’envoie à un dépôt Maven distant. Le WAR regroupe l’application Web, tandis qu’un JAR regroupe des classes et des ressources Java. `WEB-INF/web.xml` est un descripteur de déploiement, utilisable pour déclarer les servlets et filtres.

**Q11 : Que désignent JDBC, JPA, Hibernate et JNDI ?**

**Réponse :** JDBC exécute des requêtes SQL. JPA définit une API de persistance d’objets Java. Hibernate peut implémenter JPA. JNDI permet de rechercher une ressource par son nom, par exemple une source de données ou un EJB.

**Q12 : Que désignent POJO, JavaBean, JSF et JWT ?**

**Réponse :** Un POJO est une classe Java ordinaire. Un JavaBean suit des conventions de propriétés et d’accesseurs. JSF, ou Jakarta Faces, est un framework Web à composants. JWT est un format de jeton contenant des informations appelées *claims*.
