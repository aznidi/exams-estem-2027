# Flutter · Cours et examens corrigés

## Partie I · Flutter et environnement de travail

Ce support s’appuie sur le cours Flutter de M. Chougdali, les deux fiches de notes et les exercices du module. La deuxième partie corrige les quatre sujets fournis. Chaque exemple d’application peut être placé dans un projet Flutter séparé.

### Qu’est-ce que Flutter ?

Flutter est un framework et un SDK open source porté par Google. Il utilise Dart et permet de développer pour plusieurs plateformes à partir d’une base de code commune. L’interface est un arbre de **widgets**. Flutter gère le rendu de ses widgets et s’appuie sur la plateforme pour accéder à des services comme le GPS ou la caméra.

L’architecture du cours part des composants Material ou Cupertino, puis descend vers les widgets, la couche de rendu et l’intégration à la plateforme. Le **hot reload** applique rapidement des changements de code pendant le développement et conserve généralement l’état courant.

### Types d’applications mobiles

| Approche | Principe | Exemple |
| --- | --- | --- |
| Native par OS | Code et outils propres à une plateforme | Android avec Kotlin ou iOS avec Swift |
| Web mobile / PWA | Application web exécutée dans un navigateur, parfois installable | PWA |
| Hybride | Interface web embarquée dans une application et accès natif via des plugins | Ionic avec Capacitor |
| Multiplateforme avec rendu Flutter | Code Dart partagé et interface rendue par Flutter | Flutter |

Flutter et Ionic partagent l’objectif multiplateforme. **Flutter** utilise Dart et ses widgets. **Ionic** utilise des technologies web (HTML, CSS, JavaScript ou TypeScript) et affiche l’interface dans une WebView lorsqu’il est empaqueté avec Capacitor. Capacitor donne accès aux fonctions natives via ses plugins.

## Outils et structure d’un projet Flutter

| Élément | Rôle |
| --- | --- |
| Flutter SDK avec Dart | Créer, analyser, lancer et compiler le projet |
| Android Studio et plugins Flutter/Dart | Écrire et déboguer le code |
| Android SDK et émulateur Android | Compiler pour Android et tester. Un téléphone en mode débogage peut servir de cible |
| `lib/main.dart` et `lib/` | Point d’entrée puis code et écrans Dart |
| `android/`, `ios/`, `web/` | Hôtes et configurations propres aux cibles générées |
| `pubspec.yaml` | Dépendances, ressources et métadonnées du projet |
| `test/` | Tests Dart et Flutter |

`flutter doctor` vérifie l’environnement. Ouvrez un émulateur ou branchez un téléphone, puis utilisez `flutter devices` et `flutter run`. DartPad suffit pour les petits exercices Dart. Android Studio reste le chemin retenu pour tester l’application Android.

### Démarrer et contrôler un projet

1. Dans Android Studio, créez un projet Flutter ou ouvrez le dossier d’un projet existant.
2. Lancez un émulateur dans le gestionnaire d’appareils ou connectez un téléphone en mode débogage.
3. Après une modification de `pubspec.yaml`, lancez `flutter pub get`. Utilisez ensuite `flutter run` depuis la racine du projet.

### Questions de révision

- **Pourquoi utiliser `flutter doctor` ?** Pour repérer les composants manquants ou mal configurés dans l’environnement Flutter et Android.
- **Où déclarer une dépendance et une image locale ?** Dans `pubspec.yaml`, sous `dependencies` pour une bibliothèque et sous `flutter: assets:` pour une ressource.
- **Que lancer quand un nouveau package est déclaré ?** `flutter pub get`, puis relancer l’application si le changement le nécessite.

### Repères pour les corrections

| Sujet | Début de la correction |
| --- | --- |
| Examen 2023–2024 · HotelMang | Page 6 |
| DS 2024–2025 · Dart et widgets | Page 10 |
| DS 2025–2026 · Dart et widgets | Page 12 |
| Examen 2025–2026 · PointInteret | Page 14 |

## Dart · Types, listes, fonctions et POO

