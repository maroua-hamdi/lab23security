#  JNI Security Lab — Détection Anti-Debug Android

## Présentation

Ce projet illustre l’intégration de **code natif C++ (JNI)** dans une application Android afin de mettre en place des mécanismes de **détection d’analyse (debug, instrumentation)**.

L’application est capable de détecter si elle est exécutée dans un environnement suspect (debugger, outils comme Frida…) et adapte son comportement en conséquence.

---

##  Objectifs pédagogiques

* Comprendre le fonctionnement de **JNI (Java Native Interface)**
* Intégrer du **code C++ (NDK)** dans une application Android
* Implémenter des techniques de **détection anti-debug**
* Observer le comportement d’une application en environnement normal vs suspect
* Appliquer une logique de **sécurité défensive**

---

##  Architecture

```
Java (Interface utilisateur)
        ↓ JNI
C++ (Contrôles de sécurité)
```

* **Java** : gestion de l’interface et affichage
* **C++** : exécution des contrôles de sécurité
* **JNI** : liaison entre Java et C++

---

##  Technologies utilisées

* Java (Android)
* C++ (NDK)
* JNI
* CMake
* Android Studio

---

##  Mécanismes de sécurité implémentés

### 1. Détection de debug avec `ptrace`

```cpp
ptrace(PTRACE_TRACEME, 0, 0, 0);
```

* Permet de détecter si l’application est déjà en cours de débogage
* Si oui → environnement considéré comme **suspect**

---

### 2. Analyse mémoire via `/proc/self/maps`

```cpp
fopen("/proc/self/maps", "r");
```

* Lecture des bibliothèques chargées en mémoire
* Recherche de signatures suspectes :

  * `frida`
  * `xposed`
  * `magisk`
  * `gdb`

---

## Comportement de l’application

###  Cas normal

L’application fonctionne normalement :

```
Etat securite : OK
Hello from C++ via JNI !
Factoriel de 10 = 3628800
```

 Fonctions natives exécutées
 Aucun environnement suspect

---

###  Cas suspect (mode Debug)

Lorsque l’application est lancée avec Android Studio en mode debug :

```
Etat securite : environnement suspect detecte
Fonction native sensible desactivee
Calcul natif bloque
```

 Détection activée
 Fonctionnalités sensibles bloquées

---

##  Screenshots

###  Exécution normale



![WhatsApp Image 2026-04-07 at 17 35 00](https://github.com/user-attachments/assets/e5a5b715-1225-4d4f-8859-dc7a23ff4bac)


---

###  Logs Logcat



![WhatsApp Image 2026-04-07 at 17 35 00 (1)](https://github.com/user-attachments/assets/9df46424-49b4-4782-b18e-0c4772591496)



---

##  Logs (Logcat)

Filtrer avec :

```
ANTI_DEBUG
```

Exemple :

```
Aucun trace/debug detecte via ptrace
Aucune signature suspecte trouvee dans /proc/self/maps
Etat de securite : OK
```

---

##  Exécution du projet

1. Ouvrir le projet dans **Android Studio**
2. Lancer la synchronisation Gradle
3. Exécuter l’application

###  Important

* En mode **Debug**, la détection peut être déclenchée
* Utiliser **Run (Shift + F10)** pour un comportement normal

---

##  Structure du projet

```
app/
 ├── src/main/
 │   ├── java/com/example/jnisecuritylab/
 │   │   └── MainActivity.java
 │   ├── cpp/
 │   │   ├── native-lib.cpp
 │   │   └── CMakeLists.txt
 │   └── res/layout/
 │       └── activity_main.xml
```

---

##  Concepts clés

* JNI permet de connecter **Java et C++**
* Le code natif est plus difficile à analyser
* Les contrôles de sécurité peuvent être cachés côté natif
* Approche défensive :

  * éviter les crashs 
  * limiter les fonctionnalités 

---

##  Limites

* Détection non exhaustive
* Possibilité de faux positifs
* Contournable par des attaquants expérimentés
* Complexité de maintenance accrue

---

##  Améliorations possibles

* Retourner un code d’état (au lieu d’un booléen)
* Séparer les contrôles en fonctions distinctes
* Ajouter une interface détaillant les alertes
* Détection avancée (root, émulateur…)

---

##  Conclusion

Ce projet démontre l’intérêt d’utiliser le code natif pour renforcer la sécurité des applications Android. Bien que non infaillible, cette approche permet d’introduire des mécanismes de détection bas niveau utilisés dans des contextes réels.

---
