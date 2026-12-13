# React — Corrigés et cours

## Examen 2025–2026 · Questions 1 à 6

### Q1 · Quelles sont les différences entre les props et le state ?

**Réponse.** Les props sont les données transmises par un composant parent à son enfant. L’enfant les utilise en lecture seule. Le state représente les données que le composant conserve entre deux rendus. Il se met à jour avec une fonction comme `setCount`, ce qui demande un nouveau rendu.

### Q2 · Quelle est la différence entre le SSR et une SPA ?

**Réponse.** Avec le SSR (*Server-Side Rendering*), le serveur génère le HTML de la page avant de l’envoyer au navigateur. Dans une SPA (*Single Page Application*), les changements de vue se font côté navigateur sans recharger tout le document. Une SPA peut recevoir son premier HTML du serveur, puis devenir interactive grâce à l’hydratation.

### Q3 · Quel est le rôle de `useEffect` ?

**Réponse.** `useEffect` synchronise un composant avec un système externe, par exemple une API, une minuterie ou un abonnement. Il s’exécute après que React a appliqué le rendu. Il peut retourner une fonction de nettoyage, appelée avant la relance de l’effet et au démontage.

### Q4 · Comment le tableau de dépendances influence-t-il l’exécution de l’effet ?

**Réponse.** Avec `[]`, l’effet démarre au montage. Avec `[props.value]`, il démarre au montage puis se relance quand `props.value` change. Si le tableau est omis, l’effet s’exécute après chaque rendu appliqué.

### Q5 · Pourquoi `count = count + 1` ne met-il pas le compteur à jour ?

**Réponse.** Une affectation directe ne met pas à jour l’état React. Le clic doit appeler le setter avec une fonction qui reçoit la valeur précédente.

~~~jsx
<button onClick={() => setCount(prev => prev + 1)}>+1</button>
~~~

### Q6 · Comment corriger le champ dont `useState` est déclaré hors du composant ?

**Réponse.** Le Hook doit être appelé au niveau supérieur du composant. Le champ est contrôlé quand sa valeur vient du state et que `onChange` met ce state à jour.

~~~jsx
import { useState } from "react";

function Input() {
  const [value, setValue] = useState("");
  return <input value={value} onChange={e => setValue(e.target.value)} />;
}
~~~

## Examen 2025–2026 · Questions 7 à 12

### Q7 · Comment corriger la structure conditionnelle de `Example` ?

**Réponse.** Un Hook doit être appelé à chaque rendu dans le même ordre. Il faut placer son appel avant le `if` et utiliser `isEnabled` pour décider du contenu affiché. Le bas de l’extrait est coupé sur la photo. Voici la structure corrigée avec un état d’exemple.

~~~jsx
function Example({ isEnabled }) {
  const [value] = useState(0);
  if (!isEnabled) return null;
  return <p>{value}</p>;
}
~~~

### Q8 · Pourquoi le nom n’apparaît-il pas dans `Welcome` ?

**Réponse.** Le parent transmet une prop `username`. Le composant doit lire cette prop ou la déstructurer sous ce même nom.

~~~jsx
function Welcome({ username }) {
  return <h1>Bonjour {username}</h1>;
}
~~~

### Q9 · Pourquoi la récupération de données se répète-t-elle ?

**Réponse.** Sans tableau de dépendances, l’effet lance une requête après chaque rendu. Lorsque la requête fournit un nouveau tableau et que `setData` l’enregistre, React effectue un nouveau rendu, ce qui relance l’effet. Pour une URL fixe, on ajoute `[]`.

~~~jsx
useEffect(() => {
  fetch("https://jsonplaceholder.typicode.com/users")
    .then(res => res.json()).then(setUsers);
}, []);
~~~

### Q10 · Que produit `setCount(count + 1)` appelé trois fois dans le même clic ?

**Réponse.** Le compteur augmente de 1. Les trois appels lisent le même `count` du rendu courant et demandent la même valeur. Pour augmenter de 3, on peut faire `setCount(prev => prev + 3)` ou appeler trois fois `setCount(prev => prev + 1)`.

### Q11 · Pourquoi le champ `nom` ne peut-il pas être modifié ?

**Réponse.** L’attribut `value={nom}` impose la valeur du state. Le gestionnaire `onChange` doit enregistrer le texte saisi pour que le champ puisse changer.

~~~jsx
<input value={nom} onChange={e => setNom(e.target.value)} />
~~~

### Q12 · Où placer `setData(json)` ?

**Réponse.** `json` est une variable locale à `load`. Il faut appeler le setter dans cette fonction, après la conversion de la réponse en JSON.

~~~jsx
useEffect(() => {
  async function load() {
    const res = await fetch("/api/data");
    const json = await res.json();
    setData(json);
  }
  load();
}, []);
~~~

## Examen 2025–2026 · Questions 13 à 20

### Q13 · Quelle ligne permet de transmettre `count` et `setCount` dans la route ?

**Réponse.** Les deux props se transmettent à `Compteur`, dans l’élément rendu par la route.

~~~jsx
<Route path="/" element={<Compteur count={count} setCount={setCount} />} />
~~~

### Q14 · Comment afficher `Dashboard` uniquement si l’utilisateur est connecté ?

**Réponse.** L’opérateur `=` est une affectation. Il suffit de lire le booléen `isLoggedIn` pour choisir si le composant doit être rendu.

