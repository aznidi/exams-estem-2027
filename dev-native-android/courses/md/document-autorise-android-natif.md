# Développement Android natif · Java et XML

## Corrigé 2025–2026 · Projet et notions de base

**Q1 : Décrire la structure d’un projet Android Studio avec menu et ressources vidéo.**

**Réponse :** Le module `app` contient les activités Java dans `src/main/java`, la déclaration de l’application dans `src/main/AndroidManifest.xml` et les ressources dans `src/main/res`. Les écrans XML sont placés dans `res/layout`, le menu dans `res/menu` et les fichiers vidéo intégrés dans `res/raw`. Le code retrouve ces éléments grâce aux identifiants générés dans `R`, par exemple `R.menu.menu` et `R.raw.film`.

**Q2 : À quoi servent XML, Java et Gradle dans un projet Android ?**

**Réponse :** XML décrit les interfaces, menus, ressources et paramètres déclaratifs. Java programme le comportement de l’application, comme la validation d’un formulaire ou l’ouverture d’un écran au clic. Gradle orchestre la construction du projet. Il résout les dépendances, applique la configuration du module et exécute les tâches de compilation et d’empaquetage.

**Q3 : À quoi sert AndroidManifest.xml ?**

**Réponse :** Le manifeste fournit à Android les informations nécessaires pour installer et lancer l’application. Il déclare notamment ses composants, les permissions requises, le nom et l’icône. Le filtre `MAIN` et `LAUNCHER` désigne l’activité accessible depuis l’icône.

**Q4 : Expliquer findViewById, raw, CardView, AVD et Intent.**

| Terme | Réponse |
| --- | --- |
| `findViewById()` | La méthode recherche dans la hiérarchie chargée une vue portant l’identifiant demandé. Dans une activité, elle s’appelle après `setContentView` pour accéder au widget et lui associer un traitement. |
| `raw` | Le répertoire `res/raw` contient des fichiers dont l’application utilise le contenu, comme un MP3 ou un MP4. Le fichier `film.mp4` est identifié par `R.raw.film`. |
| `CardView` | C’est un conteneur visuel qui regroupe plusieurs vues dans une carte, par exemple une image et un titre. On peut configurer les coins et l’élévation de la carte. |
| AVD | Un *Android Virtual Device* est la configuration d’un appareil Android virtuel, avec notamment un modèle et une image système. L’émulateur l’utilise pour exécuter et tester l’application. |
| Intent | Un `Intent` décrit une action à demander à Android. Il peut désigner une activité précise ou une action à résoudre, et transporter des données au moyen d’extras. |

## Corrigé 2025–2026 · Icône, vidéo et menu

**Q5 : Décrire les étapes d’intégration d’une icône.**

**Réponse :** Dans Android Studio, ouvrir `New > Image Asset`, choisir une icône de lancement et sélectionner l’image. Générer les ressources `mipmap`, puis faire référencer la ressource par `android:icon="@mipmap/ic_estem"` dans la balise `application`. Si le manifeste déclare `android:roundIcon`, mettre également sa référence à jour.

**Q6 : Rappeler les étapes pour intégrer une vidéo avec MediaController.**

**Réponse :** Placer `film.mp4` dans `res/raw`, ajouter une `VideoView` au layout et la récupérer après `setContentView`. Construire l’URI de la ressource, l’affecter avec `setVideoURI`, puis rattacher un `MediaController` à la vue avec `setAnchorView` et `setMediaController`. Lancer la lecture avec `start`. La correction détaillée du code figure à la Q9 du sujet 2026–2027.

**Q7 : Décrire comment intégrer un menu.**

**Réponse :** Déclarer les éléments dans un fichier XML de `res/menu`, chacun avec un identifiant et un titre. Dans l’activité dotée d’une ActionBar ou d’une Toolbar configurée, charger ce fichier dans `onCreateOptionsMenu` avec `getMenuInflater().inflate(...)`. Dans `onOptionsItemSelected`, comparer l’identifiant de l’élément sélectionné, exécuter son action et retourner `true` quand le clic est traité.

## Corrigé 2025–2026 · Corrections de code

**Q8 : Corriger et interpréter le code qui envoie le texte de e1.**

**Réponse :** Le bouton est de type `Button` et reçoit un `setOnClickListener`. L’intention prend d’abord le contexte, puis la classe cible. Il faut ajouter le texte sous la clé `key` avant de lancer la deuxième activité. Le code se place après `setContentView`.

