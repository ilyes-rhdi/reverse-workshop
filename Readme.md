# 🔬 Reverse Engineering Workshop
## Static Analysis & Dynamic Analysis
### Ghidra · GDB · ELF · Assembly · Memory · Binary Patching

---

## 📌 About the Workshop

Ce workshop a pour objectif d'introduire les participants au **Reverse Engineering**, en leur apprenant à analyser et comprendre le fonctionnement interne d'un programme compilé, même lorsqu'ils ne disposent pas de son code source.

La formation est organisée autour de deux approches complémentaires :

- **Static Analysis :** étudier un binaire sans l'exécuter, en analysant ses instructions, ses fonctions, ses données et sa structure.
- **Dynamic Analysis :** observer un programme pendant son exécution, suivre ses instructions, examiner ses registres et sa mémoire, et comprendre son comportement réel.

Les participants utiliseront principalement **Ghidra** pour l'analyse statique et **GDB** pour l'analyse dynamique.

### 🎯 Learning Objectives

À la fin du workshop, les participants devraient être capables de :

- Identifier et analyser un fichier exécutable.
- Comprendre le fonctionnement général d'un programme compilé.
- Comprendre la structure d'un binaire ELF.
- Identifier les protections d'un programme.
- Analyser des binaires stripped et non-stripped.
- Lire et interpréter des instructions assembleur.
- Identifier des fonctions, variables et structures de données.
- Comprendre les conventions d'appel et les registres.
- Utiliser Ghidra pour reconstruire la logique d'un programme.
- Utiliser GDB pour suivre son exécution.
- Comprendre la mémoire virtuelle, la Stack et le Heap.
- Effectuer un patch sur un binaire et vérifier son comportement.

---

# 0. Introduction to Reverse Engineering

## 0.1 What is Reverse Engineering?

**Reverse Engineering (rétro-ingénierie)** consiste à analyser un programme déjà compilé afin de comprendre son fonctionnement interne, sans nécessairement disposer de son code source.

Dans le développement classique, le programme suit ce chemin :

```text
Source Code
     |
     v
Compiler
     |
     v
Machine Code
     |
     v
Executable Binary
```

En reverse engineering, on part du binaire pour essayer de reconstruire sa logique :

```text
Executable Binary
     |
     v
Binary Analysis
     |
     v
Assembly / Decompilation
     |
     v
Program Logic Reconstruction
```

Il est important de comprendre qu'on ne récupère généralement pas le code source original. On reconstruit une représentation de son fonctionnement à partir des informations disponibles.

### Applications du Reverse Engineering

- **Malware Analysis :** comprendre le comportement d'un logiciel malveillant.
- **Vulnerability Research :** identifier des erreurs et des vulnérabilités.
- **Software Auditing :** étudier la sécurité d'un programme.
- **CTF :** résoudre des challenges de reverse engineering.
- **Debugging :** comprendre pourquoi un programme se comporte incorrectement.
- **Protocol Analysis :** comprendre le fonctionnement d'un protocole propriétaire.
- **Software Analysis :** étudier un programme sans disposer de ses sources.

## 0.2 Compilation Process

La compilation est le processus qui transforme un programme écrit dans un langage de programmation en instructions exécutables par un processeur.

Prenons un exemple en C :

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(5, 3);
    printf("%d\n", result);
    return 0;
}
```

Le processeur ne comprend pas directement le langage C. Le code doit être transformé en instructions machine.

### Les étapes de compilation

- [ ] **Preprocessing :** traite les directives du préprocesseur comme `#include` et `#define`.
- [ ] **Compilation :** transforme le code C en assembleur.
- [ ] **Assembly :** transforme l'assembleur en instructions machine et produit un fichier objet.
- [ ] **Linking :** assemble les fichiers objets et résout les références aux fonctions et bibliothèques nécessaires.

### Commandes de démonstration

```bash
gcc -E program.c -o program.i
gcc -S program.c -o program.s
gcc -c program.c -o program.o
gcc program.o -o program
```

**À retenir :** le binaire contient des instructions machine, mais aussi des données, des références, des informations de chargement et parfois des symboles qui facilitent son analyse.

## 0.3 Static Linking vs Dynamic Linking

Il existe deux principales méthodes pour intégrer les bibliothèques utilisées par un programme.

### Static Linking

Le code nécessaire des bibliothèques est intégré au binaire lors de l'édition de liens.

Avantages :
- Moins de dépendances externes à l'exécution.
- Certaines bibliothèques sont directement incluses dans le programme.

Inconvénients :
- Le binaire peut être plus volumineux.
- Les mises à jour des bibliothèques ne sont pas automatiquement répercutées dans le binaire existant.

### Dynamic Linking

Le programme utilise des bibliothèques partagées chargées pendant son exécution.

Sous Linux, elles utilisent généralement l'extension `.so` (Shared Object).

Exemple :

```bash
ldd ./program
```

Cette commande affiche les bibliothèques dynamiques dont dépend le programme.

**À comprendre :** un programme peut appeler une fonction comme `printf`, alors que son implémentation réelle se trouve dans une bibliothèque externe comme `libc`.

## 0.4 CPU Architecture

Une architecture processeur définit les instructions disponibles, les registres, les tailles de données et les conventions utilisées par le programme.

- [ ] **x86 :** architecture historiquement 32 bits.
- [ ] **x86-64 / AMD64 :** extension 64 bits de x86.
- [ ] **ARM :** famille d'architectures utilisée notamment sur les smartphones et certains ordinateurs.
- [ ] **Registers :** petites zones de stockage directement présentes dans le processeur.
- [ ] **Instruction Set Architecture (ISA) :** ensemble des instructions que le processeur peut exécuter.

Un binaire compilé pour x86-64 ne peut pas être interprété comme un binaire ARM, car les instructions et conventions peuvent être différentes.

## 0.5 Endianness

L'Endianness définit l'ordre dans lequel les octets d'une valeur sont stockés en mémoire.

Exemple :

```text
Value: 0x12345678
```

Little Endian :

```text
78 56 34 12
```

Big Endian :

```text
12 34 56 78
```

Les processeurs x86 et x86-64 utilisent le Little Endian.

Cette notion est essentielle lorsqu'on examine des valeurs en mémoire avec Ghidra ou GDB.

## 0.6 Executable File Formats

- [ ] **ELF (Executable and Linkable Format) :** format principalement utilisé sous Linux et dans plusieurs systèmes Unix.
- [ ] **PE (Portable Executable) :** format utilisé par Windows pour les `.exe` et `.dll`.
- [ ] **Mach-O :** format utilisé notamment par macOS.

Ce workshop se concentrera principalement sur ELF.

Un ELF contient notamment :
- Les instructions machine.
- Les données du programme.
- Les informations de chargement.
- Les symboles éventuellement disponibles.
- Les informations de relocation et de linkage.

---

# 1. Binary Reconnaissance

## Objective

Avant d'ouvrir Ghidra ou GDB, apprendre à identifier un binaire et à récupérer les informations disponibles.

L'objectif est de répondre aux questions suivantes :

- Quel est le format du fichier ?
- Quelle architecture utilise-t-il ?
- Est-il stripped ?
- Quelles bibliothèques utilise-t-il ?
- Quelles protections sont activées ?
- Quelles informations peut-on extraire sans l'exécuter ?

## 1.1 File Identification

- [ ] Utiliser `file` pour identifier le fichier.
- [ ] Identifier le format ELF, PE ou autre.
- [ ] Identifier l'architecture 32 ou 64 bits.
- [ ] Identifier l'Endianness.
- [ ] Identifier si le programme est PIE.
- [ ] Identifier s'il utilise des bibliothèques dynamiques.

### Commande

```bash
file ./challenge
```

Exemple de résultat :

```text
ELF 64-bit LSB pie executable, x86-64, dynamically linked
```

Explication :

- `ELF` : format du fichier.
- `64-bit` : architecture 64 bits.
- `LSB` : Least Significant Byte first, donc Little Endian.
- `PIE` : exécutable indépendant de son adresse de chargement.
- `x86-64` : architecture cible.
- `dynamically linked` : utilisation de bibliothèques dynamiques.

## 1.2 Extracting Strings

- [ ] Utiliser `strings`.
- [ ] Identifier les messages affichés par le programme.
- [ ] Rechercher les chaînes liées aux fonctionnalités.
- [ ] Identifier les messages d'erreur.
- [ ] Utiliser les chaînes comme indices pour retrouver les fonctions correspondantes dans Ghidra.

