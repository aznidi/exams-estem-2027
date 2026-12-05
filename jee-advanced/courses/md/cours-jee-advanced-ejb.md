# JEE avancé · Jakarta Enterprise Beans (EJB)

Support de préparation à l’examen · Java 17 et Jakarta EE 10

À la fin du cours, vous devez pouvoir choisir le type d’EJB adapté à un besoin, expliquer son cycle de vie et écrire une servlet qui appelle un service métier injecté. Les exemples reprennent les projets IntelliJ `ejb-demo` et `gestion-ecole`.

## 1. Qu’est-ce qu’un EJB ?

**EJB** signifie **Enterprise JavaBeans**. Dans Jakarta EE, la spécification s’appelle **Jakarta Enterprise Beans** et les annotations utilisées dans ce cours appartiennent au paquet `jakarta.ejb`.

Un EJB est un composant qui s’exécute côté serveur sous le contrôle du **conteneur EJB**. Dans une application web, une servlet reçoit la requête HTTP et prépare la réponse. Un EJB de session peut prendre en charge le traitement métier que la servlet lui délègue.

Le conteneur crée les instances, en gère le cycle de vie et fournit des services comme l’injection, les transactions déclaratives, les contrôles d’accès et, selon le type de bean et le serveur, la gestion de la concurrence et des tâches planifiées. Une référence injectée représente un accès au composant géré. Lors d’un appel à travers cette référence, le conteneur peut appliquer les services associés au bean.

| Type de bean de session | État entre les appels | Cas d’usage |
| --- | --- | --- |
| `@Stateless` | Aucun état conversationnel lié à un client | Calcul, validation, génération d’un message |
| `@Stateful` | État propre à une conversation, associé à une référence de bean | Panier temporaire, saisie en plusieurs étapes |
| `@Singleton` | État partagé par les clients de l’application dans une JVM | Compteur global en mémoire, cache partagé |

Les trois types ci-dessus sont des **beans de session**. Jakarta Enterprise Beans définit aussi les *Message-Driven Beans*, destinés au traitement asynchrone de messages.

### Contexte d’exécution des exemples

Les deux projets IntelliJ sont des projets Maven au format WAR. Ils déclarent l’API Jakarta EE 10 avec la portée `provided`, car le serveur fournit l’implémentation à l’exécution. Pour faire fonctionner tous les exemples, déployez le WAR sur un serveur Jakarta EE 10 qui fournit le conteneur EJB et son service de temporisation.

Dans `ejb-demo`, les classes `Exo1_Stateless`, `Exo2_Stateful` et `Exo3_Singleton` utilisent `new` dans leur méthode `main`. Ces démos exécutent la logique des classes comme du Java ordinaire. Pour observer les effets de `@EJB`, `@Startup` et `@Schedule`, il faut exécuter les exemples dans le conteneur. Une installation standard de Tomcat fournit le conteneur de servlets. Le conteneur EJB doit être fourni par un environnement qui prend en charge cette technologie.

## 2. `@Stateless` · Un service sans état conversationnel

Un bean **stateless** traite chaque appel à partir de ses paramètres et des ressources nécessaires. Le conteneur peut réutiliser ses instances pour plusieurs clients. Deux appels successifs d’un même client peuvent donc être servis par des instances différentes.

L’expression **sans état** vise les informations à conserver pour un client d’un appel au suivant. Le bean peut avoir des champs techniques, comme une dépendance injectée, ou interagir avec une base de données. Les données propres à un appel restent dans les paramètres et les variables locales.

### Exemple du projet `ejb-demo`

**`CalculService.java`**

```java
package estem;

import jakarta.ejb.Stateless;

@Stateless
public class CalculService {

    public int add(int a, int b) {
        return a + b;
    }
}
```

`add(2, 3)` renvoie `5`, puis `add(10, 7)` renvoie `17`. Le deuxième appel utilise ses propres paramètres. Dans une servlet gérée et déployée dans le même WAR, une déclaration `@EJB private CalculService calculService;` donne accès au bean.

## 3. `@Stateful` · Un état propre à une conversation

Un bean **stateful** conserve des informations entre plusieurs appels effectués à travers la même référence EJB. Un client peut ainsi ajouter des produits, puis retrouver son panier au moment de le consulter. Deux références obtenues par deux créations indépendantes représentent deux conversations distinctes.

Le conteneur peut **passiver** un bean éligible, c’est-à-dire suspendre temporairement son instance en conservant son état, puis l’**activer** lors d’un appel ultérieur. Une méthode annotée `@Remove` permet de terminer explicitement la conversation. L’état du bean correspond à la durée de vie de cette conversation. Pour conserver un panier à long terme, on peut enregistrer ses données en base.

### Exemple du panier de `ejb-demo`

Le fichier d’origine contient la liste `products` et les méthodes `add` et `list`. La version de cours ajoute `@Stateful`, renvoie une copie de la liste et prévoit une méthode de fin de conversation.

