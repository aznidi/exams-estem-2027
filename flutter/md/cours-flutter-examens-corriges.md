# Flutter · Examens corrigés et questions de cours

## Examen 2023–2024 · HotelMang

### Questions de cours

**QS4 : Donner et expliquer deux exemples de gestion des événements en Flutter.**

**Réponse :** `onPressed` exécute la fonction associée à un bouton quand l’utilisateur appuie dessus. `onTap` exécute une fonction lorsqu’un toucher est détecté par un `GestureDetector`.

### Exercice · HotelMang

**Q1 : Donner le code du fichier pubspec.yaml qui montre la dépendance http.**

**Réponse :** `pubspec.yaml`

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.6.0
```

**Q2 : Écrire le programme main et le widget racine MyApp (avec routage).**

**Réponse :** `main.dart`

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

## HotelMang · Accueil et recherche

**Q3 : Écrire le code du widget Accueil qui affiche la liste des hôtels de la catégorie 5 étoiles d’une ville saisie.**

**Réponse :** `accueil.dart`, partie 1 sur 2.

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

## HotelMang · Accueil et affichage de la liste

**Réponse Q3 (suite) :** `accueil.dart`, partie 2 sur 2.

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

## HotelMang · Détails

**Q4 : Écrire le code du widget Details.**

**Réponse :** `details.dart`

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

## DS 2024–2025 · Questions de cours et exercice Dart

**QS1 : Décrire le Framework Flutter.**

**Réponse :** Flutter est un SDK open source de Google pour développer des applications multiplateformes à partir d’une base de code Dart. Son interface est constituée d’un arbre de widgets et Flutter assure leur rendu.

**QS2 : Comparer le Framework Flutter et le Framework Ionic.**

**Réponse :** Les deux permettent le développement multiplateforme. Flutter utilise Dart et rend ses propres widgets. Ionic utilise des technologies web, notamment HTML, CSS et JavaScript, pour afficher l’interface mobile dans une WebView.

**QS3 : Donner et expliquer un concept de la POO non supporté par Dart.**

**Réponse :** Dart ne prend pas en charge l’héritage multiple de classes. Le mot-clé `extends` fait hériter une classe d’une seule superclasse. Une classe peut toutefois implémenter plusieurs interfaces avec `implements`.

**QS4 : Donner les outils nécessaires pour développer un projet Flutter et pour tester le projet Android natif généré.**

**Réponse :** Pour développer, il faut le SDK Flutter avec Dart et Android Studio avec les plugins Flutter et Dart. Pour compiler et tester sous Android, il faut le SDK Android et un émulateur Android ou un téléphone Android en mode débogage.

### Exercice 1 · Langage de programmation Dart

**Question : Écrire une fonction Somme_Paire_Impaire qui reçoit une liste fixe de 20 nombres de type int et retourne une liste de deux entiers contenant la somme des pairs et la somme des impairs. Écrire la fonction de haut niveau main qui définit la liste, appelle la fonction et affiche les deux sommes.**

**Réponse :** `main.dart`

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

## DS 2024–2025 · Widgets Flutter

**Exercice 2 : Écrire une application Flutter pour afficher au centre et en colonne les trois widgets suivants : Text, Icon et ElevatedButton.**

**Réponse :** `main.dart`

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

## DS 2025–2026 · Questions de cours

**Q1 : Donner et expliquer brièvement les types des applications mobile multi-OS.**

**Réponse :** Une application web mobile s’exécute dans le navigateur. Une application hybride embarque une interface web dans une application mobile, comme Ionic. Une application multiplateforme avec rendu natif ou dédié partage une base de code et fournit une interface mobile, comme React Native ou Flutter.

**Q2 : Donner et expliquer la structure d’un projet Flutter.**

**Réponse :** `lib/` contient le code Dart et `lib/main.dart` est le point d’entrée. `pubspec.yaml` déclare les dépendances et les ressources. `android/`, `ios/` et `web/` contiennent les fichiers propres aux plateformes. `test/` contient les tests.

**Q3 : Expliquer les notions suivantes en Flutter : Scaffold, Center, Row et Text.**

**Réponse :** `Scaffold` fournit la structure d’une page. `Center` centre son enfant. `Row` aligne ses enfants horizontalement. `Text` affiche une chaîne de caractères.

**Q4 : Comparer les widgets types StatelessWidget et StatefulWidget.**

**Réponse :** Un `StatelessWidget` ne possède pas d’état mutable propre. Un `StatefulWidget` conserve les données modifiables dans un objet `State`. L’appel à `setState` demande la reconstruction du widget après une modification.

### Exercice 1 · Langage de programmation Dart

**Réponse :** Voir l’exercice 1 du DS 2024–2025, `Somme_Paire_Impaire`.

## DS 2025–2026 · Widgets Flutter

**Exercice 2 : Écrire une application Flutter pour afficher au centre d’une page les trois widgets suivants : TextField, IconButton et ListTile.**

**Réponse :** `main.dart`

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

## Examen 2025–2026 · PointInteret

### Questions de cours

**Q1 : Citer et expliquer les deux manières de routage et navigation offerts par Flutter.**

**Réponse :** En navigation directe (*Route Transition*), `Navigator.push` reçoit une route, par exemple une `MaterialPageRoute` construite avec le widget cible. En navigation nommée (*Named Route*), les écrans sont associés à des noms dans `MaterialApp.routes`, puis `Navigator.pushNamed` ouvre la route par son nom. `Navigator.pop` permet le retour.

**Q2 : Donner et expliquer deux spécifications du langage Dart.**

**Réponse :** Dart est orienté objet. Il regroupe les données et les méthodes dans des classes dont on crée des objets. Il prend aussi en charge les fonctions de haut niveau, déclarées directement dans un fichier Dart, comme la fonction `main()`.

**Q4 : Expliquer les manières pour intégrer les images en Flutter.**

**Réponse :** `Image.asset` charge une ressource déclarée dans `pubspec.yaml`. `Image.network` charge une image par son URL. `Image.file` affiche un fichier local et `Image.memory` affiche des octets déjà chargés. Le constructeur `Image` peut aussi recevoir un `ImageProvider`.

### Exercice · PointInteret

**Q1 : Écrire le code de la classe PointInteret (les variables et les constructeurs).**

**Réponse :** `point_interet.dart`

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

## PointInteret · Point d’entrée et routage

**Q2 : Écrire le programme main et le widget racine MyApp (avec routage).**

**Réponse :** `main.dart`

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

## PointInteret · Accueil et ajout

**Q3 : Écrire le code du widget Accueil.**

**Réponse :** `accueil.dart`, partie 1 sur 2.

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

## PointInteret · Formulaire et bouton flottant

**Réponse Q3 (suite) :** `accueil.dart`, partie 2 sur 2.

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

## PointInteret · Détails

**Q4 : Écrire le code du widget Details (qui affiche la liste des points d’intérêt).**

**Réponse :** `details.dart`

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

## Questions générales · Flutter et environnement

**Q1 : Qu’est-ce que Flutter et comment fonctionne-t-il ?**

**Réponse :** Flutter est un SDK open source multiplateforme qui utilise Dart. Les widgets sont organisés en arbre sous un widget racine. Le moteur de Flutter assure leur rendu, et l’intégration à la plateforme donne accès aux fonctions de l’appareil.

**Q2 : Quelles sont les couches de l’architecture Flutter ?**

**Réponse :** L’interface utilise des composants comme Material ou Cupertino, puis les widgets et la couche de rendu. Le moteur et l’intégration à la plateforme prennent en charge le rendu et l’accès aux services du système.

**Q3 : Quelle différence entre une application native, hybride et multiplateforme ?**

**Réponse :** Une application native par OS utilise les outils de sa plateforme. Une application hybride utilise une interface web embarquée. Une application multiplateforme partage une base de code entre plusieurs cibles. Flutter utilise Dart et son moteur de rendu, tandis qu’Ionic utilise une interface web.

**Q4 : Quels outils permettent de développer et de tester sous Android ?**

**Réponse :** Le SDK Flutter inclut Dart. Android Studio et ses plugins servent au développement. Le SDK Android sert à compiler, et un émulateur ou un téléphone en mode débogage sert à tester.

**Q5 : Quels sont les fichiers et dossiers principaux d’un projet Flutter ?**

**Réponse :** `lib/main.dart` est le point d’entrée et `lib/` contient le code. `pubspec.yaml` déclare les dépendances et ressources. Les répertoires `android/`, `ios/` et `web/` contiennent les fichiers des plateformes. `test/` contient les tests.

**Q6 : À quoi servent flutter doctor, flutter pub get et flutter run ?**

**Réponse :** `flutter doctor` contrôle l’environnement. `flutter pub get` récupère les dépendances. `flutter run` lance l’application sur l’appareil sélectionné.

**Q7 : À quoi sert le hot reload ?**

**Réponse :** Il applique des modifications de code pendant le développement et reconstruit l’interface en conservant généralement l’état courant.

## Questions générales · Langage Dart

**Q1 : Quelles sont les caractéristiques principales de Dart ?**

**Réponse :** Dart est un langage open source, structuré et orienté objet, de syntaxe proche du C. Il est typé et peut inférer le type d’une variable. Il permet aussi de déclarer des fonctions hors d’une classe.

**Q2 : Quel est le rôle de main() et de runApp() ?**

**Réponse :** `main()` est le point d’entrée. Dans Flutter, `runApp()` reçoit le widget racine de l’application.

**Q3 : Comment représenter un ensemble de valeurs ou un objet à clés ?**

**Réponse :** `List<T>` contient une suite ordonnée de valeurs. `Map<K,V>` associe des clés à des valeurs. Une liste de taille fixe s’obtient avec `List<int>.filled(20, 0)` ou avec `List.generate(..., growable: false)`.

**Q4 : Comment tester la parité d’un entier et lire un nombre saisi ?**

**Réponse :** Un entier est pair si `n % 2 == 0`. `int.tryParse(texte)` renvoie l’entier si la conversion réussit, ou `null` si le texte est invalide.

**Q5 : Dart permet-il l’héritage multiple de classes ?**

**Réponse :** Dart applique l’héritage simple avec `extends`. Une classe peut implémenter plusieurs interfaces avec `implements` et réutiliser du comportement à l’aide de mixins.

**Q6 : Peut-on surcharger les méthodes ou les constructeurs par signature ?**

**Réponse :** Deux méthodes ou constructeurs de même nom ne peuvent pas être différenciés par leurs seuls paramètres. Dart propose des paramètres optionnels et des constructeurs nommés. Une méthode héritée peut être redéfinie avec `@override`. Certains opérateurs peuvent aussi être redéfinis.

**Q7 : Quelle différence entre les modes JIT et AOT dans Flutter mobile ?**

**Réponse :** Le JIT compile pendant l’exécution en développement. L’AOT compile à l’avance pour la version de production.

## Questions générales · Widgets, état et événements

**Q1 : Qu’est-ce qu’un widget et quel est le rôle de build() ?**

**Réponse :** Un widget décrit une partie de l’interface ou sa mise en page. `build()` retourne l’arbre de widgets à afficher pour cet écran ou composant.

**Q2 : Quel est le rôle de MaterialApp et Scaffold ?**

**Réponse :** `MaterialApp` configure l’application, son thème et ses routes. `Scaffold` structure une page avec notamment `appBar`, `body` et `floatingActionButton`.

**Q3 : Quel est le rôle de Center, Row, Column et Expanded ?**

**Réponse :** `Center` centre son enfant. `Row` place ses enfants horizontalement et `Column` les place verticalement. `Expanded` affecte à un enfant l’espace restant dans un `Row` ou une `Column`.

**Q4 : Quels widgets servent à afficher, saisir ou déclencher une action ?**

**Réponse :** `Text` affiche une chaîne, `Icon` une icône et `TextField` une zone de saisie. `ElevatedButton` et `IconButton` déclenchent leur fonction `onPressed`. `Slider` sélectionne une valeur et appelle `onChanged`.

**Q5 : Comment choisir entre StatelessWidget et StatefulWidget ?**

**Réponse :** `StatelessWidget` convient à un widget sans état mutable propre. Pour un compteur, une saisie ou une liste qui change, `StatefulWidget` utilise un objet `State` et `setState` demande la reconstruction.

**Q6 : Comment afficher une liste et sélectionner un élément ?**

**Réponse :** `ListView.builder` construit les lignes à partir du nombre d’éléments et de leur indice. `ListTile` représente une ligne et `onTap` gère sa sélection.

**Q7 : Comment gérer les événements de l’utilisateur ?**

**Réponse :** Le widget reçoit une fonction appelée lors de l’événement, par exemple `onPressed` pour un bouton et `onChanged` pour un champ. `GestureDetector` détecte notamment un toucher avec `onTap`, un appui long avec `onLongPress` ou un déplacement avec `onPanUpdate`.

## Questions générales · Navigation, images, réseau et animation

**Q1 : Quels sont les deux modes de navigation ?**

**Réponse :** `Navigator.push` ouvre une route construite avec le widget cible. `Navigator.pushNamed` ouvre un écran enregistré sous un nom dans `routes`. `Navigator.pop` ferme la route courante.

**Q2 : Comment transmettre un objet à une page ?**

**Réponse :** Avec une route directe, on transmet l’objet au constructeur de l’écran. Avec une route nommée, on le passe dans `arguments` et on le récupère via `ModalRoute.of(context)!.settings.arguments`.

**Q3 : Comment afficher une image selon sa source ?**

**Réponse :** `Image.asset` utilise une ressource du projet, `Image.network` une URL, `Image.file` un fichier local et `Image.memory` des octets. Les ressources livrées avec l’application sont déclarées sous `flutter: assets:` dans `pubspec.yaml`.

**Q4 : Comment consommer une API REST qui renvoie du JSON ?**

**Réponse :** On déclare `http` dans `pubspec.yaml`, construit l’URI, attend `http.get` et contrôle le statut HTTP. `jsonDecode` convertit le corps en objets Dart, puis `setState` actualise l’affichage.

**Q5 : Comment lire une entrée d’un formulaire et actualiser une liste ?**

**Réponse :** Un `TextEditingController` permet de lire le texte saisi. On valide les champs, crée l’objet, puis l’ajoute à la liste dans `setState`. Les contrôleurs sont libérés dans `dispose()`.

**Q6 : Quel est le rôle de Animation et Tween en Flutter ?**

**Réponse :** `Animation<T>` fournit une valeur qui varie dans le temps. `Tween<T>` définit l’interpolation entre une valeur de début et une valeur de fin, par exemple pour animer un déplacement ou une couleur.