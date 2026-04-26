#  UnCrackable Level 2 — Reverse Engineering Lab

## Introduction

Dans ce laboratoire, nous avons analysé une application Android afin de comprendre son mécanisme de validation et retrouver un secret caché.

L’application étudiée, **UnCrackable Level 2**, semble simple à première vue, mais elle utilise du code natif via JNI (Java Native Interface) pour dissimuler sa logique, rendant l’analyse plus complexe.

---

## Objectifs

* Comprendre la structure d’un APK
* Observer le comportement d’une application
* Identifier le point de validation
* Comprendre le rôle du code natif (.so)
* Utiliser des outils de reverse engineering
* Retrouver le secret final

---

## 🛠️ Outils utilisés

* JADX (décompilation du code Java)
* Ghidra (analyse du code natif)
* ADB (installation de l’application)
* Émulateur Android

---

#  Partie 1 — Observation de l’application

##  Étape 1 : Installation et lancement

L’application est installée avec la commande :

```
adb install UnCrackable-Level2.apk
```

Après lancement, l’interface affiche un champ de saisie et un bouton **VERIFY**.

<img width="357" height="704" alt="Capture d&#39;écran 2026-04-26 224054" src="https://github.com/user-attachments/assets/50552dea-ea6c-4f38-8eda-93287e923466" />


## 📌 Étape 2 : Test des entrées

Plusieurs valeurs sont testées :

* test
* 1234
* hello

L’application affiche un message d’erreur indiquant que la valeur est incorrecte.

 Cela montre que l’application compare l’entrée utilisateur à une valeur précise.

<img width="357" height="707" alt="Capture d&#39;écran 2026-04-26 224313" src="https://github.com/user-attachments/assets/b7e5324b-adde-4a54-abd5-786a5dfb4ad6" />
<img width="359" height="687" alt="Capture d&#39;écran 2026-04-26 224335" src="https://github.com/user-attachments/assets/1beabfab-474a-47b5-9cf1-12d62d353e53" />


---

#  Partie 2 — Analyse avec JADX

##  Étape 3 : Ouverture de l’APK

L’APK est ouvert avec JADX afin d’examiner le code Java.

On identifie la classe principale **MainActivity**.

<img width="503" height="1023" alt="image" src="https://github.com/user-attachments/assets/be97eee3-19b7-4a92-b2a9-a896fdb78883" />


---

##  Étape 4 : Analyse de MainActivity

Dans cette classe, on observe que la valeur saisie est envoyée à une méthode de validation :

```
if (this.m.a(string))
```

➡️ La vérification est effectuée dans une autre classe.

<img width="1907" height="1032" alt="image" src="https://github.com/user-attachments/assets/6510ffa1-5ddb-4757-91ac-4ba8e4ff9542" />


---

##  Étape 5 : Analyse de CodeCheck

Dans la classe **CodeCheck**, on trouve :

```
private native boolean bar(byte[] bArr);
```

➡️ Cela signifie que la logique de validation est implémentée en code natif.

<img width="810" height="444" alt="image" src="https://github.com/user-attachments/assets/5b3388c7-e301-402d-9ab1-c239f97b0685" />


---

## 📌 Étape 6 : Chargement de la bibliothèque native

Dans MainActivity :

```
System.loadLibrary("foo");
```

➡️ L’application charge une bibliothèque nommée **libfoo.so**.

<img width="1912" height="1043" alt="image" src="https://github.com/user-attachments/assets/931c561c-be30-469e-9a10-6c8ea3ea07cd" />



 Partie 3 — Extraction de l’APK

L’APK est extrait comme une archive ZIP.

On localise la bibliothèque native dans :

```
lib/x86/libfoo.so
```
# <img width="1092" height="364" alt="Capture d&#39;écran 2026-04-26 225347" src="https://github.com/user-attachments/assets/63e0c6f1-004f-450e-93ee-bbd37cac0c70" />


---

#  Partie 4 — Analyse avec Ghidra

## Étape 7 : Import du fichier

Le fichier `libfoo.so` est importé dans Ghidra puis analysé automatiquement.

<img width="1373" height="938" alt="Capture d&#39;écran 2026-04-26 230342" src="https://github.com/user-attachments/assets/4b2aa444-4ec5-4b09-ae49-32dbe6a0fb3c" />

---

## 📌 Étape 8 : Identification de la fonction

On identifie la fonction liée à Java :

```
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
```

<img width="1000" height="462" alt="Capture d&#39;écran 2026-04-26 230616" src="https://github.com/user-attachments/assets/030b7f1e-c24b-429c-a6ee-fa5fca15154b" />


---

## 📌 Étape 9 : Analyse du code

Dans le code décompilé, on observe :

```
strncmp(__s1, local_30, 0x17);
```

et la chaîne :

```
"Thanks for all the fish"
```

➡️ L’application compare l’entrée utilisateur avec cette chaîne.

<img width="926" height="840" alt="image" src="https://github.com/user-attachments/assets/ee57352e-f89d-4697-a3ac-39f8320435dc" />


---

#  Partie 5 — Résultat

##  Étape 10 : Secret trouvé

Le secret est :

```
Thanks for all the fish
```

---

##  Étape 11 : Validation

En entrant ce secret dans l’application :

 un message de succès s’affiche.

<img width="1373" height="938" alt="Capture d&#39;écran 2026-04-26 230342" src="https://github.com/user-attachments/assets/64456238-a816-43a2-b4f4-4ed57393cab2" />

---

#  Conclusion

Ce laboratoire montre que :

* la logique critique d’une application peut être cachée dans du code natif
* JNI est utilisé pour compliquer l’analyse
* il est essentiel de suivre le flux complet :

```
Interface → Java → Native → Comparaison
```

L’utilisation combinée de JADX et Ghidra permet de remonter efficacement jusqu’au secret final.

---



#  Résultat final

 Reverse engineering réussi
 Secret retrouvé
 Application validée

```
Thanks for all the fish
```