```java
Button b2 = findViewById(R.id.b2);
b2.setOnClickListener(v -> {
    Intent i = new Intent(MainActivity.this, MainActivity2.class);
    i.putExtra("key", e1.getText().toString());
    startActivity(i);
});
```

**Q9 : Compléter et interpréter l’addition des deux valeurs saisies.**

**Réponse :** `getText().toString()` récupère le texte des champs. `Integer.parseInt` le convertit en entier pour calculer une somme numérique. `String.valueOf` transforme ensuite le résultat en texte affichable. Les deux champs doivent contenir des entiers valides.

```java
String v1 = e1.getText().toString();
String v2 = e2.getText().toString();
int v3 = Integer.parseInt(v1) + Integer.parseInt(v2);
t4.setText(String.valueOf(v3));
```

**Q10 : Corriger et interpréter la lecture audio au clic.**

**Réponse :** Un bouton utilise `setOnClickListener`. Le lecteur est préparé par `MediaPlayer.create`, puis la méthode `start` est appelée sur l’instance créée. Pour ce son court, le lecteur est libéré à la fin. La gestion des clics répétés est traitée à la Q7 du sujet 2026–2027.

```java
b2.setOnClickListener(v -> {
    MediaPlayer lecteur = MediaPlayer.create(MainActivity.this, R.raw.file);
    if (lecteur != null) {
        lecteur.setOnCompletionListener(mp -> mp.release());
        lecteur.start();
    }
});
```

## Corrigé 2026–2027 · Manifeste et envoi du texte

**Q1 : Pourquoi l’application s’arrête-t-elle ?**

**Réponse :** L’exception `ActivityNotFoundException` indique qu’Android ne trouve pas la cible de l’intention dans les activités déclarées. Il faut ajouter `.MainActivity2` sous `application` et vérifier le nom de sa classe. Le manifeste montré dans le sujet place aussi la permission INTERNET sous `application`. Elle doit être placée directement sous `manifest`. L’icône stockée dans `mipmap` doit être référencée par `@mipmap/ic_estem`.

**Q2 : Comment faire de MainActivity2 le premier écran ?**

**Réponse :** Déplacer le filtre `MAIN` et `LAUNCHER` dans la déclaration de `.MainActivity2`, puis retirer ce filtre de `.MainActivity`. Avec le `targetSdk` 34 du sujet, l’activité de lancement doit déclarer `android:exported="true"`. Une activité interne peut rester déclarée avec `android:exported="false"`.

```xml
<uses-permission android:name="android.permission.INTERNET" />
<application android:icon="@mipmap/ic_estem"
             android:label="Galerie ESTEM">
    <activity android:name=".MainActivity" android:exported="false" />
    <activity android:name=".MainActivity2" android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

**Q3 : Pourquoi « Logo ESTEM.png » et « Film-1.mp4 » ne compilent-ils pas ?**

**Réponse :** Le nom d’une ressource de fichier doit utiliser des lettres minuscules, des chiffres et des underscores. Il faut retirer les majuscules, l’espace et le tiret. Les noms corrects sont par exemple `logo_estem.png` et `film_1.mp4`. Dans le code, les identifiants s’écrivent sans l’extension.

**Q4 : Trouver et corriger les erreurs dans l’envoi du texte.**

**Réponse :** Utiliser la déclaration et le traitement du bouton de la Q8 du sujet 2025–2026. Les points décisifs sont la cohérence avec l’identifiant `b2`, le constructeur `new Intent(MainActivity.this, MainActivity2.class)` et l’ajout de l’extra avant `startActivity(i)`.

**Q5 : Pourquoi aucun message n’apparaît et l’activité s’ouvre-t-elle ?**

**Réponse :** `==` compare les références des chaînes, `makeText` construit le Toast et l’exécution poursuit ensuite le lancement. Le test doit vérifier le contenu, appeler `show()` et quitter le traitement avec `return`. Ce bloc se place au début du listener, avant la création de l’intention.

```java
String texte = e1.getText().toString().trim();
if (texte.isEmpty()) {
    Toast.makeText(MainActivity.this, "Texte vide", Toast.LENGTH_SHORT).show();
    return;
}
```

## Corrigé 2026–2027 · Audio aux Q6 à Q8

**Q6 : Corriger le code audio. Que mettre à la place de context ?**

**Réponse :** Utiliser `MainActivity.this` comme contexte dans le listener. Le branchement du bouton se fait avec `setOnClickListener` et la lecture avec `mediaPlayer.start()`. La Q10 du sujet 2025–2026 montre la correction d’un déclenchement simple. Le code ci-dessous réunit la lecture et la pause pour traiter les clics suivants.

**Q7 : Que se passe-t-il après cinq clics avec le code initial ?**

**Réponse :** Après correction de la syntaxe, chaque clic crée un nouveau lecteur. Plusieurs sons peuvent donc se superposer si le précédent joue encore. Les lecteurs créés et jamais libérés gardent aussi des ressources. Il faut conserver un seul `MediaPlayer` et le libérer au moment prévu.

**Q8 : Pourquoi le bouton plante-t-il après une pause ?**

**Réponse :** `stop()` place le lecteur dans l’état arrêté, qui exige une nouvelle préparation avant `start()`. Pour reprendre au même point, utiliser `pause()` puis `start()`. Le lecteur est créé une seule fois dans `onCreate` et libéré quand l’activité est détruite.

```java
private MediaPlayer mp;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    Button b2 = findViewById(R.id.b2);
    mp = MediaPlayer.create(this, R.raw.file);
    b2.setOnClickListener(v -> {
        if (mp == null) return;
        if (mp.isPlaying()) {
            mp.pause();
            b2.setText("Lecture");
        } else {
            mp.start();
            b2.setText("Pause");
        }
    });
}