Dart est un langage open source, structuré et orienté objet, avec une syntaxe de style C. Il est typé et peut inférer le type d’une variable avec `var`. Les fonctions peuvent être définies sans classe et passées en paramètre. `main()` est le point d’entrée. Dans Flutter sur mobile, Dart utilise la compilation JIT en mode développement et AOT pour la version de production.

| Notion | Syntaxe / rôle |
| --- | --- |
| Types courants | `int`, `double`, `String`, `bool` |
| Liste | `List<int>` stocke des entiers dans l’ordre, avec des indices à partir de 0 |
| Taille fixe | `List<int>.filled(20, 0)` crée 20 cases modifiables. Sa longueur est fixe |
| Map | `Map<String, dynamic>` donne accès à une valeur par une clé. Utile pour un objet JSON |
| Condition et boucle | `if / else`, `for`, `for (final element in liste)` |
| Parité | `n % 2 == 0` teste si un entier est pair |
| Valeur nullable | `String?` peut contenir `null`. `int.tryParse` retourne `null` si le texte est invalide |

Les notes parlent d’absence de tableau classique. En Dart, utilisez `List<T>`, y compris pour une liste de taille fixe.

### POO · Réponses utilisables à l’examen

- **Héritage multiple de classes.** Une classe Dart ne peut avoir qu’une seule superclasse avec `extends`. Elle peut implémenter plusieurs interfaces avec `implements` et réutiliser du comportement avec des mixins.
- **Surcharge par signature.** Deux méthodes de même nom et de paramètres différents ne peuvent pas coexister dans une même classe. Les paramètres optionnels couvrent certains besoins. Pour les constructeurs, Dart propose des noms distincts, comme `Personne.invitee()`.
- **Redéfinition.** Une sous-classe peut redéfinir une méthode héritée avec `@override`. Dart permet aussi de définir le comportement de certains opérateurs sur une classe, ce que le cours distingue de la surcharge de méthodes par signature.

```dart
class Personne {
  final String nom;

  Personne(this.nom);
  Personne.invitee() : nom = 'Invite';
}
```

## Widgets, état et événements

| Widget / notion | Rôle |
| --- | --- |
| `MaterialApp` | Racine de l’application Material et déclaration des routes |
| `Scaffold` | Structure d’une page, avec `appBar`, `body` et `floatingActionButton` |
| `Center`, `Row`, `Column` | Centre un enfant, aligne des enfants horizontalement ou les empile verticalement |
| `Text`, `Icon` | Affichent une chaîne et une icône |
| `TextField`, `IconButton`, `ElevatedButton` | Saisie, bouton avec icône et bouton Material en relief |
| `ListView`, `ListTile` | Liste défilante et ligne d’une liste avec titre, sous-titre et action |
| `Expanded` | Occupe l’espace restant dans un `Row` ou une `Column` |
| `Slider` | Sélection d’une valeur entre `min` et `max`. `divisions` fixe le nombre d’intervalles discrets |

### StatelessWidget et StatefulWidget

Un `StatelessWidget` ne possède pas d’objet `State` mutable propre. Il peut être reconstruit lorsque sa configuration ou des dépendances changent. Un `StatefulWidget` est associé à un objet `State` qui conserve les valeurs modifiables, comme un compteur, un formulaire ou une liste. `setState` signale que l’interface doit être reconstruite après un changement local.

### Deux exemples d’événements

1. **Appui sur un bouton.** `ElevatedButton(onPressed: ajouter, ...)` reçoit une fonction. Elle est appelée au clic.
2. **Geste sur une zone.** `GestureDetector(onTap: ouvrir, child: ...)` détecte un toucher sur son enfant. Pour une ligne, `ListTile.onTap` donne directement le même point d’entrée.

Autres exemples dans le projet étudié. `TextField.onChanged` réagit à la saisie et `Slider.onChanged` reçoit la nouvelle valeur. Pour afficher un compteur mis à jour, placez `compteur++` dans `setState(() { ... });`.

## Navigation, images et appels HTTP

### Les deux modes de navigation du cours

