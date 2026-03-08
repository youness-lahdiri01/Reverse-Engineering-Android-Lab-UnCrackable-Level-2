# Reverse Engineering Android Lab — UnCrackable Level 2

## Introduction

Ce laboratoire est une introduction au **reverse engineering d’applications Android**.  
L’objectif est d’analyser une application qui cache sa logique de vérification dans une **bibliothèque native** plutôt que dans le code Java.

L’application semble simple : un champ de texte permet de saisir une valeur, puis un bouton déclenche une vérification. Cependant, la logique de validation n’est pas visible dans les classes Java. Elle est implémentée dans une bibliothèque native chargée via **JNI (Java Native Interface)**.

---

# Objectifs du laboratoire

À la fin du laboratoire, il est possible de :

- Comprendre le rôle d’un **APK Android**
- Analyser une application avec **JADX**
- Identifier une **bibliothèque native**
- Analyser un fichier `.so` avec **Ghidra**
- Comprendre une fonction JNI
- Retrouver un secret caché dans du code natif

---

# Outils utilisés

- **ADB**
- **JADX**
- **Ghidra**
- **Python**
- **unzip**

---

# Étape 1 — Installer et lancer l’APK

Installer l’application sur l’émulateur ou l’appareil Android :

```bash
adb install UnCrackable-Level2.apk
```

Lancer ensuite l’application.

### Observation

L’application affiche :

- un champ de texte
- un bouton de validation

L’utilisateur doit entrer une chaîne correcte pour réussir le challenge.

---

# Étape 2 — Tester des valeurs incorrectes

Essayer plusieurs chaînes :

```
test
1234
hello
android
```
<img width="451" height="630" alt="Screenshot 2026-03-08 222055" src="https://github.com/user-attachments/assets/45d9fc09-f108-4b51-ae7d-60d88799aee0" />

### Observation

L’application affiche un message d’erreur lorsque la valeur est incorrecte.

### Conclusion

L’application compare la chaîne entrée par l’utilisateur avec une **valeur secrète**.

---

# Étape 3 — Décompiler l’APK avec JADX

Ouvrir l’APK dans **JADX** :

```bash
jadx-gui UnCrackable-Level2.apk
```

Puis rechercher la classe :

```
MainActivity
```
<img width="1913" height="964" alt="Screenshot 2026-03-08 222559" src="https://github.com/user-attachments/assets/aaff78a3-49c6-4ddd-b8f8-3fbac51ee63b" />

### Observation

MainActivity récupère la chaîne entrée par l’utilisateur et la transmet à une autre classe pour la vérification.

Exemple conceptuel :

```java
String userInput = editText.getText().toString();

if (m.a(userInput)) {
    // succès
} else {
    // erreur
}
```

---

# Étape 4 — Identifier l’appel de validation

Dans `MainActivity`, on observe que la chaîne saisie est envoyée vers une autre classe via une méthode :

```
m.a(...)
```

### Conclusion

La vérification n’est pas faite directement dans `MainActivity`.

---

# Étape 5 — Identifier la classe CodeCheck

Dans JADX, rechercher la classe :

```
CodeCheck
```

### Observation

La classe contient :

```java
System.loadLibrary("foo");
```

et une méthode native :

```java
private native boolean bar(String s);
```
<img width="1483" height="816" alt="Screenshot 2026-03-08 212941" src="https://github.com/user-attachments/assets/4ff49465-36ea-4237-8ca1-386ad7fbafa5" />

### Explication

Le mot-clé `native` signifie que la méthode est implémentée dans une **bibliothèque native**, généralement écrite en C ou C++.

---

# Étape 6 — Extraire le contenu de l’APK

Extraire l’APK :

```bash
unzip UnCrackable-Level2.apk -d uncrackable_l2
```

Explorer le dossier `lib` :

```bash
ls -R uncrackable_l2/lib
```

### Observation

```
lib/x86/libfoo.so
lib/arm64/libfoo.so
lib/armeabi-v7a/libfoo.so
```

Ces versions correspondent aux différentes architectures Android.

---

# Étape 7 — Importer la bibliothèque dans Ghidra

Lancer Ghidra :