### Commande

```bash
strings ./challenge
```

Exemple de résultat :

```text
Enter password:
Access granted
Access denied
Incorrect password
```

Les chaînes peuvent révéler une partie de la logique du programme.

Attention : toutes les chaînes ne sont pas nécessairement visibles. Elles peuvent être encodées, compressées ou générées dynamiquement.

## 1.3 Hexadecimal Inspection

- [ ] Comprendre la représentation hexadécimale des octets.
- [ ] Identifier les signatures de fichiers.
- [ ] Examiner les données brutes.
- [ ] Comprendre la différence entre une valeur et sa représentation en mémoire.

### Commandes

```bash
xxd ./challenge
```

```bash
hexdump -C ./challenge
```

Exemple :

```text
00000000: 7f45 4c46 0201 0100 ...
```

Les premiers octets `7f 45 4c 46` correspondent à la signature ELF.

On appelle cela un **Magic Number**, une signature permettant d'identifier certains formats de fichiers.

## 1.4 ELF Header and Sections

- [ ] Comprendre l'ELF Header.
- [ ] Identifier le type de fichier ELF.
- [ ] Identifier l'architecture.
- [ ] Identifier le point d'entrée.
- [ ] Examiner les sections.
- [ ] Examiner les segments.
- [ ] Identifier les informations de linkage.
- [ ] Examiner les symboles disponibles.

### Commandes

```bash
readelf -h ./challenge
readelf -S ./challenge
readelf -l ./challenge
readelf -s ./challenge
readelf -d ./challenge
readelf -r ./challenge
```

| Option | Description |
|---|---|
| `-h` | ELF Header |
| `-S` | Sections Header |
| `-l` | Program Headers |
| `-s` | Symbol Table |
| `-d` | Dynamic Section |
| `-r` | Relocation Sections |

### Section vs Segment

Une **section** est une organisation logique du fichier. Elle sert notamment à structurer les instructions, les données et les informations symboliques.

Un **segment** est une unité utilisée notamment par le chargeur pour organiser le chargement du programme en mémoire.

Les sections sont particulièrement utiles pour l'analyse. Les segments sont importants pour comprendre le chargement et les permissions mémoire.

## 1.5 Dynamic Dependencies

- [ ] Identifier les bibliothèques dynamiques.
- [ ] Comprendre les dépendances du programme.
- [ ] Identifier la libc.
- [ ] Identifier le chargeur dynamique.
- [ ] Comprendre la différence entre fonctions internes et externes.

### Commandes

```bash
ldd ./challenge
```

Pour une inspection sans demander à `ldd` de résoudre les dépendances :

```bash
readelf -d ./challenge
```

Exemples de bibliothèques :

- `libc.so.6` : bibliothèque standard C.
- `libm.so.6` : fonctions mathématiques.
- `ld-linux-x86-64.so.2` : chargeur dynamique.

**Précaution :** ne pas utiliser `ldd` sur un exécutable inconnu et potentiellement malveillant sans environnement sécurisé.

---

# 2. Binary Protections

## Objective

Comprendre les protections couramment rencontrées dans les exécutables et leur influence sur l'analyse et le comportement du programme.

### Commande

```bash
checksec --file=./challenge
```

## 2.1 PIE — Position Independent Executable

- [ ] Comprendre ce qu'est PIE.
- [ ] Comprendre les adresses relatives à la base du programme.
- [ ] Identifier les différences entre PIE et non-PIE.
- [ ] Comprendre l'influence de PIE sur les adresses des fonctions.

PIE permet à l'exécutable d'être chargé à différentes adresses mémoire.

Sans PIE, certaines adresses du programme peuvent rester relativement prévisibles.

Avec PIE, la base de chargement de l'exécutable peut changer.

## 2.2 ASLR — Address Space Layout Randomization

- [ ] Comprendre le fonctionnement de l'ASLR.
- [ ] Identifier les régions mémoire concernées.
- [ ] Comprendre son lien avec PIE.
- [ ] Observer les changements d'adresses entre plusieurs exécutions.

ASLR est une protection du système d'exploitation qui randomise certaines adresses mémoire.

Elle peut concerner :
- La Stack.
- Le Heap.
- Les bibliothèques partagées.
- Les exécutables PIE.

**Différence :** PIE permet à un exécutable d'être chargé à différentes adresses. ASLR est le mécanisme qui randomise les adresses de chargement.

## 2.3 NX — No Execute

- [ ] Comprendre les permissions mémoire.
- [ ] Identifier les régions exécutables.
- [ ] Comprendre la différence entre lecture, écriture et exécution.
- [ ] Comprendre le rôle de NX.

NX empêche l'exécution d'instructions dans certaines régions mémoire qui ne sont pas destinées à contenir du code.

Par exemple, la Stack peut être marquée comme non exécutable.

## 2.4 Stack Canary

- [ ] Comprendre le principe du Canary.
- [ ] Comprendre son emplacement dans une Stack Frame.
- [ ] Comprendre son rôle dans la détection de corruptions de pile.

Un Stack Canary est une valeur placée dans certaines fonctions.

Avant de retourner de la fonction, le programme vérifie si cette valeur a été modifiée.

Si elle a changé, le programme peut interrompre son exécution.

## 2.5 RELRO

- [ ] Comprendre la GOT et la PLT.
- [ ] Comprendre le fonctionnement de la relocation.
- [ ] Identifier Partial RELRO et Full RELRO.

RELRO protège certaines structures utilisées par le mécanisme de linkage dynamique.

- **Partial RELRO :** protection partielle.
- **Full RELRO :** protection renforcée, avec notamment certaines structures rendues non modifiables après les relocations.

### Summary

| Protection | Description |
|---|---|
| PIE | Permet un chargement à différentes adresses |
| ASLR | Randomise les adresses mémoire |
| NX | Empêche l'exécution dans certaines zones |
| Canary | Détecte certaines corruptions de Stack |
| RELRO | Protège certaines structures de relocation |

Ces protections ne rendent pas un programme impossible à analyser. Elles compliquent principalement certaines techniques d'exploitation.

---

# 3. Stripped vs Non-stripped Binaries

## Objective

Comprendre pourquoi certains binaires conservent des informations symboliques tandis que d'autres n'en possèdent plus, et apprendre à analyser les deux types de fichiers.

## 3.1 What is a Symbol?

Un symbole est une information qui associe un nom à un élément du programme.

Exemple :

```c
int calculate_score(int a, int b) {
    return a + b;
}
```

Le symbole `calculate_score` permet d'identifier cette fonction par son nom.

Les symboles peuvent notamment concerner :
- Les fonctions.
- Les variables globales.
- Les objets externes.
- Les références utilisées lors du linkage.

## 3.2 Non-stripped Binary

- [ ] Identifier les noms de fonctions.
- [ ] Identifier les symboles.
- [ ] Exploiter les informations disponibles.
- [ ] Comprendre les avantages des symboles pendant l'analyse.

Un binaire non-stripped conserve généralement davantage d'informations symboliques.

Dans Ghidra, tu peux retrouver :

```text
calculate_score
main
check_password
```

Cela facilite l'analyse, car les noms donnent des indications sur le rôle des fonctions.

## 3.3 Stripped Binary

- [ ] Comprendre le stripping.
- [ ] Identifier les fonctions anonymes.
- [ ] Comprendre la suppression de certaines informations symboliques.
- [ ] Comprendre pourquoi le code machine reste présent.
- [ ] Apprendre à retrouver les fonctions sans leurs noms.

Un binaire stripped a subi une opération qui supprime certaines informations symboliques et éventuellement les informations de débogage.

Commande :

```bash
strip ./challenge
```

Une fonction peut alors apparaître sous un nom généré par Ghidra :

```text
FUN_00101149
```

Au lieu de :

```text
calculate_score
```

Le programme reste exécutable et analysable. Ce sont principalement les informations qui facilitaient l'identification qui ont disparu.

### Techniques d'analyse d'un binaire stripped

- [ ] Rechercher les chaînes de caractères.
- [ ] Identifier les références croisées (XREF).
- [ ] Étudier les appels de fonctions.
- [ ] Examiner les paramètres.
- [ ] Identifier les fonctions à partir de leur comportement.
- [ ] Analyser les instructions assembleur.
- [ ] Utiliser les breakpoints dans GDB.
- [ ] Reconstruire progressivement la logique du programme.

