<div align="center">

# 🎮 Tetris MiniRISC

**Un Tetris complet en C, bare-metal, pour l'architecture MiniRISC (RISC-V 32 bits), exécuté dans l'émulateur Harvey.**

*A bare-metal Tetris written in C for the MiniRISC (RV32) architecture, running in the Harvey emulator.*

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-0D1117?style=for-the-badge)
![Bare metal](https://img.shields.io/badge/bare--metal-F59E0B?style=for-the-badge)

</div>

---

## 📌 Présentation

Projet académique de programmation embarquée : le jeu tourne directement sur un processeur **MiniRISC**
simulé, sans système d'exploitation. L'affichage passe par un **framebuffer vidéo** et les entrées clavier
par des **interruptions matérielles**.

## ✨ Fonctionnalités

- 🧱 Logique Tetris complète : chute des pièces, rotation, collisions, placement
- 🧹 Suppression des lignes complètes et **score**
- 🖥️ Rendu dans le framebuffer (grille, pièce courante, plateau figé)
- ⌨️ Gestion du clavier et de la vidéo par **interruptions**
- 🔌 Couche de support : UART, `xprintf`, appels système et intégration **FreeRTOS**

## ⌨️ Commandes

| Touche | Action |
|:--:|:--|
| ⬅️ / ➡️ | Déplacer la pièce |
| ⬇️ | Descente rapide |
| `Espace` | Rotation |
| `Q` | Quitter |

## 📂 Structure du projet

```text
.
├── main.c        # logique du jeu, rendu et gestion des interruptions
├── minirisc/     # plateforme MiniRISC : init, linker script, définitions Harvey
├── support/      # UART, appels système, support FreeRTOS
├── xprintf/      # printf léger pour l'embarqué
├── FreeRTOS/     # noyau FreeRTOS (portage GCC / Mini-RISC)
└── Makefile
```

## 🚀 Compilation et exécution

### Prérequis

- la toolchain croisée **`riscv32-MINIRISC-elf-gcc`**
- l'émulateur **Harvey** dans le `PATH`

### Commandes

```bash
make          # compile build/esw.elf, build/esw.bin et build/esw.lss
make exec     # lance le jeu : harvey --insn=minirisc build/esw.bin
make clean    # nettoie le dossier build/
```

Débogage avec GDB : `make gdb1` (lance Harvey en mode GDB) puis `make gdb2` dans un second terminal.

## 👥 Équipe

| Membre | Rôle |
|:--|:--|
| **Shakib Youssef** | Logique du jeu Tetris et fonctions principales |
| **Ali Mantach** | Gestion du projet et intégration MiniRISC |
| **Mohamad Makke** | Bibliothèques de support et optimisation pour Harvey |

## 🔭 Pistes d'amélioration

- [ ] Aperçu de la pièce suivante et niveaux de vitesse
- [ ] Découpage du jeu en tâches FreeRTOS (rendu / entrées / logique)
- [ ] Mode deux joueurs