~~~jsx
{isLoggedIn && <Dashboard />}
~~~

### Q15 · Comment attendre le résultat du POST avant d’afficher « OK » ?

**Réponse.** Il faut attendre la promesse renvoyée par `axios.post`. Le message de succès s’exécute après la résolution. Si la requête échoue, l’erreur passe au bloc `catch`.

~~~js
try {
  await axios.post("/api/users", { name });
  console.log("OK");
} catch (err) {
  console.error(err);
}
~~~

### Q16 · Quelle erreur faut-il corriger dans `useEffect(async () => …)` ?

**Réponse.** Le callback de `useEffect` doit retourner une fonction de nettoyage ou ne rien retourner. Une fonction `async` retourne une promesse. On déclare une fonction asynchrone dans l’effet, puis on l’appelle depuis le callback synchrone.

~~~jsx
useEffect(() => {
  async function charger() {
    const res = await axios.get("/api/users");
    setUsers(res.data);
  }
  charger().catch(console.error);
}, []);
~~~

### Q17 · Comment modifier le nom sans muter l’objet `user` ?

**Réponse.** On construit un nouvel objet en copiant les propriétés précédentes, puis on remplace uniquement `name`.

~~~js
const name = e.target.value;
setUser(prev => ({ ...prev, name }));
~~~

### Q18 · Quel mot-clé manque avant la requête Axios ?

**Réponse.** Il manque `await`. Dans une fonction `async`, il permet d’obtenir la réponse, dont le corps se lit via `res.data`.

### Q19 · Quels mots-clés encadrent la requête et traitent son échec ?

**Réponse.** Les blancs sont `try` et `catch (err)`. Le bloc `try` contient la requête attendue avec `await`. Le bloc `catch` reçoit l’erreur si elle échoue.

### Q20 · Quelle condition masque la fenêtre modale ?

**Réponse.** On place `if (!open) return null;` avant le JSX. Le composant n’affiche rien tant que `open` vaut `false`.

## Examen 2026–2027 · Initial · Questions 1 à 6

### Q1 · Comment augmenter le score de 2 à chaque clic ?

**Réponse.** Deux appels à `setScore(score + 1)` calculent la même valeur à partir du score du rendu courant. Pour obtenir une augmentation de 2, on utilise `setScore(prev => prev + 2)`. Deux appels à `setScore(prev => prev + 1)` donnent le même résultat, car leurs fonctions sont appliquées dans l’ordre.

### Q2 · Quelles mises à jour sont correctes ? Corriger celles qui sont fausses.

**Réponse.** En (a), le bloc fléché ne retourne aucune valeur. En (b), `prev++` retourne l’ancienne valeur. Dans les deux cas, la correction est `setCount(prev => prev + 1)`. En (c), `push` modifie le tableau précédent, puis le code rend sa référence. En (d), la mise à jour est correcte car la copie conserve les autres propriétés et fournit un nouvel objet avec l’âge augmenté.

~~~js
// (c) Ajouter une tâche en produisant un nouveau tableau.
setTaches(prev => [...prev, nouvelle]);

// (d) Augmenter l'âge en conservant le reste de l'objet.
setUser(prev => ({ ...prev, age: prev.age + 1 }));
~~~

### Q3 · Pourquoi voit-on un zéro quand la liste est vide ?

**Réponse.** Si `taches.length` vaut 0, l’expression `taches.length && …` renvoie le nombre 0, que React affiche. On utilise un test booléen explicite.

~~~jsx
{taches.length > 0 && <ListeTaches donnees={taches} />}
~~~

### Q4 · Pourquoi le filtrage des produits déclenche-t-il une boucle ?

**Réponse.** L’effet tourne après chaque rendu et appelle le setter avec un nouveau tableau produit par `filter`. Ce changement déclenche un rendu puis un autre effet. Les ruptures sont entièrement calculables à partir des produits, donc on peut les calculer directement pendant le rendu.

~~~js
const ruptures = produits.filter(p => p.stock === 0);
~~~

### Q5 · Pourquoi la ville disparaît-elle quand le nom change ?

**Réponse.** `setForm({ nom: … })` remplace l’objet entier et supprime sa propriété `ville`. On copie l’état précédent avant d’écraser le nom.

~~~js
const nom = e.target.value;
setForm(prev => ({ ...prev, nom }));
~~~

### Q6 · Dans quel ordre s’affichent les entrées et les sorties de salle ?

**Réponse.** Au montage, l’effet entre dans A1. Au passage à B2, React nettoie l’effet de A1 avant de démarrer celui de B2. Au démontage, il nettoie B2.

~~~text
Entrée dans A1
Sortie de A1
Entrée dans B2
Sortie de B2
~~~

## Examen 2026–2027 · Initial · Questions 7 à 12

### Q7 · Comment importer `Header` et `useState` ?

**Réponse.** Ce sont deux exports nommés, donc les imports utilisent des accolades et conservent les noms exportés.

~~~js
import { Header } from "./Header";
import { useState } from "react";
~~~

### Q8 · Où placer la clé lorsque la liste est construite avec `map` ?

**Réponse.** La clé doit être sur l’élément renvoyé directement par `map`. Un identifiant stable permet à React de reconnaître la tâche après un ajout, une suppression ou un changement d’ordre.

~~~jsx
<ul>{taches.map(t => <li key={t.id}>{t.titre}</li>)}</ul>
~~~

