# JEE avancé – Jakarta Enterprise Beans

## Comprendre les EJB

**EJB** signifie **Enterprise JavaBeans**. Jakarta Enterprise Beans est la spécification qui définit ces composants côté serveur. Dans une application web, une servlet traite les requêtes HTTP et peut déléguer la logique métier à un EJB.

Le conteneur EJB crée les instances, gère leur cycle de vie et fournit des services comme l’injection, les transactions déclaratives et les contrôles d’accès. Selon le type de bean, il prend aussi en charge la concurrence et les tâches planifiées.

| Type de bean | État entre les appels | Exemple |
| --- | --- | --- |
| `@Stateless` | Aucun état conversationnel conservé pour un client | Calcul à partir de paramètres |
| `@Stateful` | État propre à la conversation du client | Panier ou inscription en plusieurs étapes |
| `@Singleton` | État partagé dans une application, au sein d’une JVM | Compteur de visites ou réglage commun |

### Choisir selon la durée de vie des données

Si le résultat se calcule à partir des paramètres de l’appel, un bean `@Stateless` convient. Si le traitement reprend là où le client s’était arrêté, utilisez un bean `@Stateful` et réutilisez sa référence. Si tous les clients doivent accéder à une information commune, un bean `@Singleton` peut la conserver en mémoire.

### Exécuter les exemples

Les annotations `jakarta.ejb` prennent effet lorsque le code est déployé dans un environnement Jakarta EE compatible. Pour exécuter les tâches planifiées, le serveur doit aussi fournir le service de temporisation EJB.

Créer une instance avec `new` permet d’essayer la logique Java de la classe. Pour observer l’injection ou les autres services du conteneur, il faut obtenir une référence à l’EJB géré et appeler le bean à travers cette référence.

## @Stateless · Un service sans état conversationnel

Un bean **stateless** traite chaque appel sans conserver la conversation d’un client entre deux invocations. Le conteneur peut utiliser des instances différentes pour deux appels successifs. Le bean peut utiliser des dépendances ou une base de données. Les données propres à chaque appel restent dans ses paramètres et ses variables locales.

### Exemple 1 · Addition de deux nombres

```java
package cours.ejb;

import jakarta.ejb.Stateless;

@Stateless
public class CalculService {
    public int add(int a, int b) {
        return a + b;
    }
}
```

`add(2, 3)` renvoie `5`. L’appel suivant, `add(10, 7)`, utilise ses propres paramètres et renvoie `17`.

### Exemple 2 · Conversion d’une température

```java
package cours.ejb;

import jakarta.ejb.Stateless;

@Stateless
public class TemperatureService {
    public double versFahrenheit(double celsius) {
        return celsius * 9.0 / 5.0 + 32.0;
    }
}
```

`versFahrenheit(0)` renvoie `32.0`. La valeur précédente n’intervient dans aucun calcul ultérieur.

## @Stateful · Un état propre à une conversation

Un bean **stateful** conserve des données entre les appels effectués sur une même référence EJB. Deux références obtenues par deux créations indépendantes représentent deux conversations. Dans une application web, il faut associer une référence distincte à chaque session HTTP qui doit avoir son propre état.

### Exemple 1 · Panier d’achats

```java
package cours.ejb;

import jakarta.ejb.Remove;
import jakarta.ejb.Stateful;
import java.util.ArrayList;
import java.util.List;

@Stateful
public class PanierService {
    private final List<String> produits = new ArrayList<>();

    public void ajouter(String produit) {
        produits.add(produit);
    }

    public List<String> lister() {
        return List.copyOf(produits);
    }

    @Remove
    public void fermer() {
        produits.clear();
    }
}
```

Après `ajouter("Clavier")`, `lister()` renvoie `[Clavier]` sur la même référence. Un autre panier commence vide. `fermer()` termine la conversation.

### Exemple 2 · Inscription en deux étapes

```java
package cours.ejb;

import jakarta.ejb.Stateful;

@Stateful
public class InscriptionService {
    private String nom;
    private String email;

    public void renseignerNom(String nom) {
        this.nom = nom;
    }

    public void renseignerEmail(String email) {
        this.email = email;
    }

    public String recapitulatif() {
        return nom + " (" + email + ")";
    }
}
```

Sur la même référence, le client renseigne le nom à la première étape, puis l’adresse à la deuxième. `recapitulatif()` lit les deux valeurs conservées.

## @Singleton · Un état partagé dans l’application

Un bean **singleton** possède une instance par application et par JVM. Ses clients y partagent les mêmes données. `@Startup` déclenche son initialisation au démarrage. Avec la gestion de concurrence par défaut, le conteneur applique un verrou d’écriture aux méthodes de ces beans. Un verrou de lecture explicite permet des lectures simultanées.