**Important :** stripped ne signifie pas chiffré ou obfusqué. Le programme conserve ses instructions machine.

---

# 4. Static Analysis — Ghidra

## Objective

Analyser un binaire sans l'exécuter afin de comprendre sa structure, identifier ses fonctions et reconstruire sa logique.

L'analyse statique consiste à étudier directement le fichier :
- Les instructions.
- Les fonctions.
- Les variables.
- Les données.
- Les structures.
- Les références entre les différentes parties du programme.

## 4.1 Introduction to Ghidra

Ghidra est un outil open source de reverse engineering développé par la NSA.

Il permet d'importer un binaire, d'analyser ses instructions, d'identifier ses fonctions et de produire une représentation pseudo-C du code.

### Installation et préparation

- [ ] Installer Ghidra.
- [ ] Créer un projet.
- [ ] Importer un binaire.
- [ ] Vérifier le format et l'architecture.
- [ ] Lancer Auto Analyze.
- [ ] Comprendre les différentes fenêtres.

### Main Components

**Listing**

Affiche les instructions assembleur, les adresses mémoire et les données identifiées.

Exemple :

```asm
MOV EAX, 5
ADD EAX, 3
RET
```

**Decompiler**

Affiche une représentation pseudo-C reconstruite à partir des instructions machine.

Exemple :

```c
int FUN_00101149(void) {
    return 8;
}
```

Cette représentation est plus facile à comprendre, mais ne correspond pas nécessairement au code source original.

**Symbol Tree**

Contient les fonctions, labels, symboles et autres éléments identifiés.

**Function Graph**

Représente graphiquement les blocs d'instructions et leurs connexions.

**Data Type Manager**

Permet de créer et gérer des types de données, notamment les structures.

**Bytes View**

Affiche les octets bruts du programme en hexadécimal.

**Program Trees**

Présente l'organisation des blocs et des sections du programme.

## 4.2 Understanding ELF Sections

- [ ] Identifier `.text`.
- [ ] Identifier `.data`.
- [ ] Identifier `.bss`.
- [ ] Identifier `.rodata`.
- [ ] Identifier `.symtab`.
- [ ] Identifier `.dynsym`.
- [ ] Identifier `.plt`.
- [ ] Identifier `.got`.
- [ ] Identifier `.init_array`.

### `.text`

Contient principalement les instructions machine exécutables.

C'est généralement là que se trouvent les fonctions du programme.

### `.data`

Contient les variables globales et statiques initialisées avec une valeur non nulle.

Exemple :

```c
int score = 100;
```

### `.bss`

Contient les variables globales et statiques non initialisées explicitement ou initialisées à zéro.

Exemple :

```c
int counter;
```

Cette section ne stocke généralement pas tous les octets de ces variables dans le fichier. L'espace mémoire correspondant est réservé lors du chargement.

### `.rodata`

Contient des données en lecture seule, notamment les constantes et les chaînes littérales.

Exemple :

```c
char *message = "Access granted";
```

### `.symtab`

Contient une table de symboles qui associe des noms à des éléments du programme.

Elle peut être supprimée lors du stripping.

### `.dynsym`

Contient les symboles nécessaires au linkage dynamique.

Elle peut rester présente même dans un binaire stripped.

### `.plt` — Procedure Linkage Table

Contient des mécanismes permettant de transférer l'exécution vers certaines fonctions externes.

### `.got` — Global Offset Table

Contient des adresses utilisées pour accéder à certains symboles externes.

La PLT et la GOT interviennent notamment lorsqu'un programme appelle des fonctions comme `printf` depuis la libc.

### `.init_array`

Contient des pointeurs vers des fonctions d'initialisation qui peuvent être exécutées avant `main`.

---

## 4.3 Function Analysis

## Objective

Apprendre à identifier une fonction, comprendre son rôle, ses paramètres, sa valeur de retour et son fonctionnement interne.

### What is a Function?

Une fonction est un bloc d'instructions qui réalise une tâche spécifique et qui peut être appelé depuis une autre partie du programme.

Exemple :

```c
int multiply(int a, int b) {
    return a * b;
}

int main() {
    int result = multiply(4, 5);
    return 0;
}
```

Le programme contient deux fonctions :
- `multiply` : effectue la multiplication.
- `main` : appelle `multiply`.

### Function Entry

- [ ] Identifier l'adresse de début d'une fonction.
- [ ] Identifier son adresse de fin.
- [ ] Comprendre comment Ghidra détecte les fonctions.

La Function Entry est l'adresse à laquelle commence une fonction.

Exemple :

```text
FUN_00101149
Address: 00101149
```

Cette adresse permet de retrouver la fonction dans le Listing ou de placer un breakpoint dans GDB.

### Function Parameters

- [ ] Identifier les paramètres.
- [ ] Comprendre comment ils sont transmis.
- [ ] Identifier les paramètres utilisés dans les opérations.

Les paramètres sont les valeurs reçues par une fonction.

Dans :

```c
int multiply(int a, int b)
```

Les paramètres sont `a` et `b`.

### Return Value

- [ ] Identifier les valeurs retournées.
- [ ] Comprendre le registre de retour.
- [ ] Suivre les instructions qui préparent le résultat.

La valeur de retour est le résultat renvoyé par une fonction à son appelant.

Sur x86-64, une valeur entière est généralement retournée dans `RAX`.

### Function Calls

- [ ] Identifier les appels de fonctions.
- [ ] Comprendre `CALL`.
- [ ] Comprendre `RET`.
- [ ] Identifier les fonctions appelées par une fonction.
- [ ] Identifier les fonctions qui appellent une fonction donnée.

`CALL` permet de transférer l'exécution vers une autre fonction en sauvegardant l'adresse de retour.

`RET` permet de revenir à l'adresse sauvegardée.

### Entry Point vs main

Il ne faut pas confondre le point d'entrée ELF et `main`.

- **Entry Point :** adresse à laquelle le chargeur commence l'exécution du programme.
- **main :** fonction principale d'un programme C, généralement appelée par le code de démarrage de la bibliothèque C.

Dans un binaire stripped, retrouver `main` peut demander de remonter depuis le point d'entrée et d'analyser les appels du code de démarrage.

---

## 4.4 Variable Analysis

## Objective

Apprendre à identifier les variables même lorsque leurs noms originaux ont disparu.

Une variable est un emplacement logique utilisé pour stocker une valeur.

Exemple :

```c
int age = 21;
char letter = 'A';
long long id = 123456789;
```

### Common Data Types

| Type | Taille courante sous Linux x86-64 | Description |
|---|---:|---|
| `char` | 1 octet | Caractère ou entier sur 8 bits |
| `short` | 2 octets | Entier court |
| `int` | 4 octets | Entier |
| `long` | 8 octets | Entier long |
| `long long` | 8 octets | Entier long long |
| `float` | 4 octets | Nombre flottant |
| `double` | 8 octets | Nombre flottant double précision |
| Pointeur | 8 octets | Adresse mémoire |

Les tailles dépendent de la plateforme et de l'ABI. Ce tableau correspond aux tailles courantes sur Linux x86-64.

### Understanding Bits and Bytes

- [ ] Comprendre le bit.
- [ ] Comprendre l'octet.
- [ ] Comprendre les tailles des types.
- [ ] Comprendre les valeurs binaires et hexadécimales.
- [ ] Comprendre Signed vs Unsigned.

Un bit représente une valeur binaire : `0` ou `1`.

Un octet contient 8 bits.

Un entier non signé sur 8 bits peut représenter des valeurs de 0 à 255.

### Assembly Memory Sizes

Dans les instructions x86, tu peux rencontrer :

| Mot-clé | Taille |
|---|---:|
| `BYTE` | 1 octet |
| `WORD` | 2 octets |
| `DWORD` | 4 octets |
| `QWORD` | 8 octets |

Exemple :

```asm
MOV BYTE PTR [RBP-0x1], 0x41
```

Cette instruction écrit un octet à l'adresse `RBP-0x1`.

```asm
MOV DWORD PTR [RBP-0x4], 0x64
```

Cette instruction écrit quatre octets.

Les tailles des opérations permettent de déduire le type probable des variables manipulées.

### Variable Types

**Local Variables**

Variables déclarées dans une fonction.

```c
void function() {
    int x = 10;
}
```

