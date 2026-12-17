# Exam Countdown — Compte à rebours holographique

Une application web interactive et installable (**PWA**) pour suivre le compte à rebours avant les examens du semestre dans une ambiance cinématique inspirée d'un événement en direct.

🔗 **Démo en ligne :** https://uninmja.github.io/EXam-COUNTdown/

---

## ✨ Fonctionnalités

- **Scène cinématique animée** : vallée volcanique, nuages en mouvement, braises flottantes sur canvas, bunker métallique et faisceau lumineux.
- **Compte à rebours holographique** : affichage en temps réel (`JOURS : HEURES : MIN : SEC`) avec aura lumineuse et animation lors du changement d'examen.
- **Multilingue (FR / EN / DE)** : sélecteur de langue intégré dans la barre HUD avec sauvegarde automatique de la préférence (`localStorage`).
- **Gestion des examens** : ajout, sélection et suppression d'examens directement depuis l'interface.
- **Mode Cinématique** : permet de masquer l'interface pour profiter uniquement de la scène.
- **Installable (PWA)** : ajoutable à l'écran d'accueil sur **PC/Mac**, **Android** et **iPhone/iPad**.

---

## 📅 Examens configurés par défaut

| Date | Matière |
| :--- | :--- |
| 9 février 2027 | Interactive System |
| 12 février 2027 | Games Java |
| 12 février 2027 | Statistics II |
| 15 février 2027 | Einführung in die Angewandte Informatik |
| 18 février 2027 | Discrete Modelling |
| 10 mars 2027 | Einführung in die Informatik |

---

## 🚀 Installation sur l'écran d'accueil (PWA)

1. Ouvre le site via le lien **HTTPS** sur GitHub Pages.
2. Clique sur le bouton **Installer** dans la barre supérieure.
3. Suis les instructions affichées pour ton appareil (**Laptop**, **Android** ou **iPhone / iPad**).

---

## 🛠️ Technologies utilisées

- **HTML5 / CSS3** (animations, verre dépoli, design responsive)
- **JavaScript (Vanilla)** (logique de compte à rebours, canvas, `localStorage`, i18n)
- **PWA** (Manifeste dynamique & Service Worker)