### Q9 · Pourquoi la liste de produits ne s’affiche-t-elle pas ?

**Réponse.** La fonction passée à `map` a un corps entre accolades et ne retourne aucun élément. Il faut écrire `return` ou utiliser une expression implicite et placer une clé stable sur chaque ligne.

~~~jsx
<ul>{produits.map(p => <li key={p.id}>{p.nom}</li>)}</ul>
~~~

### Q10 · Comment corriger la classe du bouton et l’exécution du clic ?

**Réponse.** En JSX on écrit `className`. `onClick` reçoit une fonction que React appellera au clic. L’appel direct à `setN` lancerait la mise à jour pendant le rendu.

~~~jsx
<button className="btn" onClick={() => setN(prev => prev + 1)}>
  +1
</button>
~~~

### Q11 · Comment corriger le nom du composant et l’appel à `useState` ?

**Réponse.** Le nom `App` commence par une majuscule et correspond à la balise utilisée. Le Hook est appelé avant toute condition pour conserver le même ordre à chaque rendu.

~~~jsx
import { useState } from "react";

export default function App({ actif }) {
  const [n] = useState(0);
  return <p>{actif ? n : "Inactif"}</p>;
}
~~~

### Q12 · Quelles valeurs complètent le bouton qui bascule l’affichage ?

**Réponse.** Le premier blanc est `false` pour commencer avec le contenu masqué. Le second est `prev => !prev` pour inverser la valeur précédente à chaque clic.

## Examen 2026–2027 · Initial · Questions 13 à 18

### Q13 · Comment compléter le composant bouton réutilisable ?

**Réponse.** Les blancs sont `children`, `variant` et `default`, dans cet ordre. Le contenu se reçoit via `children` et la classe est construite à partir de la variante, qui vaut `"principal"` lorsqu’elle est absente.

~~~jsx
function Bouton({ children, variant = "principal" }) {
  return <button className={`btn btn--${variant}`}>{children}</button>;
}

export default Bouton;
~~~

### Q14 · Comment compléter le champ de recherche et le filtrage ?

**Réponse.** Les blancs sont `filter`, `includes`, `recherche` et `setRecherche`. Le champ est piloté par le state et chaque saisie fait recalculer la liste. La conversion en minuscules rend la recherche insensible à la casse.


### Q15 · Comment compléter l’effet qui incrémente un compteur chaque seconde ?

**Réponse.** Les blancs sont `setInterval`, `prev => prev + 1`, `clearInterval` et `[]`. L’effet démarre la minuterie au montage. Le nettoyage l’arrête et la fonction de mise à jour utilise le compteur courant.

~~~jsx
useEffect(() => {
  const id = setInterval(() => setSecondes(prev => prev + 1), 1000);
  return () => clearInterval(id);
}, []);
~~~

### Q16 · Comment écrire `handleChange` pour le nom et l’âge ?

**Réponse.** On utilise le `name` du champ comme clé et on conserve les autres valeurs par copie de l’objet.

~~~js
function handleChange(e) {
  const { name, value } = e.target;
  setForm(prev => ({ ...prev, [name]: value }));
}
~~~

### Q17 · Comment valider le nom et l’âge minimal de 18 ans ?

**Réponse.** `valider` retourne un objet qui contient un message par champ invalide. Le nom doit contenir du texte et l’âge doit être renseigné, numérique et supérieur ou égal à 18.

~~~js
function valider() {
  const erreurs = {};
  const age = Number(form.age);
  if (!form.nom.trim()) erreurs.nom = "Le nom est obligatoire.";
  if (!form.age.trim() || !Number.isFinite(age) || age < 18) {
    erreurs.age = "L'âge doit être d'au moins 18 ans.";
  }
  return erreurs;
}
~~~

### Q18 · Comment gérer la soumission du formulaire ?

**Réponse.** On empêche le rechargement, on affiche les erreurs détectées, puis on confirme l’envoi uniquement si la validation réussit.

~~~js
function handleSubmit(e) {
  e.preventDefault();
  const erreursValidation = valider();
  setErreurs(erreursValidation);
  if (Object.keys(erreursValidation).length > 0) return;
  setEnvoye(true);
}
~~~


## Examen 2026–2027 · Weekend · Questions 1 à 6

### Q1 · Quelles sont les trois erreurs JSX dans `Entete` ?

**Réponse.** Le titre et l’image doivent être regroupés dans un élément parent ou un fragment. L’attribut CSS s’écrit `className` et la balise `img` doit être fermée avec `/>`.

~~~jsx
function Entete({ photo }) {
  return (
    <>
      <h2 className="titre">Produits</h2>
      <img src={photo} alt="Produits" />
    </>
  );
}
~~~

### Q2 · Qu’affiche `Badge` et quelle classe CSS reçoit le `span` ?

**Réponse.** Le texte affiché est « Promo -20% ». Le parent fournit la remise de 20 et la couleur prend sa valeur par défaut, donc le `span` reçoit la classe `rouge`.

### Q3 · Quels sont les deux blancs dans la liste et pourquoi éviter l’index comme clé ?

**Réponse.** Les blancs sont `map` et `key`. Quand on retire un élément, les index des suivants changent. Avec `key={t.id}`, React retrouve chaque tâche grâce à un identifiant qui reste stable.

