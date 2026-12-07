# CLAUDE.md

## Repository Overview

`svetlyobg/git-github.com-svetlyobg-Personal` is a personal archive of early C#, Windows Forms (.NET Framework 4.6.2), and C++ learning exercises and university coursework.

## Structure

- `DeshkaTest/` — Visual Studio solution with basic C# console exercises (`_1_ClearScreen`, `_2_AnimalDog`, `_3_Masiv`, `DeshkaArray`).
- `Personal/` — Standalone C#/WinForms solutions and C++ snippets (`CppCalc.cpp`, `Lab5/ShapeClass`, `TotoRandomNumbers_6_49`, `WindowsFormsCalc`, `_StringBuilder`, `frugiplaneti`, `zaDeshka`, `Захариева/ПНП`, `КСДО - Компютърна графика`, `Не натискай бутона`).
- `TeamProjectBankAccount/` & `TeamProject.txt` — Console bank account login prototype and Bulgarian assignment specification (Windows-1251 encoded text file).

## Conventions & Notes

- **Commit email:** Always use the repo-local GitHub no-reply email (`16277491+svetlyobg@users.noreply.github.com`); do not change global git config.
- **Ignored files:** Build outputs (`bin/`, `obj/`, `.vs/`, `*.suo`, `*.exe`, `*.pdb`, `*.cache`, `*.FileListAbsolute.txt`) are excluded via `.gitignore`.
- **Historical code:** Source files in `DeshkaTest/`, `Personal/`, and `TeamProjectBankAccount/` are kept as historical coursework snapshots unless explicitly asked to modify them.
- **Dependencies:** `Personal/КСДО - Компютърна графика/computerGraphics` references `MetroFramework` (`MetroModernUI` 1.4.0.0) via a relative `HintPath` outside the repository.