**`PanierService.java`**

```java
package estem;

import jakarta.ejb.Remove;
import jakarta.ejb.Stateful;
import java.util.ArrayList;
import java.util.List;

@Stateful
public class PanierService {

    private final List<String> products = new ArrayList<>();

    public void add(String product) {
        products.add(product);
    }

    public List<String> list() {
        return List.copyOf(products);
    }

    @Remove
    public void fermer() {
        products.clear();
    }
}
```

| Conversation | Appels sur sa référence EJB | Résultat de `list()` |
| --- | --- | --- |
| Client 1 | `add("Clavier")`, puis `add("Souris")` | `[Clavier, Souris]` |
| Client 2 | `add("Casque")` | `[Casque]` |

Dans une application web, une conversation EJB et une session HTTP sont deux notions distinctes. Pour associer un panier à chaque session HTTP, l’application doit obtenir une référence EJB distincte pour chaque session et réutiliser cette référence au fil des requêtes. Un seul champ `@EJB` dans une servlet partagée donne accès à la même référence à toutes les requêtes traitées par cette instance de servlet.

## 4. `@Singleton` · Un état partagé dans l’application

Un bean **singleton** possède une instance par application et par JVM. Les clients qui appellent le bean dans la même application et la même JVM accèdent à l’état de cette instance. L’annotation `@Startup` demande son initialisation au démarrage de l’application.

### Exemple du compteur de visites de `ejb-demo`

**`VisitCounter.java`**

```java
package estem;

import jakarta.ejb.Singleton;
import jakarta.ejb.Startup;

@Singleton
@Startup
public class VisitCounter {

    private int count = 0;

    public int visit() {
        return ++count;
    }

    public int getTotalVisits() {
        return count;
    }
}
```

Si quatre clients appellent `visit()` successivement sur le singleton, le compteur vaut `4`. Une servlet du même WAR peut recevoir la référence avec `@EJB private VisitCounter counter;`.

Par défaut, la concurrence est gérée par le conteneur avec un verrou d’écriture, `@Lock(LockType.WRITE)`, pour ces méthodes. Les appels à `visit()` sont sérialisés. On peut déclarer `@Lock(LockType.READ)` sur `getTotalVisits()` pour autoriser plusieurs lectures simultanées. Dans cet exemple, la valeur reste en mémoire et repart de zéro après un redémarrage.

## 5. `@Schedule` · Une exécution planifiée par le serveur

L’annotation `@Schedule` demande au conteneur de créer automatiquement un timer au déploiement. À chaque échéance, il appelle la méthode annotée. Parmi les beans de session, ce mécanisme s’applique aux beans **stateless** et **singleton**. Une méthode de rappel peut retourner `void` sans paramètre, comme ci-dessous, ou recevoir un paramètre `jakarta.ejb.Timer`.

### Exemple de planification à ajouter à `ejb-demo`

**`TachePlanifiee.java`**

```java
package estem;

import jakarta.ejb.Schedule;
import jakarta.ejb.Stateless;

@Stateless
public class TachePlanifiee {

    @Schedule(
        hour = "*",
        minute = "*",
        second = "0",
        persistent = false
    )
    public void ecrireDansLeJournal() {
        System.out.println("Exécution de la tâche planifiée.");
    }
}
```

`hour = "*"` et `minute = "*"` couvrent toutes les heures et toutes les minutes. `second = "0"` fixe l’échéance au début de chaque minute. Le message est visible dans les journaux du serveur, sans appeler une servlet.

| Expression | Fréquence |
| --- | --- |
| `hour = "*", minute = "*", second = "0"` | Début de chaque minute |
| `hour = "8", minute = "30", second = "0"` | Tous les jours à 8 h 30 |
| `dayOfWeek = "Mon-Fri", hour = "9"` | Du lundi au vendredi à 9 h 00 |

Si `hour`, `minute` et `second` sont omis, ils valent `"0"` par défaut. `timezone = "Africa/Casablanca"` fixe le fuseau des horaires. Par défaut, un timer est persistant. Avec `persistent = false`, le timer de l’exemple est recréé par le conteneur au redémarrage de l’application, et les échéances manquées pendant l’arrêt ne sont pas rejouées pour ce timer.

## 6. `@EJB` · Injecter un bean dans une servlet

L’annotation `@EJB` déclare une référence vers un EJB. Dans l’exemple, le conteneur injecte cette référence dans le champ `service` avant le traitement des requêtes. `BonjourService` expose une vue locale directement à partir de sa classe, ce qui permet à la servlet du même WAR d’utiliser le type `BonjourService` dans son champ.

