# Du texte d'une expression régulière à l'automate

> TP de **Techniques de compilation** — FST, Université de Tunis El Manar · 2026-2027

Ce projet transforme une **expression régulière** écrite sous forme de texte en un **automate fini non déterministe avec ε-transitions (AFN-ε)**.
Il s'appuie sur une **analyse syntaxique prédictive LL(1)** et sur la **construction de Thompson**. Il permet ensuite de **tester des mots** sur l'automate et de l'**exporter en image** avec Graphviz.

Écrit en **Python 3**, sans aucune bibliothèque externe.

---

## ✨ Fonctionnalités

- **Analyse lexicale** de l'expression, avec la position de chaque caractère invalide
- **Analyse syntaxique LL(1)** par descente récursive, avec des messages d'erreur précis
- **Construction de Thompson** dirigée par un schéma de traduction, sans variable globale pour numéroter les états
- **Simulation** de l'AFN-ε sur un mot (ε-fermeture + transitions) pour répondre `OUI` / `NON`
- **Export Graphviz** (`.dot`) pour obtenir une image `.png` de l'automate
- **Jeu de tests automatique**, avec des expressions valides et des expressions invalides

### Syntaxe acceptée

| Opérateur | Signification | Exemple |
|---|---|---|
| `\|` | Union | `a\|b` |
| *(implicite)* | Concaténation | `ab` |
| `*` | Étoile de Kleene (0 ou plusieurs) | `a*` |
| `+` | Répétition positive (1 ou plusieurs) | `(ab)+` |
| `?` | Optionnel (0 ou 1) | `a?b` |
| `( )` | Regroupement | `(a\|b)*abb` |
| `@` | Mot vide ε | `(a\|@)b` |

---

## ⚙️ Comment ça marche

```
"(a|b)*abb"  ──►  Lexer  ──►  Analyseur LL(1)  ──►  Thompson  ──►  AFN-ε  ──►  Simulation (OUI / NON)
                (tokens)    (descente récursive)   (fragments)          └──►  Export DOT ──► PNG
```

1. **Analyse lexicale** (`lexer.py`) : découpe le texte en tokens (`SYMBOLE`, `UNION`, `ETOILE`, `PLUS`, `OPTIONNEL`, parenthèses, `@`, `FIN`).
2. **Analyse syntaxique** (`analyseur_syntaxique.py`) : grammaire LL(1) sans récursivité à gauche, calculée avec les ensembles **FIRST** et **FOLLOW** :

   ```
   Z  → R
   R  → T R'          R' → | T R'  |  ε
   T  → F T'          T' → F T'    |  ε
   F  → A F'          F' → * F'  |  + F'  |  ? F'  |  ε
   A  → ( R )  |  SYMBOLE  |  @
   ```

3. **Construction de Thompson** (`automate.py`) : chaque règle de la grammaire assemble des fragments d'automate (symbole, concaténation, union, étoile, plus, optionnel). L'automate obtenu a **au plus 2n états**.
4. **Simulation** (`simulation.py`) : on part de l'ε-fermeture de l'état initial, on lit le mot symbole par symbole, et le mot est accepté si l'état final est atteint à la fin.
5. **Export** (`export_graphviz.py`) : écrit l'automate au format DOT, que Graphviz convertit en image.

---

## 🚀 Utilisation

**Prérequis :** Python 3 et [Graphviz](https://graphviz.org/download/) (uniquement pour produire les images).

```bash
# Tester des mots (un argument vide "" teste le mot vide)
python src/main.py "(a|b)*abb" abb aabb ab ""

# Exporter l'automate puis générer l'image
python src/main.py "a|bc*" --dot automates/automate.dot
dot -Tpng automates/automate.dot -o automates/automate.png

# Lancer tout le jeu de tests
python tests/lancer_tests.py
```

---

## 📊 Résultats

### Reconnaissance de mots

```text
$ python src/main.py "(a|b)*abb" abb aabb ab ""
abb : OUI
aabb : OUI
ab : NON
"" : NON
```

### Détection d'erreurs

```text
$ python src/main.py "a(b|c"
Erreur a la position 5 : PARENTHESE_FERMANTE attendu, FIN trouve
```

### Jeu de tests : **94/94 vérifications réussies ✅**

```text
=== Jeu de tests (tests.txt) ===
  [OK ] (a|b)*abb      14 états ≤ 2n = 14
  [OK ] a(b|c)*d       12 états ≤ 2n = 12
  [OK ] (a|@)(b|@)     12 états ≤ 2n = 12
  [OK ] (ab|a)*b       12 états ≤ 2n = 12
  ...
=== Tests d'erreur (erreurs.txt) ===
  [OK ] (ab    code 1  Erreur a la position 3 : PARENTHESE_FERMANTE attendu, FIN trouve
  [OK ] a||b   code 1  Erreur a la position 2 : (, SYMBOLE ou @ attendu, UNION trouve
  [OK ] a-b    code 1  Caractere invalide a la position 1
  ...
94/94 vérifications réussies
```

### Automates générés

**`a|b`** : union

![Automate de a|b](docs/images/union.png)

**`(ab)+`** : répétition positive

![Automate de (ab)+](docs/images/ab_plus.png)

**`a|bc*`** : union, concaténation et étoile

![Automate de a|bc*](docs/images/a_ou_bc_etoile.png)

**`(a|b)*abb`** : l'exemple classique

![Automate de (a|b)*abb](docs/images/a_ou_b_etoile_abb.png)

---

## 📁 Structure du projet

```
├── src/
│   ├── lexer.py                 # Analyse lexicale
│   ├── analyseur_syntaxique.py  # Analyse LL(1) + schéma de traduction
│   ├── automate.py              # Constructions de Thompson
│   ├── simulation.py            # Reconnaissance des mots
│   ├── export_graphviz.py       # Export DOT
│   └── main.py                  # Interface en ligne de commande
├── tests/
│   ├── tests.txt                # Expressions valides + mots acceptés / rejetés
│   ├── erreurs.txt              # Expressions invalides
│   └── lancer_tests.py          # Tests automatiques
├── automates/                   # Fichiers DOT et PNG générés
├── docs/images/                 # Images utilisées dans ce README
└── final-version.pdf            # Rapport du projet
```

📄 Le rapport complet se trouve dans [`final-version.pdf`](final-version.pdf).

---

## 👥 Équipe

| Membre | Contributions |
|---|---|
| **Chahd Ben Mansoura** | Analyse lexicale, grammaire LL(1), ensembles FIRST / FOLLOW, rapport |
| **Nawras Haddad** | Schéma de traduction, construction de Thompson, jeu de tests |
| **Amen Allah Noamane** | Export Graphviz, simulation des automates, numérotation des états sans variable globale |