### Q4 · Qu’affiche `nb && <Badge … />` quand `nb` vaut zéro ?

**Réponse.** L’expression renvoie 0 et React affiche ce nombre. On teste explicitement que le nombre est différent de zéro pour que l’expression renvoie `false` dans ce cas.

~~~jsx
{nb !== 0 && <Badge nombre={nb} />}
~~~

### Q5 · À quoi servent `note` et `setNote` ? Que vaut la note avant et après un clic ?

**Réponse.** `note` est la valeur actuelle de l’état et `setNote` est la fonction qui demande sa mise à jour. `useState(10)` initialise la note à 10. Le premier clic fixe la nouvelle valeur à 12.

### Q6 · Que vaut `n` après `setN(prev => prev + 1)` puis `setN(n + 10)` ?

**Réponse.** `n` vaut 10 après le clic. La première mise à jour calcule 1, puis la seconde remplace le résultat par 10, car elle utilise le `n` du rendu courant, qui vaut encore 0. Si les deux appels utilisaient des fonctions, ils s’appliqueraient l’un après l’autre et donneraient 11.

## Examen 2026–2027 · Weekend · Questions 7 à 12

### Q7 · Pourquoi le nom disparaît-il après la mise à jour de l’âge ?

**Réponse.** Le setter remplace l’objet par un objet qui contient seulement `age`. On copie l’objet précédent pour conserver son champ `nom`.

~~~jsx
<button onClick={() => setUser(prev => ({ ...prev, age: prev.age + 1 }))}>
  Anniversaire
</button>
~~~

### Q8 · Comment compléter le formulaire pour contrôler le champ et éviter le rechargement ?

**Réponse.** Les blancs sont `e.preventDefault()`, `email` et `e.target.value`. Le state fournit la valeur du champ et reçoit le texte saisi. `preventDefault` évite la navigation déclenchée par la soumission HTML.

~~~jsx
<form onSubmit={e => { e.preventDefault(); envoyer(email); }}>
  <input value={email} onChange={e => setEmail(e.target.value)} />
</form>
~~~

### Q9 · Quand E1, E2 et E3 s’exécutent-ils ?

**Réponse.** E1, sans tableau, s’exécute après chaque rendu appliqué. E2, avec `[]`, s’exécute au montage. E3, avec `[id]`, s’exécute au montage puis après chaque changement de `id`.

### Q10 · Comment compléter la minuterie pour l’arrêter au démontage ?

**Réponse.** Le premier blanc est `() => clearInterval(id)` et le second est `[]`. L’intervalle démarre au montage et React appelle le nettoyage quand le composant disparaît.

### Q11 · Quels messages s’affichent lors des changements de salle ?

**Réponse.** Le nouveau rendu du parent avec la même salle A1 ne relance pas l’effet, car `salle` n’a pas changé. Le changement vers B2 et le démontage produisent l’ordre suivant.

~~~text
Connexion A1
Déconnexion A1
Connexion B2
Déconnexion B2
~~~

### Q12 · Pourquoi `[vues]` entraîne-t-il une boucle ? Comment compter une seule vue ?

**Réponse.** L’effet augmente `vues` et dépend de cette même valeur. Chaque exécution modifie donc sa dépendance et provoque sa relance. L’effet ci-dessous compte une fois par montage dans les conditions du sujet.

~~~jsx
useEffect(() => {
  setVues(prev => prev + 1);
}, []);
~~~

## Examen 2026–2027 · Weekend · Questions 13 à 16

### Q13 · Que fait le clic avec `inputRef.current.focus()` ?

**Réponse.** Après le montage, `inputRef.current` contient le nœud DOM du champ associé à `ref={inputRef}`. Le clic donne le focus à ce champ, ce qui permet de commencer à saisir du texte.

### Q14 · Que montre le paragraphe après trois clics si le compteur est dans une ref ?

**Réponse.** Le paragraphe affiche toujours 0 tant qu’aucun autre changement ne provoque un rendu. La valeur interne `clics.current` atteint bien 3, mais modifier une ref ne déclenche pas de rendu. Pour actualiser le paragraphe à chaque clic, il faut utiliser `useState`.

### Q15 · Comment stocker puis récupérer l’identifiant de la minuterie ?

**Réponse.** Les deux blancs sont `idRef.current`. La ref conserve le même objet entre les rendus. Un gestionnaire appelé après un nouveau rendu peut donc retrouver et arrêter la minuterie, alors qu’une variable locale serait recréée.

~~~js
function demarrer() {
  idRef.current = setInterval(() => setSec(s => s + 1), 1000);
}

function arreter() {
  clearInterval(idRef.current);
}
~~~

### Q16 · Comment créer et fournir un thème que `Barre` peut lire ?

**Réponse.** Les blancs sont `createContext`, `Provider` et `useContext`. `Barre` reçoit `"sombre"`, car il se trouve sous le fournisseur qui transmet cette valeur.

~~~jsx
const ThemeContext = createContext("clair");

function App() {
  return (
    <ThemeContext.Provider value="sombre">
      <Barre />
    </ThemeContext.Provider>
  );
}

function Barre() {
  const theme = useContext(ThemeContext);
  return <nav className={theme}>Menu</nav>;
}
~~~

## Examen 2026–2027 · Weekend · Questions 17 à 20

### Q17 · Qu’affichent les deux composants `Message` ?