| Mode | Déclaration et appel |
| --- | --- |
| Route construite au moment de l’appel | `Navigator.push` reçoit une `MaterialPageRoute`. Le constructeur de destination peut recevoir une valeur |
| Route nommée | `MaterialApp.routes` associe un nom à un écran. `Navigator.pushNamed` ouvre la route, avec `arguments` si nécessaire |

`Navigator.pop(context)` retire l’écran courant de la pile. Une route nommée lit ses arguments avec `ModalRoute.of(context)!.settings.arguments` quand le trajet garantit leur présence.

### Intégrer une image

| Source | Widget | Préparation |
| --- | --- | --- |
| Fichier inclus dans le projet | `Image.asset(...)` | Ajouter le chemin sous `flutter: assets:` dans `pubspec.yaml` |
| Adresse HTTP(S) | `Image.network(...)` | Passer l’URL |
| Fichier choisi sur l’appareil | `Image.file(...)` | Fournir un `File` sur mobile, avec `dart:io` |
| Octets déjà chargés | `Image.memory(...)` | Fournir un `Uint8List` |
| Fournisseur d’image | `Image(image: ...)` | Passer un `ImageProvider`, par exemple `AssetImage` |

### Lire une collection JSON

Dans HotelMang, le bouton lit la ville, construit une URI, attend `http.get` puis contrôle le code HTTP. `jsonDecode` transforme le corps en objets Dart. Le filtre conserve les entrées demandées, puis `setState` met à jour la liste. L’appel se fait dans une méthode déclenchée par le bouton. En cas d’échec, l’interface affiche un message. Ce parcours vient du sujet 2023–2024.

Pour un formulaire et une liste locale, le même principe s’applique sans réseau. Lire les champs, vérifier les valeurs, créer un objet, l’ajouter puis transmettre la liste à l’écran de détail.

## Partie II · Examen 2023–2024 · HotelMang

### Questions de cours corrigées

| Question | Réponse |
| --- | --- |
| QS1 · Décrire Flutter | SDK open source qui utilise Dart. Il construit des interfaces à partir de widgets et permet de partager du code entre plusieurs plateformes. |
| QS2 · Comparer Flutter et Ionic | Flutter rend ses widgets avec son moteur. Ionic s’appuie sur les technologies web et utilise une WebView en application mobile empaquetée. |
| QS3 · Citer un concept POO absent en Dart | L’héritage multiple de classes. Une classe Dart ne peut étendre qu’une seule classe, même si elle peut implémenter plusieurs interfaces. |
| QS4 · Expliquer deux événements | `onPressed` appelle la fonction associée à un bouton. `onTap` sur un `GestureDetector` ou un `ListTile` réagit au toucher. |

### Exercice · Dépendance HTTP et routage (Q1 et Q2)

Le sujet fournit une collection JSON d’hôtels. `main` contient `city` et `contry` (orthographe du schéma). `sys` contient notamment `name`, `categorie`, `note` et `description`. L’accueil affiche uniquement les hôtels 5 étoiles. Le détail présente l’hôtel sélectionné.

Dans un projet Flutter, ajoutez `http` sous `dependencies` du `pubspec.yaml` existant, puis lancez `flutter pub get`. La version 1.6.0 est celle disponible dans l’environnement de vérification.