@Override
protected void onDestroy() {
    if (mp != null) {
        mp.release();
        mp = null;
    }
    super.onDestroy();
}
```

## Corrigé 2026–2027 · Vidéo à la Q9

**Q9 : Corriger la lecture de film.mp4, avec messages de fin et d’erreur.**

**Réponse :** `"R.raw.film"` est une chaîne littérale qui ne désigne aucun fichier lisible. Il faut construire une URI `android.resource://` à partir du nom du package et de l’identifiant entier `R.raw.film`. Le contrôleur a besoin d’un contexte et doit être rattaché à la `VideoView`. Dans le listener d’erreur, `show()` affiche le message et `true` indique que l’erreur a été traitée.

```java
VideoView vv = findViewById(R.id.vv);
Uri uri = Uri.parse("android.resource://" + getPackageName() + "/" + R.raw.film);
MediaController mc = new MediaController(this);
mc.setAnchorView(vv);
vv.setMediaController(mc);

vv.setOnCompletionListener(mp ->
    Toast.makeText(this, "Lecture terminée", Toast.LENGTH_SHORT).show()
);
vv.setOnErrorListener((mp, what, extra) -> {
    Toast.makeText(this, "Vidéo illisible", Toast.LENGTH_SHORT).show();
    return true;
});
vv.setVideoURI(uri);
vv.start();
```

## Corrigé 2026–2027 · Liste d’actions aux Q10 à Q12

**Q10 : Pourquoi la liste ne s’affiche-t-elle pas ?**

**Réponse :** Le code crée un `ArrayAdapter`, mais la liste ne l’utilise que si on le transmet à `lv.setAdapter(ad)`. Le layout de ligne intégré est `android.R.layout.simple_list_item_1`.

**Q11 : Pourquoi Logo ouvre-t-il aussi VideoActivity et Site web échoue-t-il ?**

**Réponse :** Dans le code du sujet, le cas qui ouvre l’image n’a pas de `break` et enchaîne donc sur la vidéo. Il faut d’abord aligner les cas sur les positions réelles, qui vont de 0 à 3. La dernière ligne ne peut pas atteindre `case 4`. Une intention Web se construit avec `ACTION_VIEW` et une URI produite par `Uri.parse`.

**Q12 : Trouver et corriger les autres erreurs.**

**Réponse :** Utiliser `setOnItemClickListener` et la position reçue dans le callback. Employer le contexte de l’activité, conserver la même clé `img` des deux côtés et passer l’identifiant de ressource comme entier. Déclarer le champ MediaPlayer hymne dans l’activité et le libérer dans onDestroy selon le modèle de la Q8.

```java
ListView lv = findViewById(R.id.lv);
String[] items = {"Logo", "Vidéo", "Hymne", "Site web"};
ArrayAdapter<String> ad = new ArrayAdapter<>(
        this, android.R.layout.simple_list_item_1, items);
lv.setAdapter(ad);
hymne = MediaPlayer.create(this, R.raw.hymne);

lv.setOnItemClickListener((parent, view, pos, id) -> {
    switch (pos) {
        case 0:
            Intent image = new Intent(this, ImageActivity.class);
            image.putExtra("img", R.drawable.logo_estem);
            startActivity(image);
            break;
        case 1:
            startActivity(new Intent(this, VideoActivity.class));
            break;
        case 2:
            if (hymne != null && !hymne.isPlaying()) hymne.start();
            break;
        case 3:
            Uri site = Uri.parse("https://www.estem.ma");
            startActivity(new Intent(Intent.ACTION_VIEW, site));
            break;
    }
});
```