**Réponse.** Le premier affiche `en`, car il se trouve dans `<LangueContext.Provider value="en">`. Le deuxième, situé en dehors de tout fournisseur pour ce contexte, affiche `fr`, la valeur par défaut donnée à `createContext`.

### Q18 · À quoi servent `state` et `dispatch` ? Quelle est la valeur finale de `state.n` ?

**Réponse.** `state` est l’état courant. `dispatch` envoie une action au reducer, qui calcule l’état suivant. Les actions sont appliquées dans leur ordre. On part de 5, on ajoute 3 pour obtenir 8, on remet à 0 avec `vider`, puis on ajoute 2. La valeur finale est **2**.

### Q19 · Pourquoi l’ajout d’une tâche dans le reducer ne met-il pas la liste à jour ?

**Réponse.** `push` modifie le tableau existant et le reducer retourne le même objet `state`. React peut donc ignorer cette mise à jour. Le reducer doit retourner un nouvel objet contenant un nouveau tableau.

~~~js
case "ajouter":
  return { ...state, taches: [...state.taches, action.tache] };
~~~

### Q20 · Comment compléter le reducer et le bouton pour basculer ou supprimer une tâche ?

**Réponse.** Les blancs sont `map`, `!t.faite`, `t.id !== action.id` et `dispatch`. `map` modifie uniquement la tâche visée et `filter` conserve toutes les autres tâches.

~~~jsx
function reducer(state, action) {
  switch (action.type) {
    case "basculer":
      return {
        ...state,
        taches: state.taches.map(t =>
          t.id === action.id ? { ...t, faite: !t.faite } : t
        )
      };
    case "supprimer":
      return {
        ...state,
        taches: state.taches.filter(t => t.id !== action.id)
      };
    default:
      return state;
  }
}

// Bouton placé dans le rendu de la tâche t.
<button onClick={() => dispatch({ type: "supprimer", id: t.id })}>
  Supprimer
</button>
~~~


## Cours et pratique · Structure d’un projet et JSX

### Qu’est-ce que React et quel est le rôle de Vite ?

**Réponse.** React est une bibliothèque JavaScript qui construit une interface à partir de composants réutilisables. L’interface est déclarative : on décrit le résultat attendu en fonction des données et React applique les changements nécessaires lorsque ces données évoluent. Vite initialise le projet, lance le serveur de développement et prépare la version destinée au déploiement.

~~~bash
npm create vite@latest boutique -- --template react
cd boutique
npm install
npm run dev
~~~

`package.json` décrit les dépendances et les scripts. `src/main.jsx` monte le composant racine `App` dans le DOM. Le dossier `src` contient les composants, les pages et les services. Les fichiers de `public` sont servis tels quels.

### Qu’est-ce qu’un composant fonctionnel et comment écrire du JSX ?

**Réponse.** Un composant fonctionnel est une fonction JavaScript dont le nom commence par une majuscule et qui retourne l’interface à afficher. Le JSX permet d’écrire cette interface avec une syntaxe proche du HTML. On regroupe les éléments frères sous un parent ou un fragment, on ferme toutes les balises et on place les expressions JavaScript entre accolades. Pour une classe CSS, on écrit `className`.

### Atelier 1 · Afficher une carte d’abonné

~~~jsx
// ClientCard.jsx
export default function ClientCard({ nom, ville, actif }) {
  return (
    <article className="carte">
      <h2>{nom}</h2>
      <p>{ville}</p>
      <p>{actif ? "Actif" : "Inactif"}</p>
    </article>
  );
}

// App.jsx
import ClientCard from "./ClientCard";

export default function App() {
  return <ClientCard nom="Sara" ville="Casablanca" actif={true} />;
}
~~~

Un fichier peut avoir un export par défaut, importé sans accolades. Un export nommé, par exemple `export function ClientCard() { … }`, s’importe avec `import { ClientCard } from "./ClientCard";`.

### À quoi servent les props, `children` et les variantes ?

**Réponse.** Les props paramètrent un composant depuis son parent. `children` représente le contenu placé entre les deux balises du composant. Un attribut comme `variant` choisit une présentation, tandis qu’une prop telle que `actions` peut recevoir du JSX pour une zone précise de la carte.

~~~jsx
function Carte({ children, actions, variant = "simple" }) {
  return <article className={variant}>{children}<footer>{actions}</footer></article>;
}
~~~

## Cours et pratique · État, événements et listes

### Quel est le rôle de `useState` ?

**Réponse.** `useState` renvoie la valeur du state pour le rendu courant et un setter qui demande une mise à jour. Dans un gestionnaire d’événement, la valeur reste celle du rendu qui a créé le gestionnaire. Si la prochaine valeur dépend de l’ancienne, on passe une fonction au setter pour que React calcule les mises à jour dans l’ordre.

### Pourquoi mettre à jour les objets et tableaux sans les modifier directement ?

**Réponse.** React compare la valeur précédente et la nouvelle pour décider s’il peut ignorer la mise à jour. Une mutation peut conserver la même référence et modifier des données déjà utilisées par un ancien rendu. On crée un nouveau tableau pour ajouter ou supprimer un élément, et un nouvel objet pour modifier les propriétés d’un élément.

| Opération | Expression qui produit la nouvelle valeur |
| --- | --- |
| Ajouter un produit | `[...prev, nouveau]` |
| Modifier un prix | `prev.map(p => p.id === id ? { ...p, prix } : p)` |
| Supprimer un produit | `prev.filter(p => p.id !== id)` |
| Modifier une propriété du formulaire | `{ ...prev, [name]: value }` |

