# SAIDGYM Pro - base GymMane

Ce kit prépare une **copie séparée** de GymMane et un cahier de configuration Powerbuilding SAIDGYM. Il ne prétend pas que le cycle JSON est déjà intégré dans le moteur GymMane.

## Installation Windows
1. Installer Git et Flutter (déjà présents dans votre environnement).
2. Extraire ce ZIP dans `D:\applis\saidgym-pro-kit`.
3. Dans PowerShell : `cd D:\applis\saidgym-pro-kit`.
4. Exécuter `powershell -ExecutionPolicy Bypass -File .\installer-saidgym-pro.ps1` (après lecture du script).
5. `cd D:\applis\saidgym-pro` puis `flutter run -d web-server --web-hostname 127.0.0.1 --web-port 8081`.
6. Ouvrir `http://127.0.0.1:8081`.

Le projet SAIDGYM initial `D:\applis\saidgym` n'est pas modifié.

## Suite du développement
- Auditer l'architecture et les tests du clone.
- Ajouter le thème SAIDGYM noir/vert, le nom et les icônes sans supprimer l'attribution légale.
- Intégrer les huit semaines Powerbuilding dans les routines, le suivi RIR et le deload.
- Vérifier les animations et les droits des illustrations.
- Tester sur Web puis compiler iOS avec macOS/Xcode et distribuer via TestFlight.

## Licence
GymMane : GPL-3.0 avec termes additionnels section 7(b). Conserver le crédit exact « Based on GymMane by InlitX » et les notices. Les illustrations de Workout Guide/Everkinetic sont soumises à CC BY-SA 4.0 selon le dépôt d'origine. Vérifier les obligations pour toute redistribution.

Sources : https://github.com/InlitX/GymMane ; https://github.com/InlitX/GymMane/blob/main/LICENSE ; https://github.com/InlitX/GymMane/blob/main/ADDITIONAL_TERMS.md