Elles sont généralement associées à la Stack Frame, mais peuvent être conservées dans des registres ou optimisées.

**Global Variables**

Variables déclarées en dehors des fonctions.

```c
int score = 100;
```

Elles sont généralement stockées dans `.data` ou `.bss`.

**Static Variables**

Variables dont la durée de vie s'étend sur toute l'exécution du programme.

```c
void counter() {
    static int value = 0;
    value++;
}
```

Elles conservent leur valeur entre les appels de la fonction.

**Constants**

Valeurs qui ne sont pas destinées à être modifiées.

Elles peuvent être intégrées directement dans les instructions ou stockées dans des sections de données en lecture seule.

**Temporary Values**

Valeurs intermédiaires utilisées pendant les calculs.

Elles peuvent être conservées dans des registres ou sur la Stack.

### Type Conversions

- [ ] Signed vs Unsigned.
- [ ] Integer vs Floating Point.
- [ ] Casts.
- [ ] Sign Extension.
- [ ] Zero Extension.
- [ ] Truncation.
- [ ] Integer Overflow.

Ces notions permettent de comprendre pourquoi une valeur peut être interprétée différemment selon sa taille et son type.

---

## 4.5 Data Structures Analysis

## Objective

Reconstruire les structures de données utilisées par un programme à partir des accès mémoire observés.

### Arrays

Un tableau est une collection d'éléments de même type stockés de manière contiguë en mémoire.

```c
int numbers[3] = {10, 20, 30};
```

Si un entier occupe 4 octets, les éléments se trouvent aux offsets :

```text
numbers + 0
numbers + 4
numbers + 8
```

En reverse engineering, des accès mémoire réguliers peuvent indiquer la présence d'un tableau.

### Pointers

Un pointeur est une variable qui contient une adresse mémoire.

```c
int x = 10;
int *ptr = &x;
```

- `x` contient la valeur 10.
- `ptr` contient l'adresse de `x`.
- `*ptr` permet d'accéder à la valeur située à cette adresse.

Il faut distinguer l'adresse d'une donnée et la donnée elle-même.

### Structures — `struct`

Une structure regroupe plusieurs membres qui peuvent être de types différents.

```c
struct Player {
    int id;
    char level;
    double score;
};
```

Chaque champ possède un offset par rapport au début de la structure.

En observant les accès mémoire à différents offsets depuis une même adresse de base, tu peux reconstruire une structure.

### Unions

Une union permet à plusieurs membres de partager la même zone mémoire.

```c
union Data {
    int number;
    float decimal;
};
```

Contrairement à une structure, les membres d'une union ne disposent pas chacun d'un espace mémoire indépendant.

### Enumerations — `enum`

Une énumération définit un ensemble de constantes nommées.

```c
enum State {
    STOPPED = 0,
    RUNNING = 1,
    FINISHED = 2
};
```

Dans un binaire, tu peux suspecter une énumération lorsqu'une variable est comparée à plusieurs constantes représentant différents états.

### Padding and Alignment

Le compilateur peut insérer des octets supplémentaires entre les membres d'une structure pour respecter les contraintes d'alignement.

Exemple :

```c
struct Example {
    char a;
    int b;
};
```

Même si `char` fait 1 octet et `int` 4 octets, la structure peut occuper 8 octets.

Il ne faut donc pas déduire la taille d'une structure en additionnant uniquement les tailles de ses membres.

---

## 4.6 Decompiler Analysis

## Objective

Comprendre comment passer des instructions assembleur à une représentation pseudo-C.

Le décompilateur de Ghidra essaie de reconstruire une représentation lisible du programme à partir du code machine.

Exemple :

```c
int check(int password) {
    if (password == 1234) {
        return 1;
    }

    return 0;
}
```

Une représentation possible dans Ghidra :

```c
int FUN_00101149(int param_1) {
    if (param_1 == 0x4d2) {
        return 1;
    }

    return 0;
}
```

Explication :

- `FUN_00101149` est un nom généré par Ghidra.
- `param_1` est un paramètre dont le nom original n'est pas connu.
- `0x4d2` est la représentation hexadécimale de 1234.

### Checklist

- [ ] Comprendre le pseudo-code décompilé.
- [ ] Faire le lien entre pseudo-C et assembleur.
- [ ] Identifier les conditions.
- [ ] Identifier les boucles.
- [ ] Comprendre les opérations arithmétiques.
- [ ] Comprendre les opérations logiques.
- [ ] Identifier les appels de fonctions.
- [ ] Identifier les valeurs de retour.
- [ ] Renommer les fonctions.
- [ ] Renommer les variables.
- [ ] Corriger les types lorsque nécessaire.
- [ ] Vérifier les hypothèses dans le Listing.

**Important :** le décompilateur ne retrouve pas le code source original. Il reconstruit une représentation plausible à partir des instructions machine.

Les optimisations du compilateur peuvent également modifier fortement la structure apparente du code.

---

## 4.7 Control Flow Graph — CFG

Le Control Flow Graph est une représentation graphique des différents chemins d'exécution possibles d'une fonction.

Un programme peut :
- Exécuter des instructions séquentiellement.
- Prendre des décisions.
- Effectuer des boucles.
- Sauter vers d'autres blocs.
- Appeler d'autres fonctions.

### Basic Block

Un Basic Block est un ensemble d'instructions exécutées séquentiellement, sans branchement interne.

### Branch

Une Branch représente un chemin possible dans le programme.

### Condition

Une condition détermine quel chemin sera suivi.

### Loop

Une boucle permet de répéter un ensemble d'instructions.

### Checklist

- [ ] Identifier les Basic Blocks.
- [ ] Comprendre les conditions.
- [ ] Identifier les branches.
- [ ] Identifier les boucles.
- [ ] Comprendre les sauts conditionnels.
- [ ] Utiliser Function Graph dans Ghidra.
- [ ] Reconstruire la logique générale de la fonction.

---

## 4.8 Cross References — XREF

Une Cross Reference est une référence qui indique qu'un élément du programme est utilisé depuis un autre emplacement.

Exemple :

Tu trouves la chaîne :

```text
Access denied
```

En recherchant ses références, tu peux retrouver les fonctions qui l'utilisent.

### Types de références

- **Code Reference :** référence depuis une instruction.
- **Data Reference :** référence vers une donnée.
- **Call Reference :** référence correspondant à un appel de fonction.

### Checklist

- [ ] Rechercher les références d'une chaîne.
- [ ] Identifier les fonctions qui utilisent une variable.
- [ ] Identifier les fonctions qui appellent une autre fonction.
- [ ] Remonter vers la logique qui utilise une donnée.
- [ ] Utiliser les XREF pour analyser un binaire stripped.

Les XREF sont particulièrement utiles lorsque les noms des fonctions ne sont plus disponibles.

---

## 4.9 Calling Conventions

Une Calling Convention définit comment les arguments sont transmis aux fonctions, comment les valeurs sont retournées et quels registres doivent être préservés.

Exemple :

```c
int add(int a, int b) {
    return a + b;
}
```

Sous Linux x86-64 avec System V AMD64 :

| Argument | Registre |
|---|---|
| 1er | RDI |
| 2e | RSI |
| 3e | RDX |
| 4e | RCX |
| 5e | R8 |
| 6e | R9 |

La valeur de retour entière est généralement placée dans `RAX`.

Exemple :

```asm
MOV EDI, 5
MOV ESI, 3
CALL add
```

La fonction reçoit 5 dans `EDI` et 3 dans `ESI`.

### Windows x64

Sous Windows x64, les quatre premiers arguments entiers ou pointeurs sont généralement transmis dans :

```text
RCX
RDX
R8
R9
```

### Checklist

- [ ] Comprendre les Calling Conventions.
- [ ] Identifier les arguments.
- [ ] Identifier les registres de retour.
- [ ] Comprendre les registres préservés.
- [ ] Comprendre les registres non préservés.
- [ ] Comparer System V AMD64 et Microsoft x64.
- [ ] Identifier les instructions `CALL` et `RET`.

### Important Registers

| Register | Rôle |
|---|---|
| RAX | Accumulateur et registre de retour courant |
| RBX | Registre général préservé |
| RCX | Registre général et argument selon l'ABI |
| RDX | Registre général et argument selon l'ABI |
| RSI | Source Index, argument System V |
| RDI | Destination Index, premier argument System V |
| RSP | Stack Pointer |
| RBP | Base Pointer |
| RIP | Instruction Pointer |