## Corrigé 2026–2027 · ImageActivity, activité vidéo et icône

**Q13 : Trouver et corriger les erreurs dans ImageActivity.**

**Réponse :** Charger `activity_image` avant de chercher l’`ImageView`. Lire l’extra sous la clé `img` utilisée à l’envoi et fournir une valeur par défaut à `getIntExtra`. `setImageResource` reçoit l’identifiant entier récupéré.

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_image);
    ImageView img = findViewById(R.id.img);
    int res = getIntent().getIntExtra("img", R.drawable.logo_estem);
    img.setImageResource(res);
}
```

**Q14 : Comment ajouter VideoActivity dans Android Studio ?**

**Réponse :** Créer une `Empty Views Activity` en Java et la nommer `VideoActivity`. Vérifier la création de sa classe et de son layout, ainsi que sa déclaration dans le manifeste. Ajouter une `VideoView` au layout, charger la vidéo avec le traitement de la Q9 et ouvrir l’écran par une intention explicite.

**Q15 : Comment remplacer l’icône de l’application par le logo de l’école ?**

**Réponse :** Générer les icônes de lancement depuis le logo avec `New > Image Asset`. Vérifier les références `android:icon` et, s’il est déclaré, `android:roundIcon` dans la balise `application`. Après reconstruction du projet, vérifier l’icône dans le lanceur Android.

## TP 1 · Projet Java/XML et premiers widgets

**Question : Comment faire réagir un bouton sur un écran XML ?**

**Réponse :** Le layout décrit la disposition et les identifiants de ses widgets. Dans `onCreate`, on charge le layout, on récupère les widgets, puis on relie le bouton à son traitement. Dans un `ConstraintLayout`, chaque widget doit disposer de contraintes horizontales et verticales pour que sa position soit définie à l’exécution. Avec un `LinearLayout` vertical, les widgets sont disposés les uns sous les autres.

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent" android:layout_height="match_parent"
    android:orientation="vertical" android:padding="16dp">
    <EditText android:id="@+id/t1" android:layout_width="match_parent"
        android:layout_height="wrap_content" android:inputType="text" />
    <Button android:id="@+id/b1" android:layout_width="wrap_content"
        android:layout_height="wrap_content" android:text="Action" />
    <TextView android:id="@+id/t2" android:layout_width="match_parent"
        android:layout_height="wrap_content" />
</LinearLayout>
```

```java
setContentView(R.layout.activity_main);
EditText t1 = findViewById(R.id.t1);
TextView t2 = findViewById(R.id.t2);
Button b1 = findViewById(R.id.b1);
b1.setOnClickListener(v -> t2.setText(t1.getText().toString()));
```

**Application à l’atelier :** Pour afficher un message fixe, remplacer la valeur passée à `setText` par `"Bonsoir"`. Pour effacer la saisie, utiliser `t1.setText("")` dans le listener du bouton Effacer. Pour afficher le nombre de caractères dans un troisième champ, convertir `t1.getText().length()` avec `String.valueOf`.

## TP · Analyse de texte et saisie numérique

**Question : Comment analyser le texte et réinitialiser les résultats ?**

**Réponse :** On lit la saisie une seule fois. On compte ses caractères avec `length`, puis ses mots après avoir retiré les espaces de début et de fin. Si le texte nettoyé est vide, le résultat vaut zéro. Une boucle parcourt les caractères pour compter les voyelles de l’exercice. Le bouton Effacer vide la saisie et remet les trois résultats à zéro.

```java
btn_submit.setOnClickListener(v -> {
    String texte = form_input.getText().toString();
    String propre = texte.trim();
    int mots = propre.isEmpty() ? 0 : propre.split("\\s+").length;
    int voyelles = 0;
    for (int i = 0; i < texte.length(); i++) {
        char c = Character.toLowerCase(texte.charAt(i));
        if ("aeiouy".indexOf(c) >= 0) {
            voyelles++;
        }
    }
    txt_char_value.setText(String.valueOf(texte.length()));
    txt_word_value.setText(String.valueOf(mots));
    txt_vowel_value.setText(String.valueOf(voyelles));
});
btn_clear.setOnClickListener(v -> {
    form_input.setText("");
    txt_char_value.setText("0");
    txt_word_value.setText("0");
    txt_vowel_value.setText("0");
});
```