```bash
ghidraRun
```

Créer un projet puis importer :

```
libfoo.so
```

Lancer l’analyse automatique.

### Observation

Ghidra affiche :

- les fonctions
- les symboles
- le pseudo-code décompilé

---

# Étape 8 — Identifier la fonction JNI

Chercher une fonction contenant :

```
Java_
```

ou

```
CodeCheck_bar
```

On trouve la fonction :

```
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
```

Cette fonction correspond à la méthode Java native.

---

# Étape 9 — Lire le pseudo-code

Dans cette fonction, on observe une comparaison de chaînes :

```c
strncmp(input, secret)
```

Cela signifie que l’application compare la chaîne entrée par l’utilisateur avec une **valeur secrète**.

---

# Étape 10 — Identifier la valeur secrète

Dans la bibliothèque, la valeur apparaît sous forme hexadécimale :

```
6873696620656874206c6c6120726f6620736b6e616854
```

---

# Étape 11 — Convertir l’hexadécimal en ASCII

Utiliser Python :

```python
hex_data = "6873696620656874206c6c6120726f6620736b6e616854"
print(bytes.fromhex(hex_data).decode("ascii"))
```

Résultat :

```
hsif eht lla rof sknahT
```

---

# Étape 12 — Inverser la chaîne

La chaîne est inversée.

```python
s = "hsif eht lla rof sknahT"
print(s[::-1])
```

Résultat :

```
Thanks for all the fish
```


#La chaîne secrète apparaît directement en clair dans le pseudo-code généré par Ghidra. Par conséquent, aucune étape supplémentaire de décodage n’est nécessaire.


---



<img width="1834" height="993" alt="Screenshot 2026-03-08 174721" src="https://github.com/user-attachments/assets/7bad8149-0f68-4208-93c6-66e54a55343d" />

# Étape 13 — Tester le secret dans l’application

Entrer la valeur suivante dans l’application :

```
Thanks for all the fish
```
<img width="648" height="1079" alt="Screenshot 2026-03-08 211927" src="https://github.com/user-attachments/assets/ad8d1ce0-b0ed-4290-8a35-2ffa27f7d57b" />

### Observation

La chaîne secrète apparaît directement en clair dans le pseudo-code généré par Ghidra. Par conséquent, aucune étape supplémentaire de décodage n’est nécessaire.

---

# Résumé du flux de l’application

```
Utilisateur
   ↓
MainActivity
   ↓
CodeCheck.a(...)
   ↓
CodeCheck.bar(...)
   ↓
libfoo.so
   ↓
strncmp(input, secret)
   ↓
succès / échec
```

---

# Troubleshooting

Si des problèmes apparaissent pendant l’analyse :

- Si **jadx-gui** ne montre pas rapidement la bonne classe, utiliser la recherche globale sur `MainActivity`, `CodeCheck` ou `loadLibrary`.
- Si **Ghidra** affiche trop de fonctions, filtrer avec `Java_` ou `CodeCheck_bar`.
- Si la valeur trouvée semble illisible, vérifier si elle est en **hexadécimal ASCII**.
- Si la chaîne décodée reste étrange, essayer de la lire **à l’envers**.
- Si l’application refuse encore la réponse, vérifier **les majuscules, les espaces et l’orthographe exacte**.

---

# Ce qu’il faut retenir

Ce laboratoire montre une idée importante en sécurité mobile : une logique sensible peut être déplacée du **code Java vers le code natif**. Cela rend l’analyse plus difficile, mais pas impossible.

Pour analyser ce type d’application, la méthode consiste à :

1. observer le comportement de l’application
2. suivre la donnée entrée par l’utilisateur
3. identifier la classe Java qui traite cette donnée
4. repérer l’appel à une bibliothèque native
5. ouvrir la bibliothèque dans Ghidra
6. chercher une comparaison de chaînes
7. extraire et décoder la valeur cachée

---

# Secret final

```
Thanks for all the fish
```

---

# Conclusion

Ce laboratoire constitue une excellente introduction au **reverse engineering Android**.  
Il montre comment analyser une application combinant **code Java et code natif** et comment retrouver une valeur secrète en suivant une méthodologie structurée.