### Comment rendre une liste et afficher une vue conditionnelle ?

**Réponse.** `map` transforme les données en éléments JSX. Chaque élément renvoyé doit avoir une `key` stable et unique parmi ses voisins, par exemple l’identifiant du produit. On utilise le ternaire pour choisir entre deux affichages et un booléen avec `&&` pour rendre un élément de façon conditionnelle.

### Atelier · Filtrer et supprimer des produits

~~~jsx
import { useState } from "react";

export default function Boutique() {
  const [produits, setProduits] = useState([
    { id: 1, nom: "Clavier" }, { id: 2, nom: "Écran" }
  ]);
  const [recherche, setRecherche] = useState("");
  const visibles = produits.filter(p =>
    p.nom.toLowerCase().includes(recherche.toLowerCase())
  );

  return (
    <>
      <input aria-label="Rechercher" value={recherche}
        onChange={e => setRecherche(e.target.value)} />
      {visibles.length === 0 && <p>Aucun produit.</p>}
      <ul>
        {visibles.map(p => (
          <li key={p.id}>
            {p.nom} <button onClick={() =>
              setProduits(prev => prev.filter(item => item.id !== p.id))
            }>Supprimer</button>
          </li>
        ))}
      </ul>
    </>
  );
}
~~~

## Cours et pratique · Formulaires contrôlés

### Que veut dire « champ contrôlé » ?

**Réponse.** Un champ est contrôlé lorsque React fixe sa valeur à partir du state et la met à jour dans `onChange`. Pour une case à cocher, on utilise `checked` et `e.target.checked`. Un champ non contrôlé garde sa valeur dans le DOM et peut être lu à la soumission avec `FormData` ou une ref.

### Comment faire remonter une saisie au parent ?

**Réponse.** Le parent garde le state et passe une fonction de rappel à l’enfant. L’enfant appelle cette fonction à la soumission avec les données valides. Le parent décide ensuite d’ajouter l’élément à sa liste ou de l’envoyer au serveur.

### Atelier · Ajouter un produit avec validation

~~~jsx
import { useState } from "react";

export default function FormProduit({ onAjouter }) {
  const [form, setForm] = useState({ nom: "", prix: "" });
  const [erreurs, setErreurs] = useState({});

  function handleChange(e) {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  }

  function handleSubmit(e) {
    e.preventDefault();
    const nom = form.nom.trim();
    const prix = Number(form.prix);
    const prochainesErreurs = {};

    if (!nom) prochainesErreurs.nom = "Saisissez un nom.";
    if (!form.prix.trim() || !Number.isFinite(prix) || prix <= 0) {
      prochainesErreurs.prix = "Saisissez un prix positif.";
    }

    setErreurs(prochainesErreurs);
    if (Object.keys(prochainesErreurs).length > 0) return;

    onAjouter({ nom, prix });
    setForm({ nom: "", prix: "" });
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label>Nom <input name="nom" value={form.nom} onChange={handleChange} /></label>
      {erreurs.nom && <p>{erreurs.nom}</p>}
      <label>
        Prix <input type="number" name="prix" value={form.prix}
          onChange={handleChange} />
      </label>
      {erreurs.prix && <p>{erreurs.prix}</p>}
      <button type="submit">Ajouter</button>
    </form>
  );
}
~~~

L’entrée `type="number"` fournit une chaîne via `e.target.value`. On conserve la chaîne dans le state pour permettre un champ vide, puis on vérifie la saisie et on la convertit avec `Number` avant d’appeler le parent.

## Cours et pratique · Effets et cycle de vie

### Qu’est-ce qu’un Hook ? Où peut-on l’appeler ?

**Réponse.** Un Hook est une fonction qui donne accès à des mécanismes React comme l’état, les effets ou le contexte. Les Hooks présentés dans ce cours s’appellent au niveau supérieur d’un composant fonctionnel ou d’un Hook personnalisé. On évite les conditions, les boucles et les retours anticipés avant leurs appels, afin de conserver le même ordre à chaque rendu.

### Quelles sont les étapes d’un effet ?

**Réponse.** Un effet s’exécute après l’application d’un rendu. Lorsqu’une dépendance change, React appelle d’abord le nettoyage associé aux anciennes valeurs, puis démarre l’effet avec les nouvelles. Il appelle également le dernier nettoyage au démontage. Sous `StrictMode` en développement, React peut exécuter un cycle supplémentaire de démarrage et de nettoyage au montage pour vérifier que le nettoyage fonctionne. Les sujets 2026–2027 se placent en production.

| Dépendances | Exécution de l’effet |
| --- | --- |
| Tableau omis | Après chaque rendu appliqué. |
| `[]` | Au montage. |
| `[id]` | Au montage et quand `id` change. |

### Atelier · Minuterie et titre du navigateur

~~~jsx
import { useEffect, useState } from "react";

export default function Chronometre() {
  const [sec, setSec] = useState(0);

  useEffect(() => {
    const id = setInterval(() => setSec(prev => prev + 1), 1000);
    return () => clearInterval(id);
  }, []);

  useEffect(() => {
    document.title = sec + " s";
  }, [sec]);

  return <p>Temps écoulé : {sec} s</p>;
}
~~~