**Vérification :** Avec `Bonjour Amal`, on obtient 12 caractères, 2 mots et 5 voyelles selon la convention du TP, qui retient a, e, i, o, u et y. Pour la calculatrice, la Q9 du sujet 2025–2026 donne l’addition. Dans une application, un `try/catch` sur `NumberFormatException` permet d’afficher un message si un champ est vide ou invalide.

## TP · Application multi-activités

**Question : Comment faire passer un formulaire à une seconde activité ?**

**Réponse :** Une intention explicite nomme la classe à ouvrir. Elle transporte les champs sous des clés stables avec `putExtra`. Dans l’activité cible, `getIntent()` donne accès à l’intention reçue et `getStringExtra` lit chaque valeur. Les deux écrans doivent utiliser les mêmes clés et les activités doivent figurer dans le manifeste.

```java
// Écran du formulaire : dans le listener du bouton
Intent i = new Intent(this, ThirdActivity.class);
i.putExtra("nom", etNom.getText().toString());
i.putExtra("prenom", etPrenom.getText().toString());
i.putExtra("email", etEmail.getText().toString());
startActivity(i);

// ThirdActivity : dans onCreate, après setContentView
Intent recu = getIntent();
TextView resume = findViewById(R.id.resume);
resume.setText(recu.getStringExtra("prenom") + " "
        + recu.getStringExtra("nom") + "\n" + recu.getStringExtra("email"));
findViewById(R.id.btnRetour).setOnClickListener(v -> finish());
```

**Question : Quelle différence entre un Intent explicite et un Intent implicite ?**

**Réponse :** L’intention explicite désigne une classe, comme `ThirdActivity.class`. L’intention implicite décrit une action et des données, par exemple ouvrir une URL avec `ACTION_VIEW`. Android recherche alors une application capable de la traiter. En l’absence d’application compatible, on peut intercepter `ActivityNotFoundException` et afficher un message.

**Retour.** `finish()` ferme l’écran courant et retrouve l’écran précédent s’il est encore dans la pile. Pour une application à trois activités, on applique la même démarche à chaque transition. La déclaration de l’écran de départ figure à la Q2 du sujet 2026–2027.

## TP · Toasts, dialogues et notifications

**Question : Quel message utiliser selon l’interaction attendue ?**

**Réponse :** Un Toast affiche brièvement une information et ne demande aucune action. Un `AlertDialog` reste à l’écran pour permettre de confirmer, d’annuler ou de saisir une valeur. Une notification système apparaît dans le volet de notifications et peut rester accessible en dehors de l’écran courant. Elle utilise un canal à partir d’Android 8 et requiert, dans le cas normal, l’autorisation `POST_NOTIFICATIONS` à partir d’Android 13.

```java
btnToastShort.setOnClickListener(v ->
    Toast.makeText(this, "Message court", Toast.LENGTH_SHORT).show());
btnToastLong.setOnClickListener(v ->
    Toast.makeText(this, "Message long", Toast.LENGTH_LONG).show());

btnDialogOne.setOnClickListener(v ->
    new AlertDialog.Builder(this).setMessage("Information")
        .setPositiveButton("OK", null).show());

btnDialogTwo.setOnClickListener(v ->
    new AlertDialog.Builder(this).setMessage("Confirmer ?")
        .setPositiveButton("Oui", (d, n) -> resultat.setText("Confirmé"))
        .setNegativeButton("Non", null).show());

btnDialogThreeInp.setOnClickListener(v -> {
    EditText saisie = new EditText(this);
    new AlertDialog.Builder(this)
        .setTitle("Votre nom")
        .setView(saisie)
        .setPositiveButton("Valider",
            (d, n) -> resultat.setText(saisie.getText().toString()))
        .setNegativeButton("Annuler", null)
        .setNeutralButton("Ignorer", null)
        .show();
});
```

**Application à l’atelier :** Les cinq traitements reprennent les cinq boutons de l’activité `Notification`. Dans une `AppCompatActivity`, on peut utiliser `androidx.appcompat.app.AlertDialog`. Le contexte de l’activité permet au dialogue de s’afficher dans sa fenêtre.

## TP · ListView, GridView et Spinner

**Question : Quel est le rôle de l’adaptateur ?**