### Important Instructions

| Instruction | Description |
|---|---|
| MOV | Copie une valeur |
| LEA | Calcule une adresse effective |
| ADD | Addition |
| SUB | Soustraction |
| MUL / IMUL | Multiplication |
| DIV / IDIV | Division |
| CMP | Compare deux valeurs et modifie les flags |
| TEST | Effectue un AND logique pour modifier les flags |
| JMP | Saut inconditionnel |
| JE | Saut si égalité |
| JNE | Saut si différent |
| JG | Saut si supérieur en signé |
| JL | Saut si inférieur en signé |
| PUSH | Empile une valeur |
| POP | Retire une valeur de la pile |
| CALL | Appelle une fonction |
| RET | Retourne à l'appelant |

---

# 5. Binary Patching

## Objective

Apprendre à modifier directement les instructions d'un binaire pour changer son comportement, puis vérifier que les modifications ont été correctement appliquées.

## 5.1 What is Patching?

Le patching consiste à modifier directement les instructions ou les données d'un programme compilé.

Contrairement au développement classique, tu n'as pas nécessairement besoin du code source.

Workflow classique :

```text
Source Code
    |
    v
Modification
    |
    v
Compilation
    |
    v
New Binary
```

Workflow de patching :

```text
Original Binary
    |
    v
Binary Analysis
    |
    v
Instruction Modification
    |
    v
Patched Binary
```

### Applications

- Modifier une condition.
- Modifier une constante.
- Changer un comportement dans un programme de test.
- Étudier l'effet d'une instruction.
- Comprendre la logique de validation.

## 5.2 Instruction Patching

Exemple de code C :

```c
int check(int x) {
    if (x == 10) {
        return 1;
    }

    return 0;
}
```

Une représentation assembleur possible :

```asm
CMP EDI, 0xA
JNE 0x...
MOV EAX, 1
RET
```

Explication :

- `CMP` compare l'argument avec 10.
- `JNE` effectue un saut si les valeurs sont différentes.
- `MOV EAX, 1` prépare la valeur de retour.
- `RET` retourne à l'appelant.

### Checklist

- [ ] Identifier la fonction à modifier.
- [ ] Identifier la condition.
- [ ] Comprendre l'instruction assembleur.
- [ ] Identifier les instructions qui dépendent du résultat.
- [ ] Comprendre la taille des instructions.
- [ ] Utiliser Patch Instruction dans Ghidra.
- [ ] Vérifier les modifications.
- [ ] Exporter le binaire modifié.

## 5.3 Instruction Size

Sur x86-64, les instructions ont des tailles variables.

Elles peuvent occuper 2, 3, 5 octets ou davantage.

Il est donc important de comprendre qu'une modification peut affecter les instructions suivantes si elle change la taille ou l'organisation du code.

### À maîtriser

- [ ] Comprendre la représentation hexadécimale des instructions.
- [ ] Comprendre la taille des instructions.
- [ ] Comprendre les offsets.
- [ ] Comprendre les sauts relatifs.
- [ ] Vérifier les adresses après patching.

## 5.4 Verify the Patch

Après la modification :

```bash
sha256sum original patched
```

Cette commande calcule les empreintes SHA-256 des deux fichiers.

Pour comparer les octets :

```bash
cmp -l original patched
```

Ou :

```bash
xxd original
xxd patched
```

### Checklist

- [ ] Conserver une copie du binaire original.
- [ ] Comparer les deux fichiers.
- [ ] Vérifier les instructions modifiées.
- [ ] Réouvrir le fichier patché dans Ghidra.
- [ ] Vérifier que le patch est présent.
- [ ] Exécuter le programme dans un environnement contrôlé.
- [ ] Tester le nouveau comportement.
- [ ] Vérifier que le programme fonctionne correctement.

---

# 6. Dynamic Analysis — GDB

## Objective

Observer le programme pendant son exécution afin de comprendre les instructions exécutées, les modifications des registres et le comportement de la mémoire.

Contrairement à l'analyse statique, l'analyse dynamique permet de voir les valeurs réelles utilisées par le programme.

On peut notamment observer :
- Les registres.
- La mémoire.
- Les arguments des fonctions.
- Les valeurs de retour.
- Les appels de fonctions.
- Les interactions avec le système d'exploitation.

## 6.1 Introduction to GDB

GDB (GNU Debugger) est un débogueur qui permet de contrôler et d'observer l'exécution d'un programme.

Il permet de :
- Démarrer un programme.
- Mettre l'exécution en pause.
- Placer des breakpoints.
- Exécuter les instructions une par une.
- Examiner les registres.
- Examiner la mémoire.
- Suivre les appels de fonctions.

### Starting GDB

```bash
gdb ./challenge
```

### Extensions

**GEF :** extension de GDB qui ajoute des commandes et des visualisations utiles pour le debugging et l'analyse bas niveau.

**pwndbg :** extension qui améliore l'expérience de debugging, notamment avec des vues des registres, de la Stack et de l'assembleur.

### Checklist

- [ ] Installer GDB.
- [ ] Installer GEF ou pwndbg.
- [ ] Comprendre l'interface.
- [ ] Comprendre le chargement du programme.
- [ ] Configurer le désassemblage Intel.
- [ ] Comprendre l'effet de l'ASLR.
- [ ] Utiliser l'aide intégrée.

---

## 6.2 Essential GDB Commands

| Commande | Description |
|---|---|
| `run` | Démarre le programme |
| `start` | Commence à l'entrée de main si disponible |
| `continue` | Reprend l'exécution |
| `next` | Passe à la prochaine ligne sans entrer dans les fonctions |
| `step` | Passe à la prochaine ligne en entrant dans les fonctions |
| `nexti` | Exécute une instruction sans entrer dans un appel |
| `stepi` | Exécute une instruction en entrant dans un appel |
| `finish` | Continue jusqu'au retour de la fonction |
| `quit` | Quitte GDB |
| `help` | Affiche l'aide |

### Source-level vs Instruction-level Debugging

- `next` et `step` travaillent principalement au niveau du code source.
- `nexti` et `stepi` travaillent au niveau des instructions machine.

Lorsqu'on analyse un binaire stripped, les commandes basées sur l'assembleur deviennent particulièrement importantes.

---

## 6.3 Binary and Process Information

L'objectif est de savoir quelles informations GDB peut récupérer sur le fichier et le processus en cours.

### `info files`

```gdb
info files
```

Affiche des informations sur le fichier chargé, notamment les sections et certaines adresses.

### `info functions`

```gdb
info functions
```

Affiche les fonctions connues de GDB.

Sur un binaire stripped, certaines fonctions peuvent ne plus avoir de noms exploitables.

### `info variables`

```gdb
info variables
```

Affiche les variables connues de GDB.

Cette commande dépend des symboles disponibles et ne permet pas de retrouver automatiquement toutes les variables d'un binaire stripped.

### `info sharedlibrary`

```gdb
info sharedlibrary
```

Affiche les bibliothèques partagées chargées dans le processus.

### `info proc mappings`

```gdb
info proc mappings
```

Affiche les régions mémoire associées au processus sous Linux.

### `maintenance info sections`

```gdb
maintenance info sections
```

Affiche les sections connues par GDB.

### Checklist

- [ ] Identifier le fichier chargé.
- [ ] Identifier les fonctions connues.
- [ ] Comprendre les informations symboliques.
- [ ] Identifier les bibliothèques chargées.
- [ ] Examiner les mappings mémoire.
- [ ] Identifier les sections connues par GDB.

---

## 6.4 Register Analysis

Un registre est une petite zone de stockage directement située dans le processeur.

Les registres sont utilisés pour stocker temporairement des valeurs, des adresses et des résultats d'opérations.

### Commande

```gdb
info registers
```

Exemple :

```text
rax  0x8
rdi  0x5
rsi  0x3
rip  0x401149
rsp  0x7fffffffe120
```

Interprétation :

- `RAX` : contient ici la valeur 8.
- `RDI` : contient ici la valeur 5.
- `RSI` : contient ici la valeur 3.
- `RIP` : adresse de l'instruction actuelle ou de la prochaine instruction à exécuter.
- `RSP` : adresse du sommet de la Stack.

### Examining Registers

```gdb
p $rax
p $rsp
p $rip
```

Pour afficher une valeur en hexadécimal :