**pubspec.yaml · extrait**

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.6.0
```

**main.dart · HotelMang**

```dart
import 'package:flutter/material.dart';
import 'accueil.dart';
import 'details.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      initialRoute: '/',
      routes: {
        '/': (context) => const Accueil(),
        '/details': (context) => const Details(),
      },
    );
  }
}
```

## HotelMang · Accueil, données et recherche (Q3)

Placez les deux parties du widget dans le même fichier `accueil.dart`, dans l’ordre. La première garde l’état et interroge l’API fournie dans l’énoncé. L’URL est celle du sujet.

**accueil.dart · partie 1 sur 2**

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

class Accueil extends StatefulWidget {
  const Accueil({super.key});

  @override
  State<Accueil> createState() => _AccueilState();
}

class _AccueilState extends State<Accueil> {
  final villeController = TextEditingController();
  List<dynamic> hotels = [];
  bool chargement = false;
  String message = '';

  Future<void> consulter() async {
    final ville = villeController.text.trim();
    if (ville.isEmpty) {
      setState(() => message = 'Saisissez une ville.');
      return;
    }

    setState(() {
      chargement = true;
      hotels = [];
      message = '';
    });

    try {
      final uri = Uri.https('hotels.com', '/hotels', {'ville': ville});
      final reponse = await http.get(uri);
      if (reponse.statusCode != 200) {
        throw Exception('Erreur HTTP');
      }
      final donnees = jsonDecode(reponse.body) as List<dynamic>;
      final resultat = [];
      for (final hotel in donnees) {
        if (hotel['sys']['categorie'] == 5) {
          resultat.add(hotel);
        }
      }
      if (!mounted) return;
      setState(() {
        hotels = resultat;
        chargement = false;
        if (hotels.isEmpty) message = 'Aucun hôtel 5 étoiles.';
      });
    } catch (_) {
      if (!mounted) return;
      setState(() {
        chargement = false;
        message = 'Impossible de charger les hôtels.';
      });
    }
  }
```

Le filtre vérifie `sys.categorie`, car le sujet impose cinq étoiles. `Uri.https` encode la valeur de `ville` dans la requête.

## HotelMang · Accueil, liste et navigation (Q3)

**accueil.dart · partie 2 sur 2, à coller après la méthode consulter**

```dart
  @override
  void dispose() {
    villeController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('HotelMang')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            TextField(
              controller: villeController,
              decoration: const InputDecoration(labelText: 'Ville'),
            ),
            ElevatedButton(
              onPressed: chargement ? null : consulter,
              child: const Text('Consulter'),
            ),
            if (chargement) const CircularProgressIndicator(),
            if (message.isNotEmpty) Text(message),
            Expanded(
              child: ListView.builder(
                itemCount: hotels.length,
                itemBuilder: (context, index) {
                  final hotel = hotels[index];
                  final main = hotel['main'];
                  final sys = hotel['sys'];
                  final nom = sys['name'];
                  final categorie = sys['categorie'];
                  final note = sys['note'];
                  final ville = main['city'];
                  final pays = main['contry'] ?? main['country'];

                  return ListTile(
                    title: Text('$nom'),
                    subtitle: Text('$categorie étoiles • Note : $note\n'
                        '$ville, $pays'),
                    onTap: () => Navigator.pushNamed(
                      context, '/details', arguments: hotel,
                    ),
                  );
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

`Expanded` fournit à la liste l’espace restant sous le formulaire. Chaque ligne ouvre le détail avec l’objet hôtel entier.

## HotelMang · Écran Details (Q4)

**details.dart · HotelMang**

```dart
import 'package:flutter/material.dart';

class Details extends StatelessWidget {
  const Details({super.key});