**Réponse :** L’adaptateur fait le lien entre la collection et les vues affichées. Il fournit le nombre d’éléments et la façon de présenter chacun d’eux. La `ListView` affiche les éléments dans une liste verticale, le `GridView` les affiche en colonnes et le `Spinner` permet de sélectionner un élément dans une liste déroulante.

```java
ArrayList<String> villes = new ArrayList<>(
        Arrays.asList("Casablanca", "Rabat", "Fès"));
ArrayAdapter<String> ad = new ArrayAdapter<>(
        this, android.R.layout.simple_list_item_1, villes);
list.setAdapter(ad);
list.setOnItemClickListener((parent, view, position, id) ->
    Toast.makeText(this, ad.getItem(position), Toast.LENGTH_SHORT).show());

// Pour un GridView, conserver le principe et fixer le nombre de colonnes.
grid.setNumColumns(2);
grid.setAdapter(ad);

// Pour un Spinner, utiliser les layouts de sélection et de déroulement.
ArrayAdapter<String> choix = new ArrayAdapter<>(
        this, android.R.layout.simple_spinner_item, villes);
choix.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
spinner.setAdapter(choix);
```

**Application à l’atelier :** Les trois valeurs illustrent le branchement. L’atelier demande au moins 20 villes pour la liste et 40 pour la grille. Pour lire le choix du Spinner, appeler `spinner.getSelectedItem()` ou installer `setOnItemSelectedListener` lorsque le changement doit déclencher un traitement.

## TP · Liste personnalisée et modification des éléments

**Question : Comment afficher une image et un libellé par élément ?**

**Réponse :** On crée un objet métier contenant les données de la ligne, puis un layout avec une `ImageView` et une `TextView`. Un adaptateur personnalisé redéfinit `getView`. Il crée une ligne quand aucune vue n’est disponible, puis renseigne tous les champs pour l’élément demandé. Le réemploi de la vue évite de reconstruire chaque ligne lors du défilement.

```java
@Override
public View getView(int position, View row, ViewGroup parent) {
    if (row == null) {
        row = LayoutInflater.from(getContext())
                .inflate(R.layout.item_animal, parent, false);
    }
    AnimalList animal = getItem(position);
    ImageView image = row.findViewById(R.id.imgAnimal);
    TextView nom = row.findViewById(R.id.tvAnimalName);
    image.setImageResource(animal.getImageResId());
    nom.setText(animal.getNom());
    return row;
}
```

**Question : Comment ajouter, modifier ou supprimer un élément depuis un dialogue ?**

**Réponse :** Le dialogue recueille la nouvelle valeur ou confirme la suppression. Au clic sur Valider, on modifie la liste utilisée par l’adaptateur et on appelle `notifyDataSetChanged()`. Pour une modification ou une suppression, la position provient de l’élément sélectionné.

```java
EditText saisie = new EditText(this);
new AlertDialog.Builder(this).setTitle("Ajouter une ville").setView(saisie)
    .setPositiveButton("Ajouter", (d, n) -> {
        String ville = saisie.getText().toString().trim();
        if (!ville.isEmpty()) {
            villes.add(ville);
            ad.notifyDataSetChanged();
        }
    }).setNegativeButton("Annuler", null).show();
// Modification : villes.set(position, nouveauNom).
// Suppression : villes.remove(position), puis notifier l'adaptateur.
```

## TP · Images, CardView et détail d’un animal

**Question : Comment passer de la carte d’un animal à son écran de détail ?**

**Réponse :** L’atelier place une image et un titre dans un conteneur vertical à l’intérieur d’une `CardView`. La carte déclenche une intention explicite pour ouvrir l’écran de détail. L’intention transporte le nom et les identifiants des ressources graphiques et sonores. L’écran cible les lit après avoir chargé son layout.

```xml
<androidx.cardview.widget.CardView
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent" android:layout_height="wrap_content"
    app:cardCornerRadius="20dp" app:cardElevation="6dp">
    <LinearLayout android:layout_width="match_parent"
        android:layout_height="wrap_content" android:orientation="vertical">
        <ImageView android:layout_width="match_parent" android:layout_height="120dp"
            android:src="@drawable/chat" android:contentDescription="Chat" />
        <TextView android:layout_width="wrap_content"
            android:layout_height="wrap_content" android:text="Chat domestique" />
    </LinearLayout>
</androidx.cardview.widget.CardView>
```