```gdb
p/x $rax
```

### Checklist

- [ ] Afficher les registres.
- [ ] Comprendre les registres généraux.
- [ ] Comprendre RIP.
- [ ] Comprendre RSP.
- [ ] Comprendre RBP.
- [ ] Identifier les arguments des fonctions.
- [ ] Observer l'évolution des registres.
- [ ] Comparer les valeurs avant et après une instruction.

---

## 6.5 Breakpoints

Un Breakpoint est un point d'arrêt qui suspend temporairement l'exécution du programme lorsqu'un emplacement précis est atteint.

### Function Breakpoint

```gdb
break main
```

Place un breakpoint sur `main` lorsque GDB connaît ce symbole.

### Address Breakpoint

```gdb
break *0x401149
```

Place un breakpoint à une adresse précise.

Cette méthode est utile pour les binaires stripped.

### Listing Breakpoints

```gdb
info breakpoints
```

### Removing Breakpoints

```gdb
delete
```

### Conditional Breakpoint

```gdb
break check if x == 10
```

Le breakpoint ne s'active que lorsque la condition est satisfaite, si GDB connaît cette variable.

### Watchpoint

```gdb
watch variable
```

Un Watchpoint permet de surveiller une variable ou une adresse mémoire et de suspendre l'exécution lorsqu'elle est modifiée.

### Checklist

- [ ] Créer un breakpoint.
- [ ] Créer un breakpoint sur une fonction.
- [ ] Créer un breakpoint sur une adresse.
- [ ] Créer un breakpoint conditionnel.
- [ ] Afficher les breakpoints.
- [ ] Supprimer un breakpoint.
- [ ] Comprendre les watchpoints.

---

## 6.6 Memory Examination

La commande `x` signifie **examine memory**.

Elle permet d'afficher le contenu d'une adresse mémoire.

### Syntax

```gdb
x/[count][format][size] address
```

### Formats

| Format | Description |
|---|---|
| `x` | Hexadécimal |
| `d` | Décimal signé |
| `u` | Décimal non signé |
| `t` | Binaire |
| `c` | Caractère |
| `s` | Chaîne de caractères |
| `i` | Instructions assembleur |

### Sizes

| Taille | Description |
|---|---|
| `b` | Byte : 1 octet |
| `h` | Halfword : 2 octets |
| `w` | Word : 4 octets |
| `g` | Giant Word : 8 octets |

### Examples

Afficher 16 octets en hexadécimal :

```gdb
x/16xb $rsp
```

Afficher 8 unités de 8 octets :

```gdb
x/8xg $rsp
```

Lire une chaîne :

```gdb
x/s 0x404000
```

Afficher 10 instructions :

```gdb
x/10i $rip
```

### Variable Examination

Si GDB connaît une variable :

```gdb
p value
p &value
x/wd &value
x/wx &value
```

- `p value` : affiche sa valeur.
- `p &value` : affiche son adresse.
- `x/wd` : examine quatre octets en décimal.
- `x/wx` : examine quatre octets en hexadécimal.

### Checklist

- [ ] Lire la mémoire en hexadécimal.
- [ ] Lire la mémoire en décimal.
- [ ] Lire une chaîne de caractères.
- [ ] Examiner les instructions.
- [ ] Examiner une variable.
- [ ] Suivre un pointeur.
- [ ] Identifier les adresses virtuelles.
- [ ] Comparer la mémoire avant et après une instruction.

---

# 7. Process Memory Layout

## Objective

Comprendre comment le système organise la mémoire d'un processus et comment les différentes régions sont utilisées.

## 7.1 Virtual Memory

La mémoire virtuelle est un mécanisme qui donne à chaque processus l'impression de disposer de son propre espace mémoire.

Une adresse virtuelle n'est pas nécessairement une adresse physique réelle dans la RAM.

La MMU (Memory Management Unit) participe à la traduction des adresses virtuelles en adresses physiques, en collaboration avec les mécanismes du système d'exploitation.

Exemple :

```text
0x7fffffffe120
```

Cette adresse observée dans GDB est une adresse virtuelle du processus.

### Checklist

- [ ] Comprendre les adresses virtuelles.
- [ ] Comprendre les adresses physiques.
- [ ] Comprendre le rôle de la MMU.
- [ ] Comprendre les permissions mémoire.
- [ ] Examiner les mappings avec GDB.

## 7.2 Stack

La Stack (pile) est une région mémoire utilisée notamment pour gérer les appels de fonctions.

Elle suit généralement le principe LIFO :

**Last In, First Out :** le dernier élément ajouté est le premier retiré.

Exemple :

```c
void function() {
    int x = 10;
    int y = 20;
}
```

Lors de l'appel de la fonction, une Stack Frame est généralement créée pour gérer les informations nécessaires à son exécution.

### Stack Frame

Une Stack Frame est l'ensemble des informations associées à une activation particulière d'une fonction.

Elle peut contenir :
- Les variables locales.
- Les registres sauvegardés.
- Les informations de retour.
- Les données temporaires.
- Certaines copies des arguments.

Les variables locales ne sont toutefois pas obligatoirement toutes stockées sur la Stack : le compilateur peut les placer dans des registres ou les optimiser.

### RSP — Stack Pointer

RSP contient l'adresse du sommet de la Stack.

Sur x86-64, la Stack grandit généralement vers les adresses plus basses.

### RBP — Base Pointer

RBP est souvent utilisé comme référence pour accéder aux variables locales et aux arguments.

### Return Address

Lorsqu'une fonction est appelée avec `CALL`, l'adresse de retour est sauvegardée sur la Stack.

`RET` utilise cette adresse pour reprendre l'exécution après l'appel.

### Stack Prologue Example

```asm
PUSH RBP
MOV RBP, RSP
SUB RSP, 0x20
```

Explication :

1. Sauvegarder l'ancien RBP.
2. Définir le nouveau RBP.
3. Réserver 32 octets pour la Stack Frame.

Ce prologue est courant, mais les compilateurs peuvent produire d'autres formes, notamment avec les optimisations.

### Checklist

- [ ] Comprendre la Stack.
- [ ] Comprendre LIFO.
- [ ] Comprendre Stack Frame.
- [ ] Comprendre RSP.
- [ ] Comprendre RBP.
- [ ] Comprendre Return Address.
- [ ] Comprendre PUSH et POP.
- [ ] Comprendre CALL et RET.
- [ ] Observer la Stack dans GDB.
- [ ] Examiner les appels imbriqués.

## 7.3 Heap

Le Heap (tas) est une région mémoire utilisée pour les allocations dynamiques.

Contrairement aux variables locales dont la durée de vie est généralement liée à une fonction, les données allouées dynamiquement peuvent rester disponibles après la fin de la fonction qui les a créées.

Exemple :

```c
#include <stdlib.h>

int main() {
    int *numbers = malloc(10 * sizeof(int));

    free(numbers);
    return 0;
}
```

### Allocation Functions

**malloc(size)**

Demande une allocation mémoire de la taille indiquée.

**calloc(n, size)**

Demande une allocation pour plusieurs éléments et initialise les octets à zéro.

**realloc(ptr, size)**

Tente de redimensionner une allocation existante.

**free(ptr)**

Libère une allocation précédemment obtenue.

### Memory Errors

**Memory Leak :** une allocation n'est pas libérée alors qu'elle n'est plus nécessaire.

**Use After Free :** utilisation d'une adresse après la libération de l'allocation correspondante.

**Double Free :** libération répétée de la même allocation.

**Dangling Pointer :** pointeur qui continue de référencer une zone mémoire qui n'est plus valide.

**Heap Corruption :** endommagement des structures ou données gérées par l'allocateur.

### Checklist

- [ ] Comprendre le Heap.
- [ ] Comprendre les allocations dynamiques.
- [ ] Comprendre malloc.
- [ ] Comprendre calloc.
- [ ] Comprendre realloc.
- [ ] Comprendre free.
- [ ] Identifier une allocation pendant l'exécution.
- [ ] Examiner les pointeurs.
- [ ] Comprendre les erreurs mémoire.

## 7.4 Other Memory Regions

### Text Segment

Contient principalement les instructions exécutables du programme.

### Data Segment

Contient les variables globales et statiques initialisées.

### BSS Segment

Contient les variables globales et statiques non initialisées ou initialisées à zéro.

### Read-Only Data