Dans le flux étudié, la servlet lit `nom` et `prenom` dans la requête `GET`. Le service construit le message, puis la servlet l’affiche en HTML. Le code reprend le chemin `/Bonjour` et l’injection du projet `gestion-ecole`, avec une signature de service adaptée à deux paramètres. Dans la version de cours, une valeur manquante déclenche un message qui demande les deux paramètres.

### Le service stateless

**`BonjourService.java`**

```java
package ma.ecole.web.services;

import jakarta.ejb.Stateless;

@Stateless
public class BonjourService {

    public String direBonjour(String nom, String prenom) {
        if (nom == null || nom.isBlank()
                || prenom == null || prenom.isBlank()) {
            return "Veuillez renseigner le nom et le prénom.";
        }

        return "Bonjour, " + prenom.strip() + " " + nom.strip();
    }
}
```

Le service est `@Stateless` car les deux paramètres suffisent pour produire la réponse. À chaque appel, il construit le message à partir du nom et du prénom reçus.

### La servlet et l’injection

**`BonjourServlet.java`**

```java
package ma.ecole.web;

import jakarta.ejb.EJB;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.io.PrintWriter;
import ma.ecole.web.services.BonjourService;

@WebServlet("/Bonjour")
public class BonjourServlet extends HttpServlet {

    @EJB
    private BonjourService service;

    @Override
    protected void doGet(HttpServletRequest req,
                         HttpServletResponse resp)
            throws IOException {
        String nom = req.getParameter("nom");
        String prenom = req.getParameter("prenom");
        String message = service.direBonjour(nom, prenom);

        resp.setContentType("text/html;charset=UTF-8");
        try (PrintWriter out = resp.getWriter()) {
            out.println("<!doctype html>");
            out.println("<html lang=\"fr\">");
            out.println("<head><title>Bonjour</title></head>");
            out.println("<body>");
            out.println("<h1>" + echapperHtml(message) + "</h1>");
            out.println("</body></html>");
        }
    }

    private static String echapperHtml(String texte) {
        return texte.replace("&", "&amp;")
                    .replace("<", "&lt;")
                    .replace(">", "&gt;");
    }
}
```

`@WebServlet("/Bonjour")` associe le chemin à la servlet. `@EJB` relie la servlet au composant métier. L’échappement HTML conserve les caractères saisis comme du texte à l’intérieur de `<h1>`.

### Requête et résultat attendus

Avec un contexte de déploiement `/gestion-ecole`, ouvrez l’adresse suivante. Si le serveur attribue un autre contexte au WAR, reprenez le contexte affiché au déploiement.

```text
http://localhost:8080/gestion-ecole/Bonjour?nom=Aznidi&prenom=Salah
```

| Paramètres de la requête | Texte affiché |
| --- | --- |
| `nom=Aznidi&prenom=Salah` | Bonjour, Salah Aznidi |
| `nom=Aznidi` | Veuillez renseigner le nom et le prénom. |

## 7. Questions probables à l’examen

1. **Qu’est-ce qu’un EJB ?** Un composant côté serveur géré par le conteneur EJB. Le conteneur assure son cycle de vie et fournit des services comme l’injection et les transactions déclaratives.
2. **Pourquoi annoter un calculateur avec `@Stateless` ?** Chaque appel se suffit à lui-même. Le résultat dépend des paramètres et le service ne conserve aucune conversation par client.
3. **Pourquoi choisir `@Stateful` pour un panier temporaire ?** Le même client retrouve ses articles au fil des appels tant qu’il utilise sa référence de conversation.
4. **Quelle différence entre `@Stateful` et `@Singleton` ?** Un bean stateful conserve un état par conversation. Un singleton partage son état dans l’application au sein d’une JVM.
5. **Comment déclencher une tâche tous les jours à 8 h 30 ?** Déclarer `@Schedule(hour = "8", minute = "30", second = "0")` sur une méthode d’un bean stateless ou singleton. Le conteneur déclenche l’appel.
6. **Pourquoi injecter le service d’une servlet avec `@EJB` ?** La servlet reçoit une référence contrôlée par le conteneur. Un objet construit avec `new` dans une méthode `main` suit les règles ordinaires d’instanciation Java.
7. **Que faut-il écrire pour afficher « Bonjour, Salah Aznidi » ?** Définir un service `@Stateless`, l’injecter dans une servlet avec `@EJB`, lire `nom` et `prenom` avec `getParameter`, puis transmettre ces valeurs au service et afficher le résultat.

## Références

- Projets IntelliJ `ejb-demo` et `gestion-ecole`. Classes de référence `CalculService`, `PanierService`, `VisitCounter`, `BonjourService` et `BonjourServlet`.
- [Jakarta Enterprise Beans 4.0 · spécification et API](https://jakarta.ee/specifications/enterprise-beans/4.0/)
- [API Jakarta Enterprise Beans · annotations du paquet jakarta.ejb](https://jakarta.ee/specifications/enterprise-beans/4.0/apidocs/jakarta/ejb/package-summary.html)