```java
carteChat.setOnClickListener(v -> {
    Intent i = new Intent(this, DetailAnimalActivity.class);
    i.putExtra("nom", "Chat domestique");
    i.putExtra("image", R.drawable.chat);
    i.putExtra("son", R.raw.chat);
    startActivity(i);
});
```

**Application aux ateliers :** Pour un chiffre ou un animal cliquable, le nom du fichier change et le principe reste le même. L’activité de détail affiche l’image avec `setImageResource` comme à la Q13 du sujet 2026–2027, et lit le son avec le lecteur réutilisable des Q6 à Q8. La CardView AndroidX nécessite sa dépendance dans le projet. Le titre se configure dans `strings.xml`, puis est référencé par `android:label`.

## TP · Vidéo, permissions et cycle de vie

**Question : Comment relier les boutons de lecture au même VideoView ?**

**Réponse :** La vidéo est chargée avec l’URI et le contrôleur présentés à la Q9 du sujet 2026–2027. On réutilise la même `VideoView` pour les trois boutons. La commande `pause()` conserve la position. Pour reprendre après une pause, on appelle `start()` sur la vue déjà chargée.

```java
btnLecture.setOnClickListener(v -> videoView.start());
btnPause.setOnClickListener(v -> videoView.pause());
btnReprendre.setOnClickListener(v -> videoView.start());
```

**Question : Quand faut-il demander une permission ?**

**Réponse :** Une ressource audio ou vidéo intégrée dans `res/raw` se lit sans autorisation de stockage. L’accès réseau nécessite la déclaration d’INTERNET dans le manifeste. Une permission dangereuse, comme CAMERA si l’application utilise directement la caméra, doit aussi être demandée à l’exécution sur les versions concernées. L’application vérifie le résultat avant d’utiliser la fonction. Pour une vibration, la permission normale `VIBRATE` se déclare dans le manifeste. Le service de vibration se récupère avec `getSystemService`.

**Question : Que faut-il prévoir lors d’une rotation ou de la fermeture d’un écran ?**

**Réponse :** Une rotation peut recréer l’activité et ses vues. On peut sauvegarder les données simples et la position de lecture dans `onSaveInstanceState`, puis les restaurer à la création. Pour un TP qui impose une orientation, on peut la déclarer sur l’activité dans le manifeste. Le plein écran concerne l’affichage des barres système. À la fermeture, on libère les lecteurs que l’écran a créés.

## TP · Menu de barre, PopupMenu et Drawer

**Question : Comment traiter Contact et Quitter dans le menu ?**

**Réponse :** Les éléments sont déclarés dans `res/menu`, puis le menu est chargé comme indiqué dans le corrigé de la Q7 du sujet 2025–2026. L’identifiant permet de reconnaître l’action choisie. Avec `app:showAsAction="ifRoom"`, une action avec icône peut apparaître directement dans la barre si la place le permet. `finish()` ferme l’activité courante.

```java
@Override
public boolean onOptionsItemSelected(MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.btn_contact) {
        startActivity(new Intent(this, Contact.class));
        return true;
    }
    if (id == R.id.btn_about) {
        startActivity(new Intent(this, Infos.class));
        return true;
    }
    if (id == R.id.btn_leave) {
        finish();
        return true;
    }
    return super.onOptionsItemSelected(item);
}
```

**Question : Comment afficher les options sur le bouton et dans un Drawer ?**

**Réponse :** Un `PopupMenu` s’ancre à la vue qui déclenche son affichage. Un Drawer est un volet de navigation latéral qui s’ouvre depuis une icône ou un geste. Il associe généralement `DrawerLayout`, `NavigationView` et un menu XML. Les entrées du volet ouvrent les destinations et la navigation ferme ensuite le volet. Dans le layout, placer le contenu principal en premier et la `NavigationView` avec `android:layout_gravity="start"` dans le `DrawerLayout`.

```java
btnOptions.setOnClickListener(v -> {
    PopupMenu popup = new PopupMenu(this, v);
    popup.getMenuInflater().inflate(R.menu.popup, popup.getMenu());
    popup.setOnMenuItemClickListener(item -> {
        Toast.makeText(this, item.getTitle(), Toast.LENGTH_SHORT).show();
        return true;
    });
    popup.show();
});
```

Le menu XML contient des éléments `<item>` avec leurs identifiants. Pour un Drawer, rattacher ce menu à la `NavigationView` et programmer la sélection avec `setNavigationItemSelectedListener`. Après le traitement, `drawer.closeDrawer(GravityCompat.START)` ferme le volet. Pour la flèche de retour du TP, déclarer `android:parentActivityName=".MainActivity"` sur l’écran enfant et activer le bouton de retour de la barre.