Contient des données qui ne sont normalement pas destinées à être modifiées, comme les chaînes littérales.

### Memory Mapping

Le mécanisme `mmap` permet de mapper des fichiers ou des régions anonymes dans l'espace mémoire d'un processus.

Il est utilisé notamment pour :
- Charger des bibliothèques.
- Mapper des fichiers.
- Réserver des régions mémoire.
- Gérer certaines allocations.

### Checklist

- [ ] Identifier les différentes régions mémoire.
- [ ] Comprendre les permissions `r`, `w`, `x`.
- [ ] Identifier les bibliothèques mappées.
- [ ] Comprendre les mappings anonymes.
- [ ] Comprendre mmap.
- [ ] Utiliser `info proc mappings`.

## 7.5 Stack vs Heap

| Critère | Stack | Heap |
|---|---|---|
| Utilisation | Appels et données temporaires | Allocations dynamiques |
| Gestion | Principalement automatique | Allocateur mémoire |
| Durée de vie | Généralement liée à la fonction | Dépend de l'allocation |
| Accès | RSP, RBP et références | Pointeurs |
| Erreurs typiques | Stack overflow, corruption | Memory leak, use-after-free, corruption |

Attention : toutes les variables locales ne sont pas forcément sur la Stack. Le compilateur peut utiliser les registres ou supprimer certaines variables grâce aux optimisations.

---

# 8. Execution Flow Analysis

## Objective

Apprendre à suivre le chemin d'exécution du programme et comprendre les relations entre les fonctions.

## 8.1 Instruction-by-Instruction Execution

- [ ] Utiliser `stepi`.
- [ ] Utiliser `nexti`.
- [ ] Observer RIP.
- [ ] Observer les registres.
- [ ] Examiner les instructions exécutées.
- [ ] Comprendre les sauts conditionnels.
- [ ] Identifier les appels de fonctions.
- [ ] Suivre les valeurs de retour.

L'exécution instruction par instruction permet de voir précisément comment le processeur transforme l'état du programme.

## 8.2 Call Stack and Backtrace

La Call Stack représente l'enchaînement des appels de fonctions qui ont conduit à la position actuelle du programme.

Exemple :

```c
void c() {
    // ...
}

void b() {
    c();
}

void a() {
    b();
}

int main() {
    a();
}
```

Si le programme est actuellement dans `c`, la pile d'appels peut ressembler à :

```text
c()
b()
a()
main()
```

### Commands

```gdb
backtrace
```

ou :

```gdb
bt
```

Affiche la pile d'appels.

```gdb
frame 1
```

Sélectionne une frame.

```gdb
info frame
```

Affiche les informations de la frame actuelle.

### Checklist

- [ ] Comprendre la Call Stack.
- [ ] Identifier les fonctions appelantes.
- [ ] Utiliser backtrace.
- [ ] Changer de frame.
- [ ] Examiner une Stack Frame.
- [ ] Comprendre les appels imbriqués.

---

# 9. System Calls and Library Analysis

## Objective

Comprendre comment un programme interagit avec les bibliothèques et le système d'exploitation.

## 9.1 Function Call vs System Call

**Function Call :** appel d'une fonction dans le programme ou dans une bibliothèque.

**System Call :** demande adressée au noyau du système d'exploitation pour effectuer une opération sur une ressource système.

Exemple :

```text
Application
    |
    v
Library Function
    |
    v
System Call
    |
    v
Kernel
```

Une fonction de bibliothèque peut effectuer un ou plusieurs appels système, mais toutes les fonctions de bibliothèque ne sont pas des appels système.

## 9.2 Common System Calls

| Appel | Description |
|---|---|
| `read` | Lire depuis un descripteur |
| `write` | Écrire vers un descripteur |
| `openat` | Ouvrir un fichier |
| `close` | Fermer un descripteur |
| `mmap` | Mapper une région mémoire |
| `mprotect` | Modifier les permissions mémoire |
| `exit` | Terminer un processus |

## 9.3 strace

`strace` permet d'observer les appels système effectués par un programme.

```bash
strace ./challenge
```

Il permet notamment de voir :
- Les fichiers ouverts.
- Les lectures et écritures.
- Les interactions avec le système.
- Les appels système.
- Les erreurs retournées par le noyau.

## 9.4 ltrace

`ltrace` permet d'observer certains appels aux fonctions de bibliothèques dynamiques.

```bash
ltrace ./challenge
```

Exemple de sortie :

```text
strcmp("hello", "world")
printf("Access denied\n")
```

Cela permet notamment d'identifier des fonctions de bibliothèque utilisées par le programme.

## 9.5 GDB catch syscall

```gdb
catch syscall
```

Permet d'intercepter les appels système.

### Checklist

- [ ] Comprendre Function Call vs System Call.
- [ ] Identifier les appels système.
- [ ] Utiliser strace.
- [ ] Utiliser ltrace.
- [ ] Utiliser catch syscall.
- [ ] Comprendre le rôle du noyau.
- [ ] Comprendre les interactions avec les bibliothèques.

---

# 10. Static Analysis vs Dynamic Analysis

Les deux approches sont complémentaires.

| Static Analysis | Dynamic Analysis |
|---|---|
| Analyse sans exécution | Analyse pendant l'exécution |
| Étudie les instructions | Observe les instructions exécutées |
| Étudie les fonctions | Observe les appels de fonctions |
| Reconstruit les structures | Observe les valeurs réelles |
| Peut explorer du code non exécuté | Dépend des chemins exécutés |
| Outils : Ghidra, readelf | Outils : GDB, strace |

## Static Analysis — Advantages

- Permet d'étudier l'ensemble du binaire.
- Permet d'identifier les fonctions et les relations.
- Permet de reconstruire les structures.
- Ne nécessite pas l'exécution du programme.

## Static Analysis — Limitations

- Les optimisations compliquent parfois la lecture.
- Les noms peuvent avoir disparu.
- Le pseudo-code n'est pas toujours fidèle au code source.
- Certaines données peuvent être générées dynamiquement.

## Dynamic Analysis — Advantages

- Permet d'observer les valeurs réelles.
- Permet de suivre les registres.
- Permet d'observer la mémoire.
- Permet de vérifier les hypothèses statiques.

## Dynamic Analysis — Limitations

- Seuls les chemins exécutés sont observés.
- L'analyse peut dépendre des entrées fournies.
- L'environnement peut influencer le comportement.
- Certaines protections peuvent compliquer le debugging.

## Combined Workflow

```text
1. Binary Reconnaissance
          |
          v
2. Static Analysis (Ghidra)
          |
          v
3. Identify Interesting Function
          |
          v
4. Dynamic Analysis (GDB)
          |
          v
5. Verify Hypotheses
          |
          v
6. Patch and Test
```

---

# 11. Practical Labs

## Objective

Mettre en application les notions étudiées à travers un programme C préparé spécialement pour le workshop.

L'idéal est de compiler plusieurs versions du même programme :
- Une version avec symboles.
- Une version stripped.
- Une version compilée avec `-O0`.
- Une version compilée avec `-O2`.

Cela permet de comparer les effets des symboles et des optimisations.

## Lab 1 — Binary Reconnaissance

### Tasks

- [ ] Recevoir un binaire.
- [ ] Identifier son format.
- [ ] Identifier son architecture.
- [ ] Vérifier ses protections.
- [ ] Extraire ses chaînes.
- [ ] Identifier ses bibliothèques.
- [ ] Examiner son ELF Header.
- [ ] Identifier s'il est stripped.

### Expected Result

Les participants doivent être capables de présenter les caractéristiques générales du binaire avant même de l'ouvrir dans Ghidra.

## Lab 2 — Static Analysis with Ghidra

### Tasks

- [ ] Importer le binaire.
- [ ] Lancer Auto Analyze.
- [ ] Identifier le point d'entrée.
- [ ] Retrouver `main`, si possible.
- [ ] Identifier les fonctions importantes.
- [ ] Analyser une fonction de validation.
- [ ] Identifier ses paramètres.
- [ ] Identifier ses variables.
- [ ] Identifier les types de données.
- [ ] Examiner les XREF.
- [ ] Comprendre le CFG.
- [ ] Reconstituer le pseudo-code.

### Expected Result

Les participants doivent être capables d'expliquer le fonctionnement général d'une fonction sans exécuter le programme.

## Lab 3 — Dynamic Analysis with GDB

### Tasks