  @override
  Widget build(BuildContext context) {
    final hotel = ModalRoute.of(context)!.settings.arguments
        as Map<String, dynamic>;
    final sys = hotel['sys'] as Map<String, dynamic>;
    final nom = sys['name'];
    final categorie = sys['categorie'];
    final note = sys['note'];
    final description = sys['description'];

    return Scaffold(
      appBar: AppBar(title: const Text('Détails')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: ListView(
          children: [
            Text('Nom : $nom'),
            Text('Catégorie : $categorie étoiles'),
            Text('Note : $note'),
            Text('Description : $description'),
          ],
        ),
      ),
    );
  }
}
```

### Vérifier la correction à partir du schéma

| Contrôle | Résultat attendu |
| --- | --- |
| Ville vide | Message demandant de saisir une ville |
| Hôtel FARAH à Rabat, catégorie 5 et note 85 | Une ligne affiche FARAH, 5 étoiles, 85 et Rabat, MA |
| Hôtel avec une catégorie différente de 5 | L’hôtel est exclu de la liste |
| Toucher la ligne FARAH | Le détail affiche le nom, la catégorie, la note et la description |

## DS 2024–2025 · Questions de cours et exercice Dart

| Question | Réponse |
| --- | --- |
| QS1 · Décrire Flutter | SDK open source qui utilise Dart, compose l’interface en widgets et vise plusieurs plateformes. |
| QS2 · Comparer Flutter et Ionic | Flutter rend ses widgets avec son moteur. Ionic utilise une interface web dans une WebView avec Capacitor pour le mobile. |
| QS3 · Donner un concept POO absent en Dart | L’héritage multiple de classes. Une classe n’a qu’une seule superclasse directe. |
| QS4 · Outils de développement et de test Android | Flutter SDK avec Dart, Android Studio et ses plugins Flutter/Dart, Android SDK et un émulateur ou téléphone Android en mode débogage. |

### Exercice 1 · Somme des entiers pairs et impairs

Le sujet demande une liste fixe de 20 entiers et une liste résultat de **deux** valeurs. La mention « dixième » désigne le deuxième élément au vu de cette consigne. La somme des pairs est à l’indice 0 et celle des impairs à l’indice 1.

**main.dart · programme Dart**

```dart
List<int> Somme_Paire_Impaire(List<int> nombres) {
  int sommePaire = 0;
  int sommeImpaire = 0;

  for (final n in nombres) {
    if (n % 2 == 0) {
      sommePaire += n;
    } else {
      sommeImpaire += n;
    }
  }

  return [sommePaire, sommeImpaire];
}

void main() {
  final nombres = List<int>.generate(
    20, (index) => index + 1, growable: false,
  );
  final sommes = Somme_Paire_Impaire(nombres);
  print('Somme paire : ' + sommes[0].toString());
  print('Somme impaire : ' + sommes[1].toString());
}
```

Pour les entiers de 1 à 20, le programme affiche **110** pour les pairs et **100** pour les impairs. `growable: false` fixe la taille de la liste d’entrée.

## DS 2024–2025 · Trois widgets centrés

### Exercice 2 · Text, Icon et ElevatedButton

Le `Center` centre la colonne et `MainAxisSize.min` lui donne la hauteur de ses trois enfants. L’action du bouton est libre dans le sujet. Ici, le bouton écrit un message dans la console.

**main.dart · application Flutter**

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Widgets Flutter')),
        body: Center(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text('Bonjour Flutter'),
              const Icon(Icons.star, size: 36),
              ElevatedButton(
                onPressed: () => debugPrint('Bouton appuyé'),
                child: const Text('Cliquer'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

## DS 2025–2026 · Questions et exercice Dart

| Question | Réponse |
| --- | --- |
| 1 · Types d’applications multi-OS | Web mobile/PWA dans le navigateur, hybride avec une interface web embarquée, multiplateforme à rendu dédié comme Flutter. Pour situer ces approches, une application native par OS a une base spécifique à la plateforme. |
| 2 · Structure d’un projet Flutter | `lib/` contient le code Dart, `lib/main.dart` est le point d’entrée, `pubspec.yaml` décrit les dépendances et ressources, `test/` contient les tests, `android/` et `ios/` portent l’intégration aux plateformes. |
| 3 · Scaffold, Center, Row et Text | `Scaffold` structure l’écran. `Center` centre son enfant. `Row` dispose ses enfants horizontalement. `Text` affiche une chaîne. |
| 4 · StatelessWidget et StatefulWidget | Le premier n’a pas d’objet `State` mutable propre. Le second conserve un état dans son objet `State` et utilise `setState` pour demander la reconstruction. |
| 5 · Outils Flutter | Flutter SDK, Dart, Android Studio avec plugins, Android SDK et un appareil ou émulateur. |

### Exercice 1 · Somme des entiers pairs et impairs

Le DS reprend le même exercice Dart que le sujet 2024–2025. La fonction et le `main` ci-dessous correspondent aux deux éléments demandés. La somme des impairs occupe la deuxième case.

**main.dart · programme Dart**

```dart
List<int> Somme_Paire_Impaire(List<int> nombres) {
  int sommePaire = 0;
  int sommeImpaire = 0;

  for (final n in nombres) {
    if (n % 2 == 0) {
      sommePaire += n;
    } else {
      sommeImpaire += n;
    }
  }

  return [sommePaire, sommeImpaire];
}