## TP · SQLite et SQLiteOpenHelper

**Question : À quoi sert SQLiteOpenHelper ?**

**Réponse :** SQLite stocke localement les données de l’application pour les retrouver après la fermeture de l’écran. Une classe `SQLiteOpenHelper` centralise le nom et la version du fichier, la création des tables dans `onCreate` et l’évolution du schéma dans `onUpgrade`. Le formulaire de l’activité appelle ensuite les opérations de cette classe.

```java
public class ClientDatabaseHelper extends SQLiteOpenHelper {
    public ClientDatabaseHelper(Context context) {
        super(context, "gestion.db", null, 1);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE client (id INTEGER PRIMARY KEY, nom TEXT NOT NULL)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int ancienne, int nouvelle) {
        // Prévoir ici la migration quand la version du schéma change.
    }

    public boolean ajouter(int id, String nom) {
        ContentValues valeurs = new ContentValues();
        valeurs.put("id", id);
        valeurs.put("nom", nom);
        return getWritableDatabase().insert("client", null, valeurs) != -1;
    }

    public Cursor lister() {
        return getReadableDatabase()
                .rawQuery("SELECT id, nom FROM client ORDER BY id", null);
    }

    public int modifier(int id, String nom) {
        ContentValues valeurs = new ContentValues();
        valeurs.put("nom", nom);
        return getWritableDatabase().update("client", valeurs, "id = ?",
                new String[]{String.valueOf(id)});
    }

    public int supprimer(int id) {
        return getWritableDatabase().delete("client", "id = ?",
                new String[]{String.valueOf(id)});
    }
}
```

**Variante Formations.** Dans `formation.db`, utiliser la table `formation(id, titre, type)`. L’insertion et la modification remplissent un `ContentValues` avec `titre` et `type`. Si l’identifiant est généré automatiquement, omettre `id` à l’insertion, puis utiliser l’identifiant de la ligne pour la modification et la suppression.

## TP · SQLite, formulaire et Cursor

**Question : Comment relier les quatre actions du formulaire à SQLite ?**

**Réponse :** L’activité crée le helper avec son contexte, valide les champs, puis appelle Ajouter, Modifier ou Supprimer. La valeur renvoyée par une mise à jour ou une suppression indique combien de lignes ont été touchées. La lecture retourne un `Cursor`, que l’on parcourt avec `moveToNext()` et que l’on ferme après usage.

```java
ClientDatabaseHelper db = new ClientDatabaseHelper(this);

btnAjouter.setOnClickListener(v -> {
    try {
        int id = Integer.parseInt(etId.getText().toString().trim());
        String nom = etNom.getText().toString().trim();
        if (nom.isEmpty()) {
            etNom.setError("Saisir un nom");
            return;
        }
        boolean ok = db.ajouter(id, nom);
        Toast.makeText(this, ok ? "Client ajouté" : "Insertion échouée",
                Toast.LENGTH_SHORT).show();
    } catch (NumberFormatException e) {
        etId.setError("Saisir un identifiant entier");
    }
});

btnAfficher.setOnClickListener(v -> {
    StringBuilder lignes = new StringBuilder();
    try (Cursor c = db.lister()) {
        while (c.moveToNext()) {
            lignes.append(c.getInt(0)).append(" : ")
                  .append(c.getString(1)).append('\n');
        }
    }
    new AlertDialog.Builder(this).setTitle("Clients")
        .setMessage(lignes.length() == 0 ? "Aucun client" : lignes.toString())
        .setPositiveButton("OK", null).show();
});
```

**Application à la modification et à la suppression :** Reprendre la conversion de l’identifiant avant d’appeler `db.modifier(id, nom)` ou `db.supprimer(id)`. Une valeur supérieure à zéro confirme l’opération. Zéro signifie que le filtre n’a trouvé aucune ligne. Pour les formations, ajouter les champs Titre et Type au même formulaire et lire les deux colonnes.

**Question : Quelle différence entre une base locale et une base distante ?**

**Réponse :** SQLite s’exécute dans l’application et convient aux données disponibles sur le téléphone, même hors ligne. Une base distante est hébergée sur un serveur et peut partager des données entre plusieurs appareils. L’application la consulte généralement par une API. Elle dépend alors du réseau, de l’autorisation d’accès et des réponses du serveur.

