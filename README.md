# ViewModelLiveDataDemoEnrichi

> Application Android démontrant la persistance des données lors de la rotation
> d'écran grâce à ViewModel et LiveData — architecture MVVM avec Java.

![Platform](https://img.shields.io/badge/platform-Android-green)
![Language](https://img.shields.io/badge/language-Java-orange)
![MinSDK](https://img.shields.io/badge/minSdk-24-blue)
![Architecture](https://img.shields.io/badge/architecture-MVVM-purple)

## Objectif pédagogique

Comprendre pourquoi ViewModel et LiveData sont indispensables dans une app Android :
- Démontrer la perte de données sans ViewModel (rotation = reset)
- Démontrer la persistance avec ViewModel (rotation = données intactes)
- Comprendre le pattern MVVM recommandé par Google

## Démo vidéo



https://github.com/user-attachments/assets/9b626e4e-435f-4c90-a9cd-078cbacc4c47


## Fonctionnalités

| Bouton | Action |
|---|---|
| INCREMENTER | Augmente le compteur de 1 |
| DECREMENTER | Diminue le compteur de 1 |
| REINITIALISER | Remet le compteur à 0 |

La valeur du compteur **survit à la rotation d'écran** grâce au ViewModel.

## Architecture MVVM
MainActivity (View)
│
│ observe()
▼
CounterViewModel (ViewModel)
│
│ MutableLiveData<Integer>
▼
LiveData → notifie l'UI automatiquement

## Comparatif

| Critère | Sans ViewModel | Avec ViewModel |
|---|---|---|
| Survie rotation | Non | Oui |
| Mise à jour UI | Manuelle | Automatique via LiveData |
| Memory leak | Possible | Impossible |
| Code propre | Mélangé | Séparé MVVM |

## Stack technique

- Java — Android SDK 24+
- AndroidX ViewModel `2.8.7`
- AndroidX LiveData `2.8.7`
- Pattern MVVM

## Structure
app/src/main/
├── java/com/example/viewmodellivedatademoenrichi/
│   ├── MainActivity.java       — View : UI + observers
│   └── CounterViewModel.java   — ViewModel : logique + LiveData
└── res/
└── layout/
└── activity_main.xml

## Lancer le projet

```bash
git clone https://github.com/bgoussama/ViewModelLiveDataDemoEnrichi.git
```

Ouvrir dans Android Studio → Run sur émulateur API 24+

Tester la rotation : `Ctrl+F11` sur l'émulateur.


## Auteur

**Oussama Bagy** — ENSA Marrakech, GCDSTE 2022–2027