void main() {
  final nombres = List<int>.generate(
    20, (index) => index + 1, growable: false,
  );
  final sommes = Somme_Paire_Impaire(nombres);
  print('Somme paire : ' + sommes[0].toString());
  print('Somme impaire : ' + sommes[1].toString());
}
```

## DS 2025–2026 · Trois widgets de saisie et d’affichage

### Exercice 2 · TextField, IconButton et ListTile

Les trois widgets sont centrés dans une colonne. Le champ accepte un texte, le bouton est actif et le `ListTile` affiche une ligne. Le sujet demande leur affichage. L’action du bouton ci-dessous se limite à un message dans la console.

**main.dart · application Flutter**

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('Widgets Flutter')),
        body: Center(
          child: Padding(
            padding: const EdgeInsets.all(24),
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                const TextField(
                  decoration: InputDecoration(labelText: 'Votre texte'),
                ),
                IconButton(
                  onPressed: () => debugPrint('Icône appuyée'),
                  icon: const Icon(Icons.check),
                ),
                const ListTile(
                  leading: Icon(Icons.person),
                  title: Text('Étudiant'),
                  subtitle: Text('Exemple de ListTile'),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

## Examen 2025–2026 · PointInteret · Questions corrigées

| Question | Réponse |
| --- | --- |
| 1 · Deux manières de naviguer | Avec une route construite, `Navigator.push` reçoit une `MaterialPageRoute`. Avec des routes nommées, la table `routes` associe les noms aux écrans et `Navigator.pushNamed` ouvre la page. |
| 2 · Deux caractéristiques de Dart | Dart est orienté objet et prend en charge classes et objets. Il permet les fonctions de haut niveau, par exemple `main()`, définies hors d’une classe. |
| 3 · Flutter et Ionic | Flutter emploie Dart et son propre rendu de widgets. Ionic utilise les technologies web et une WebView pour son interface mobile empaquetée. |
| 4 · Intégrer des images | `Image.asset` pour une ressource déclarée dans `pubspec.yaml`, `Image.network` pour une URL, `Image.file` pour un fichier et `Image.memory` pour des octets. |
| 5 · Outils de développement et de test | Flutter SDK avec Dart, Android Studio et ses plugins, Android SDK et un émulateur ou téléphone Android. |

### Exercice · Données et deux écrans

L’accueil saisit et ajoute un point d’intérêt. Le bouton flottant ouvre `Details`, qui affiche la liste. Chaque `ListTile` affiche la désignation, l’adresse, le score et la description. Le code sert à vérifier l’unicité.

Le sujet ne fixe pas le type du code. La solution choisit `String`, ce qui permet de saisir un identifiant comme `P01`. Le score est un `int`, sans règle de plage indiquée dans le sujet. La liste reste en mémoire pendant l’exécution.

### Q1 · Classe PointInteret

**point_interet.dart**

```dart
class PointInteret {
  final String code;
  final String designation;
  final String adresse;
  final int score;
  final String description;

  PointInteret(
    this.code,
    this.designation,
    this.adresse,
    this.score,
    this.description,
  );
}
```

## PointInteret · Point d’entrée et routage (Q2)

Le widget racine est un `StatelessWidget`. Il définit les routes `/` et `/details`. L’état de la liste appartient à `Accueil`.

**main.dart · PointInteret**

```dart
import 'package:flutter/material.dart';
import 'accueil.dart';
import 'details.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      initialRoute: '/',
      routes: {
        '/': (context) => const Accueil(),
        '/details': (context) => const Details(),
      },
    );
  }
}
```

L’écran d’accueil appelle `Navigator.pushNamed` et envoie sa liste via `arguments`. L’écran de détail l’utilise comme source de `ListView.builder`.

## PointInteret · Accueil, saisie et ajout (Q3)

Placez cette partie et la suivante dans le même fichier `accueil.dart`. `ajouter()` vérifie les champs, convertit le score, contrôle l’unicité du code et ajoute le point à la liste.

**accueil.dart · partie 1 sur 2**

```dart
import 'package:flutter/material.dart';
import 'point_interet.dart';