### Exemple 1 · Compteur de visites

```java
package cours.ejb;

import jakarta.ejb.Singleton;
import jakarta.ejb.Startup;

@Singleton
@Startup
public class VisitCounter {
    private int count;

    public int visit() {
        return ++count;
    }

    public int getTotalVisits() {
        return count;
    }
}
```

Deux appels successifs à `visit()` sur le bean géré renvoient `1`, puis `2`, même si les appels proviennent de clients différents. Le compteur est stocké en mémoire.

### Exemple 2 · Réglage commun

```java
package cours.ejb;

import jakarta.ejb.Lock;
import jakarta.ejb.LockType;
import jakarta.ejb.Singleton;

@Singleton
public class ConfigurationService {
    private int limite = 20;

    @Lock(LockType.READ)
    public int lireLimite() {
        return limite;
    }

    @Lock(LockType.WRITE)
    public void modifierLimite(int limite) {
        this.limite = limite;
    }
}
```

Après `modifierLimite(30)`, les clients de la même instance lisent `30`. Le conteneur permet plusieurs lectures simultanées et protège les écritures par un accès exclusif.

## @Schedule · Une tâche exécutée automatiquement

Au déploiement, le conteneur crée un timer pour la méthode annotée. À chaque échéance, il appelle cette méthode sans requête HTTP. Parmi les beans de session, `@Schedule` s’utilise sur un bean stateless ou singleton. Dans ces exemples, la méthode retourne `void` et ne reçoit aucun paramètre.

### Exemple 1 · Écrire un message chaque minute

```java
package cours.ejb;

import jakarta.ejb.Schedule;
import jakarta.ejb.Stateless;

@Stateless
public class TachePlanifiee {
    @Schedule(hour = "*", minute = "*", second = "0",
              persistent = false)
    public void ecrireDansLeJournal() {
        System.out.println("Tâche exécutée.");
    }
}
```

Les astérisques couvrent toutes les heures et toutes les minutes. `second = "0"` place l’échéance au début de chaque minute.

### Exemple 2 · Déclencher un rappel en semaine

```java
package cours.ejb;

import jakarta.ejb.Schedule;
import jakarta.ejb.Singleton;

@Singleton
public class RappelService {
    @Schedule(dayOfWeek = "Mon-Fri", hour = "18",
              minute = "0", second = "0",
              timezone = "Africa/Casablanca", persistent = false)
    public void journaliserRappel() {
        System.out.println("Rappel de fin de journée.");
    }
}
```

Le rappel est journalisé à 18 h du lundi au vendredi, dans le fuseau indiqué. Par défaut, un timer est persistant. Avec `persistent = false`, le timer est recréé au démarrage et les échéances manquées pendant l’arrêt ne sont pas rejouées.

## @EJB · Injecter un service géré

`@EJB` demande au conteneur de fournir une référence au bean. La servlet peut alors appeler le service métier à travers cette référence. Les exemples utilisent une vue locale du bean, accessible via sa classe.

### Exemple 1 · Afficher un message avec nom et prénom

```java
package cours.ejb;

import jakarta.ejb.Stateless;

@Stateless
public class BonjourService {
    public String direBonjour(String nom, String prenom) {
        if (nom == null || nom.isBlank() || prenom == null
                || prenom.isBlank()) {
            return "Veuillez renseigner le nom et le prénom.";
        }
        return "Bonjour, " + prenom.strip() + " " + nom.strip();
    }
}
```

```java
package cours.ejb;

import jakarta.ejb.EJB;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import java.io.IOException;

@WebServlet("/Bonjour")
public class BonjourServlet extends HttpServlet {
    @EJB
    private BonjourService service;

    @Override
    protected void doGet(HttpServletRequest req,
                         HttpServletResponse resp) throws IOException {
        String message = service.direBonjour(
            req.getParameter("nom"), req.getParameter("prenom"));
        resp.setContentType("text/plain;charset=UTF-8");
        resp.getWriter().println(message);
    }
}
```

Dans l’application déployée, `GET /Bonjour?nom=Martin&prenom=Yasmine` affiche **Bonjour, Yasmine Martin**.

### Exemple 2 · Un EJB de devis réutilise le service de calcul

```java
package cours.ejb;

import jakarta.ejb.EJB;
import jakarta.ejb.Stateless;

@Stateless
public class DevisService {
    @EJB
    private CalculService calcul;

    public int calculerTotal(int montant, int frais) {
        return calcul.add(montant, frais);
    }
}
```

`calculerTotal(100, 20)` renvoie `120` en déléguant l’addition au bean `CalculService`.