La minuterie est un système externe qui doit être arrêté au démontage. Sa fonction de mise à jour reçoit le dernier état même si l’effet a été démarré lors du premier rendu. Le second effet dépend de `sec` parce qu’il lit cette valeur. Si on mémorise le titre d’origine pour le rétablir au démontage, on peut le faire dans un effet distinct avec `[]`.

### Quand préférer un calcul direct ou un événement ?

**Réponse.** Si une liste filtrée dépend seulement de props et de state, on la calcule pendant le rendu. Si une action dépend d’un clic, comme envoyer un formulaire, elle appartient au gestionnaire du clic ou de la soumission. Un effet convient à un abonnement, une minuterie ou un chargement qui doit suivre un changement d’identifiant.

## Cours et pratique · Références et contexte

### Dans quel cas choisir `useRef` ?

**Réponse.** `useRef` retourne un objet qui reste le même entre les rendus. Sa propriété `current` permet de conserver une valeur technique comme l’identifiant d’un intervalle ou d’accéder à un élément du DOM. Une modification de `current` ne déclenche pas de rendu. Quand la valeur doit mettre à jour l’interface, on utilise le state.

~~~jsx
import { useRef } from "react";

export default function Recherche() {
  const inputRef = useRef(null);
  return (
    <>
      <input ref={inputRef} aria-label="Recherche" />
      <button onClick={() => inputRef.current.focus()}>Écrire</button>
    </>
  );
}
~~~

### Qu’est-ce que le contexte et comment s’en servir ?

**Réponse.** Le contexte permet de partager une donnée avec des descendants sans la retransmettre dans les props de chaque composant intermédiaire. `createContext` crée le contexte, le `Provider` fournit sa valeur et `useContext` lit la valeur du fournisseur le plus proche. En l’absence de fournisseur, le lecteur reçoit la valeur par défaut. Pour partager une valeur modifiable, le fournisseur peut conserver un state et fournir la valeur et son setter.

### Atelier · Rendre le thème accessible à la barre de navigation

~~~jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext("clair");

function Barre() {
  const theme = useContext(ThemeContext);
  return <nav className={theme}>Ma boutique</nav>;
}

export default function App() {
  const [theme, setTheme] = useState("clair");

  return (
    <ThemeContext.Provider value={theme}>
      <Barre />
      <button onClick={() =>
        setTheme(prev => prev === "clair" ? "sombre" : "clair")
      }>
        Changer le thème
      </button>
    </ThemeContext.Provider>
  );
}
~~~

## Cours et pratique · Reducer et panier

### À quoi sert `useReducer` ?

**Réponse.** `useReducer` convient à un état qui peut évoluer selon plusieurs actions, par exemple ajouter, retirer ou vider le panier. Le Hook renvoie l’état et `dispatch`. On appelle `dispatch` avec une action, puis React applique le reducer à l’état précédent et à cette action. Le reducer reste une fonction pure : il calcule et retourne l’état suivant sans modifier l’état reçu ni effectuer de requête.

### Atelier · Ajouter et retirer un produit du panier

~~~jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "ajouter":
      if (state.some(p => p.id === action.produit.id)) return state;
      return [...state, action.produit];

    case "retirer":
      return state.filter(p => p.id !== action.id);

    case "vider":
      return [];

    default:
      return state;
  }
}

export default function Panier() {
  const [panier, dispatch] = useReducer(reducer, []);
  const produit = { id: 1, nom: "Clavier" };

  return (
    <>
      <button onClick={() => dispatch({ type: "ajouter", produit })}>
        Ajouter un clavier
      </button>

      <ul>
        {panier.map(p => (
          <li key={p.id}>
            {p.nom}
            <button onClick={() => dispatch({ type: "retirer", id: p.id })}>
              Retirer
            </button>
          </li>
        ))}
      </ul>

      <button onClick={() => dispatch({ type: "vider" })}>Vider</button>
    </>
  );
}
~~~

`useReducer` organise les mises à jour d’un état. Pour partager cet état entre plusieurs composants, on peut placer le reducer dans un parent et transmettre `{ panier, dispatch }` via un contexte.

## Cours et pratique · Routage et navigation

### Comment fonctionne le routage dans une SPA ?

**Réponse.** Le routeur associe une URL à une vue sans recharger tout le document. `BrowserRouter` fournit le contexte de navigation, `Routes` choisit la route correspondante et chaque `Route` associe un chemin à un élément. `Link` navigue dans l’application, `NavLink` indique si le lien est actif et `useNavigate` permet de rediriger depuis du code après une action.

### Comment lire un identifiant, un filtre ou une route enfant ?

**Réponse.** `useParams` lit le segment `:id` depuis le chemin. `useSearchParams` lit les paramètres qui suivent `?` dans l’URL. Pour des routes imbriquées, `Outlet` marque à quel endroit la vue enfant doit s’afficher dans le composant parent.

### Atelier · Catalogue et fiche produit avec React Router v6

~~~jsx
import {
  BrowserRouter, Routes, Route, Link, Outlet,
  useParams, useSearchParams
} from "react-router-dom";

function Catalogue() {
  return (
    <>
      <nav><Link to="/produits">Catalogue</Link></nav>
      <Outlet />
    </>
  );
}