class Accueil extends StatefulWidget {
  const Accueil({super.key});

  @override
  State<Accueil> createState() => _AccueilState();
}

class _AccueilState extends State<Accueil> {
  final points = <PointInteret>[];
  final code = TextEditingController();
  final designation = TextEditingController();
  final adresse = TextEditingController();
  final score = TextEditingController();
  final description = TextEditingController();
  String message = '';

  void ajouter() {
    final identifiant = code.text.trim();
    final nom = designation.text.trim();
    final lieu = adresse.text.trim();
    final note = int.tryParse(score.text.trim());
    final texte = description.text.trim();

    if (identifiant.isEmpty || nom.isEmpty || lieu.isEmpty ||
        note == null || texte.isEmpty) {
      setState(() => message = 'Remplissez les champs avec un score entier.');
      return;
    }

    if (points.any((point) => point.code == identifiant)) {
      setState(() => message = 'Ce code existe déjà.');
      return;
    }

    setState(() {
      points.add(PointInteret(identifiant, nom, lieu, note, texte));
      message = 'Point ajouté.';
    });

    code.clear();
    designation.clear();
    adresse.clear();
    score.clear();
    description.clear();
  }
```

## PointInteret · Accueil, formulaire et bouton flottant (Q3)

**accueil.dart · partie 2 sur 2, à coller après la méthode ajouter**

```dart
  @override
  void dispose() {
    code.dispose();
    designation.dispose();
    adresse.dispose();
    score.dispose();
    description.dispose();
    super.dispose();
  }

  Widget champ(String titre, TextEditingController controller) {
    return TextFormField(
      controller: controller,
      decoration: InputDecoration(labelText: titre),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('PointInteret')),
      body: Form(
        child: ListView(
          padding: const EdgeInsets.all(16),
          children: [
            champ('Code', code),
            champ('Désignation', designation),
            champ('Adresse', adresse),
            TextFormField(
              controller: score,
              keyboardType: const TextInputType.numberWithOptions(
                signed: true,
              ),
              decoration: const InputDecoration(labelText: 'Score'),
            ),
            champ('Description', description),
            ElevatedButton(
              onPressed: ajouter,
              child: const Text('Ajouter'),
            ),
            Text(message),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => Navigator.pushNamed(
          context, '/details', arguments: points,
        ),
        child: const Icon(Icons.list),
      ),
    );
  }
}
```

Le bouton « Ajouter » reste sur l’accueil. Le `FloatingActionButton` ouvre la deuxième interface à tout moment.

## PointInteret · Écran Details et résultats (Q4)

**details.dart · PointInteret**

```dart
import 'package:flutter/material.dart';
import 'point_interet.dart';

class Details extends StatelessWidget {
  const Details({super.key});

  @override
  Widget build(BuildContext context) {
    final points = ModalRoute.of(context)!.settings.arguments
        as List<PointInteret>;

    return Scaffold(
      appBar: AppBar(title: const Text('Points d’intérêt')),
      body: ListView.builder(
        itemCount: points.length,
        itemBuilder: (context, index) {
          final point = points[index];
          final adresse = point.adresse;
          final score = point.score;
          final description = point.description;

          return ListTile(
            title: Text(point.designation),
            subtitle: Text('$adresse - Score : $score\n$description'),
            isThreeLine: true,
          );
        },
      ),
    );
  }
}
```

| Saisie / action | Résultat attendu |
| --- | --- |
| Ajouter P01 avec le score 8 | Ajout d’un point dans la liste |
| Ajouter un deuxième point avec le code P01 | Refus avec le message « Ce code existe déjà. » |
| Saisir un score non entier | Refus de l’ajout |
| Ouvrir la liste avec le bouton flottant | La ligne donne la désignation, l’adresse, le score et la description. Le code sert uniquement à l’identification |