- [ ] Lancer le programme dans GDB.
- [ ] Placer un breakpoint sur une fonction.
- [ ] Observer les registres.
- [ ] Identifier les arguments.
- [ ] Examiner RIP.
- [ ] Examiner RSP et RBP.
- [ ] Lire la Stack.
- [ ] Identifier une allocation Heap.
- [ ] Examiner les pointeurs.
- [ ] Observer les modifications mémoire.
- [ ] Suivre l'exécution instruction par instruction.
- [ ] Comparer les observations avec Ghidra.

### Expected Result

Les participants doivent être capables de suivre une fonction pendant son exécution et d'expliquer les modifications de l'état du programme.

## Lab 4 — Binary Patching

### Tasks

- [ ] Identifier une condition dans Ghidra.
- [ ] Comprendre les instructions correspondantes.
- [ ] Identifier l'instruction à modifier.
- [ ] Effectuer un patch contrôlé.
- [ ] Exporter le binaire modifié.
- [ ] Comparer le binaire original et le patché.
- [ ] Vérifier les instructions.
- [ ] Exécuter le programme patché.
- [ ] Observer le nouveau comportement.

### Expected Result

Les participants doivent comprendre comment une modification d'instruction peut changer le comportement d'un programme.

## Lab 5 — Final Challenge

### Tasks

- [ ] Recevoir un binaire inconnu.
- [ ] Effectuer une reconnaissance initiale.
- [ ] Identifier ses protections.
- [ ] Déterminer s'il est stripped.
- [ ] Analyser ses fonctions.
- [ ] Retrouver une fonction cible.
- [ ] Comprendre sa logique.
- [ ] Vérifier son comportement dans GDB.
- [ ] Examiner les registres et la mémoire.
- [ ] Présenter les conclusions de l'analyse.

### Expected Result

Chaque participant doit être capable de présenter une analyse argumentée du programme et d'expliquer comment il a identifié son fonctionnement.

---

# 12. Additional Concepts to Master

Ces notions ne sont pas nécessairement prioritaires pour une première initiation, mais elles sont importantes pour approfondir le reverse engineering.

## 12.1 Compiler Optimizations

- [ ] Comprendre `-O0`.
- [ ] Comprendre `-O1`.
- [ ] Comprendre `-O2`.
- [ ] Comparer le code assembleur.
- [ ] Comprendre l'inlining.
- [ ] Comprendre l'élimination du code mort.
- [ ] Comprendre l'optimisation des variables.
- [ ] Comprendre pourquoi certaines fonctions disparaissent ou sont fusionnées.

Les optimisations modifient la représentation du programme sans nécessairement modifier son résultat fonctionnel.

## 12.2 Debug Symbols and DWARF

- [ ] Comprendre les informations de débogage.
- [ ] Comprendre DWARF.
- [ ] Comprendre le lien entre le code source et les instructions.
- [ ] Comprendre les informations sur les variables.
- [ ] Comprendre pourquoi GDB peut afficher des lignes source.

DWARF est un format utilisé pour stocker des informations de débogage, notamment les correspondances entre le code source, les instructions et les variables.

## 12.3 Dynamic Loader

- [ ] Comprendre le rôle du chargeur dynamique.
- [ ] Comprendre le chargement des bibliothèques.
- [ ] Comprendre les dépendances.
- [ ] Comprendre la résolution des symboles.
- [ ] Comprendre PLT/GOT.

Le Dynamic Loader prépare le programme et résout notamment ses dépendances dynamiques avant et pendant l'exécution.

## 12.4 PIE and ASLR in Practice

- [ ] Observer les adresses lors de plusieurs exécutions.
- [ ] Identifier les bases de chargement.
- [ ] Comprendre les offsets.
- [ ] Comparer les adresses relatives et absolues.

## 12.5 Optimized Variables

- [ ] Comprendre pourquoi une variable peut disparaître.
- [ ] Comprendre les variables conservées dans les registres.
- [ ] Comprendre les variables optimisées.
- [ ] Comparer `-O0` et `-O2`.

Une variable présente dans le code source peut ne plus exister sous la même forme dans le binaire final.

## 12.6 Advanced Stripped Binary Analysis

- [ ] Identifier les fonctions sans symboles.
- [ ] Comprendre le code de démarrage.
- [ ] Identifier les appels de fonctions.
- [ ] Utiliser les XREF.
- [ ] Identifier les fonctions à partir de leur comportement.
- [ ] Comparer l'analyse statique et dynamique.

---

# 13. Final Checklist

## Fundamental Concepts

- [ ] Understand Reverse Engineering.
- [ ] Understand the Compilation Process.
- [ ] Understand Static and Dynamic Linking.
- [ ] Understand x86 and x86-64.
- [ ] Understand Little Endian and Big Endian.
- [ ] Understand ELF, PE and Mach-O.

## Binary Reconnaissance

- [ ] Use `file`.
- [ ] Use `strings`.
- [ ] Use `xxd`.
- [ ] Use `readelf`.
- [ ] Use `ldd`.
- [ ] Use `checksec`.
- [ ] Identify Binary Protections.
- [ ] Understand Stripped vs Non-stripped.

## Ghidra — Static Analysis

- [ ] Import a Binary.
- [ ] Understand the Ghidra Interface.
- [ ] Identify ELF Sections.
- [ ] Identify Functions.
- [ ] Analyze Stripped Binaries.
- [ ] Read Assembly.
- [ ] Read Decompiled Code.
- [ ] Identify Variables.
- [ ] Understand Data Types.
- [ ] Reconstruct Data Structures.
- [ ] Understand Calling Conventions.
- [ ] Understand XREF.
- [ ] Understand CFG.
- [ ] Rename Functions and Variables.
- [ ] Patch Instructions.
- [ ] Export a Patched Binary.

## GDB — Dynamic Analysis

- [ ] Start a Program with GDB.
- [ ] Understand Essential Commands.
- [ ] Set Breakpoints.
- [ ] Set Watchpoints.
- [ ] Inspect Registers.
- [ ] Inspect Memory.
- [ ] Follow Instructions.
- [ ] Understand Function Calls.
- [ ] Understand Stack Frames.
- [ ] Examine the Heap.
- [ ] Examine Memory Mappings.
- [ ] Understand the Call Stack.
- [ ] Use Backtrace.
- [ ] Observe System Calls.

## Practical Application

- [ ] Perform Binary Reconnaissance.
- [ ] Analyze a Function in Ghidra.
- [ ] Follow the Same Function in GDB.
- [ ] Understand Its Arguments.
- [ ] Examine Its Memory.
- [ ] Compare Static and Dynamic Results.
- [ ] Perform a Binary Patch.
- [ ] Verify the Patched Program.
- [ ] Complete the Final Challenge.

---

# 14. Recommended Tools

| Tool | Purpose |
|---|---|
| Ghidra | Static analysis and decompilation |
| GDB | Dynamic analysis and debugging |
| GEF | GDB extension |
| pwndbg | GDB extension |
| file | File identification |
| readelf | ELF inspection |
| strings | String extraction |
| xxd | Hexadecimal inspection |
| objdump | Disassembly and object inspection |
| checksec | Binary protections |
| strace | System call tracing |
| ltrace | Library call tracing |
| gcc | Compilation |
| strip | Symbol removal |

---

# 15. Best Practices

- [ ] Always keep an untouched copy of the original binary.
- [ ] Work on authorized binaries and controlled test environments.
- [ ] Never assume that decompiled code is identical to the original source.
- [ ] Verify static analysis hypotheses through dynamic analysis when possible.
- [ ] Do not rely only on function names.
- [ ] Understand the architecture before interpreting instructions.
- [ ] Document identified functions and structures.
- [ ] Keep track of addresses, offsets and register values.
- [ ] Compare binaries before and after patching.
- [ ] Test modifications in an isolated environment.

---

# 🎓 Final Learning Outcome

À la fin du workshop, les participants devraient pouvoir prendre un binaire inconnu, identifier sa structure, analyser ses fonctions, comprendre ses données et reconstruire sa logique.

Ils devraient également être capables d'utiliser GDB pour observer le comportement réel du programme, examiner la mémoire, suivre les registres et comprendre les interactions entre les différentes fonctions.

Enfin, ils devraient être capables de réaliser un patch simple et de vérifier son impact sur le comportement du programme.

**The goal is not just to read assembly. The goal is to understand what the program actually does.**