function Detail() {
  const { id } = useParams();
  const [params] = useSearchParams();
  return <p>Produit {id} · Vue {params.get("vue") ?? "standard"}</p>;
}

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Link to="/produits">Ouvrir le catalogue</Link>} />
        <Route path="/produits" element={<Catalogue />}>
          <Route index element={<Link to="1?vue=detail">Voir le produit</Link>} />
          <Route path=":id" element={<Detail />} />
        </Route>
        <Route path="*" element={<p>Page introuvable.</p>} />
      </Routes>
    </BrowserRouter>
  );
}
~~~

### Comment protéger l’affichage d’une route ?

**Réponse.** On contrôle la session avant de rendre la page. Si elle est absente, `Navigate` redirige vers la connexion. Le serveur vérifie aussi l’autorisation pour chaque requête protégée.

~~~jsx
<Route path="/admin" element={
  connecte ? <Admin /> : <Navigate to="/connexion" replace />
} />
~~~

## Cours et pratique · Lire une API REST

### Qu’est-ce qu’une API REST et comment récupérer des données ?

**Réponse.** Une API REST expose des ressources identifiées par des URL et permet d’agir sur elles par des requêtes HTTP. React envoie la requête, lit la réponse puis met à jour l’interface. Un GET lit une liste ou une ressource. Pour une page qui charge ses données au montage, on fait le chargement dans un effet et on prévoit les états de chargement, de succès et d’erreur.

### Quelle est la différence entre `fetch` et Axios ?

**Réponse.** `fetch` est fourni par le navigateur. Une erreur HTTP comme 404 donne encore une réponse, donc il faut vérifier `res.ok`, puis lire le JSON avec `await res.json()`. Axios est une dépendance qui fournit directement le corps dans `res.data` et rejette par défaut les réponses hors de la plage 2xx. Dans les deux cas, `try/catch` permet de traiter l’échec d’un appel attendu avec `await`.

### Atelier · Charger la liste des produits

L’exemple suppose que le serveur répond sur `/api/produits` avec un tableau d’objets ayant les champs `id` et `nom`. Si l’URL est fournie par une prop, on l’ajoute aux dépendances de l’effet.

~~~jsx
import { useEffect, useState } from "react";

export default function Produits() {
  const [produits, setProduits] = useState([]);
  const [chargement, setChargement] = useState(true);
  const [erreur, setErreur] = useState("");

  useEffect(() => {
    const controleur = new AbortController();

    async function charger() {
      try {
        const res = await fetch("/api/produits", { signal: controleur.signal });
        if (!res.ok) throw new Error("Impossible de charger les produits.");
        const donnees = await res.json();
        if (!controleur.signal.aborted) setProduits(donnees);
      } catch (err) {
        if (!controleur.signal.aborted) setErreur(err.message);
      } finally {
        if (!controleur.signal.aborted) setChargement(false);
      }
    }

    charger();
    return () => controleur.abort();
  }, []);

  if (chargement) return <p>Chargement…</p>;
  if (erreur) return <p role="alert">{erreur}</p>;
  if (produits.length === 0) return <p>Aucun produit.</p>;
  return <ul>{produits.map(p => <li key={p.id}>{p.nom}</li>)}</ul>;
}
~~~

## Cours et pratique · Enregistrer des données et fermer une modale

### Quelles méthodes HTTP correspondent aux opérations CRUD ?

| Opération | Requête d’exemple | Rôle |
| --- | --- | --- |
| Lire | `GET /api/produits` | Récupérer les produits. |
| Créer | `POST /api/produits` | Envoyer les données d’un nouveau produit. |
| Modifier | `PUT /api/produits/1` | Remplacer la représentation du produit 1. |
| Modifier partiellement | `PATCH /api/produits/1` | Mettre à jour certains champs du produit 1. |
| Supprimer | `DELETE /api/produits/1` | Supprimer le produit 1. |

### Pourquoi séparer les appels HTTP dans un service ?

**Réponse.** Le service expose des fonctions qui effectuent les appels HTTP. Le composant garde les données de l’interface, déclenche le service et décide quoi afficher selon le résultat. La même fonction peut ainsi être utilisée depuis la page de création et depuis une fenêtre modale.

### Atelier · Enregistrer un produit avec Axios

~~~js
// productService.js
import axios from "axios";

export async function creerProduit(produit) {
  const res = await axios.post("/api/produits", produit);
  return res.data;
}
~~~

Dans le composant de la modale, `form` contient les données validées. `open` contrôle l’affichage et `setProduits` est le setter transmis par le parent.

~~~jsx
const [envoi, setEnvoi] = useState(false);
const [erreur, setErreur] = useState("");

async function handleSubmit(e) {
  e.preventDefault();
  if (envoi) return;

  setEnvoi(true);
  setErreur("");
  try {
    const produit = await creerProduit(form);
    setProduits(prev => [...prev, produit]);
    setOpen(false);
  } catch {
    setErreur("L'enregistrement a échoué.");
  } finally {
    setEnvoi(false);
  }
}

if (!open) return null;
return (
  <form onSubmit={handleSubmit}>
    {erreur && <p role="alert">{erreur}</p>}
    <button type="submit" disabled={envoi}>Enregistrer</button>
  </form>
);
~~~

Après un `PATCH` réussi, on peut remplacer le produit dans la liste avec `map`. Après un `DELETE` réussi, on le retire avec `filter`. Dans les deux cas, on attend la réponse avant de modifier l’interface.

