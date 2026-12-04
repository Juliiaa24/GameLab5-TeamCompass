# Computer Learner

**Computer Learner** is an educational game developed in **Unity (C#)** by **Team Compass** for **Game Lab 5: Games for Learning** at **Nord University**.

Designed for children aged **5–12**, the game turns a simulated retro desktop into a safe playground where students practice mouse skills, keyboard input, file management, and familiar desktop applications.

## Links

* **Play / Download on itch.io:** https://myre36.itch.io/computer-learner
* **Project Website (GitHub Pages):** https://juliiaa24.github.io/GameLab5-TeamCompass/
* **C# API Documentation (Doxygen):** https://juliiaa24.github.io/GameLab5-TeamCompass/doxygen/

## Repository Structure

```text
GameLab5-TeamCompass/
├── .github/workflows/       # Automated Doxygen build & GitHub Pages deployment
├── ComputerLearner/         # Unity 6 project
│   ├── Assets/
│   │   ├── Art/             # Icons, logos, target sprites, medals, materials & shaders
│   │   ├── Editor/          # Custom Unity Editor build & menu utilities
│   │   ├── Plugins/WebGL/   # WebGL storage fallback plugin
│   │   ├── Prefabs/         # Desktop, Windows, Tasks, UI & Managers prefabs
│   │   ├── Resources/       # Localized JSON dialogs (EN, ES, NO) & runtime sprites
│   │   ├── Scenes/          # Menu, Assessment, Tutorials, Desktop1/2, VirtualDesktop & Stats
│   │   ├── ScriptableObjects/ # Data-driven Skill, Task & Level assets (Levels 1–16)
│   │   ├── Scripts/         # C# source code (Data, DesktopSystem, Managers, Networking, Tasks, UI, Utilities)
│   │   ├── Settings/        # Render pipeline, input actions & build profiles
│   │   └── TutorialAnimation/ # Animated mouse-skill demo clips (GIF & MP4)
│   ├── Packages/            # Unity Package Manager manifest
│   └── ProjectSettings/     # Unity project configuration
└── Documentation/
    ├── Archive/             # Early integration & validation notes
    ├── Doxyfile/            # Doxygen configuration for C# API generation
    ├── GitBook/             # GitBook documentation pages & configuration
    ├── Pages/               # GitHub Pages website & custom Doxygen CSS theme
    └── PlayTesting/         # Student playtesting reports (S01–S08) & assessment logs
```

## Team Compass

Developed as part of **Game Lab 5: Games for Learning** at **Nord University**.
