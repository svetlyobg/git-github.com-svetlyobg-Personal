# Personal

![License](https://img.shields.io/github/license/svetlyobg/git-github.com-svetlyobg-Personal)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/git-github.com-svetlyobg-Personal)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/git-github.com-svetlyobg-Personal)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/git-github.com-svetlyobg-Personal)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/git-github.com-svetlyobg-Personal)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/git-github.com-svetlyobg-Personal)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

Личен архив с учебни упражнения, конзолни програми и Windows Forms проекти на C# (.NET Framework 4.6.2) и C++ от университетски курсове и самостоятелна практика.

### Какво съдържа

- **DeshkaTest** — конзолни C# упражнения (`_1_ClearScreen`, `_2_AnimalDog`, `_3_Masiv`, `DeshkaArray`).
- **TeamProjectBankAccount** (+ `TeamProject.txt`) — прототип за вход в конзолно приложение за банкова сметка и задание към него.
- **Personal**:
  - `CppCalc.cpp` / `CPlusPlusCalc.txt` — конзолен калкулатор на C++ (`+`, `-`, `*`, `/`).
  - `Lab5/ShapeClass` — йерархия от класове (`Dot`, `Circle`, `Cone`, `Shape`).
  - `TotoRandomNumbers_6_49` — генератор на 6 случайни числа от 1 до 49.
  - `WindowsFormsCalc` — графичен калкулатор на Windows Forms (`Елка`) с поддръжка на `+`, `-`, `*`, `/` и `sqrt`.
  - `_StringBuilder` — пример за генериране на низ с `StringBuilder` и `Random`.
  - `frugiplaneti` — конзолно приложение с данни за планетите от Слънчевата система (`Planet`).
  - `zaDeshka` — пример за валидация чрез C# свойство (`Age`).
  - `Захариева/ПНП` — упражнения по обектно-ориентирано програмиране (`Circle`, `PointDistance`, `Time`).
  - `КСДО - Компютърна графика` — учебно Windows Forms приложение за компютърна графика (`computerGraphics`).
  - `Не натискай бутона` — интерактивно Windows Forms приложение (`ButtonTextUI`) и инсталационен проект (`ButtonSetup`).

### Изисквания

- Windows с Visual Studio (2015 / 2017 или по-нова) или MSBuild
- .NET Framework 4.6.2 Developer Pack (за C# и Windows Forms проектите)
- `MetroModernUI` (`MetroFramework.dll` 1.4.0.0) за проекта `computerGraphics` (рефериран от локален път извън хранилището)
- Компилатор за C++ (MSVC) за `Personal/CppCalc.cpp`

### Употреба

Отворете избрания `.sln` файл във Visual Studio, изградете решението и стартирайте с `F5` или `Ctrl+F5`.

Примерен изход от `TotoRandomNumbers_6_49`:

```text
Number 12
Number 4
Number 37
Number 19
Number 45
Number 8
```

Примерен изход от `frugiplaneti`:

```text
Аз съм планетата Меркурий. На 4.6 млрд. години съм и се намирам на 57 милиона километра от Слънцето.
Имам 0 на брой луни.
Диаметърът ми е 4880 километра.
...
```

### Параметри

Проектите не приемат параметри от командния ред — работят интерактивно чрез конзолен вход или графичен интерфейс (Windows Forms).

### Предупреждения

- Хранилището е архив на начални учебни проекти и не е предназначено за продукционна употреба.
- `TeamProjectBankAccount` съдържа примерни имена и тестови пароли в кода (`TeamProject.cs`).
- Някои файлове съдържат учебни грешки или недовършени части (напр. липса на защита при деление на нула в калкулаторите, рекурсия в свойството `Time.Hour`).
- `TeamProject.txt` е записан с кодировка Windows-1251.

### Лиценз

Този проект е лицензиран под [MIT лиценз](LICENSE).

---

## English

Personal archive of beginner exercises, console applications, and Windows Forms projects in C# (.NET Framework 4.6.2) and C++ from university coursework and self-study.

### Contents

- **DeshkaTest** — C# console exercises (`_1_ClearScreen`, `_2_AnimalDog`, `_3_Masiv`, `DeshkaArray`).
- **TeamProjectBankAccount** (+ `TeamProject.txt`) — C# console bank-account login prototype and its assignment specification.
- **Personal**:
  - `CppCalc.cpp` / `CPlusPlusCalc.txt` — C++ console calculator (`+`, `-`, `*`, `/`).
  - `Lab5/ShapeClass` — C# class hierarchy (`Dot`, `Circle`, `Cone`, `Shape`).
  - `TotoRandomNumbers_6_49` — random number generator picking 6 numbers from 1 to 49.
  - `WindowsFormsCalc` — Windows Forms calculator (`Елка`) supporting `+`, `-`, `*`, `/`, and `sqrt`.
  - `_StringBuilder` — string generation demo using `StringBuilder` and `Random`.
  - `frugiplaneti` — console app printing data about Solar System planets (`Planet`).
  - `zaDeshka` — C# property validation demo (`Age`).
  - `Захариева/ПНП` — OOP console exercises (`Circle`, `PointDistance`, `Time`).
  - `КСДО - Компютърна графика` — educational Windows Forms app covering computer graphics topics (`computerGraphics`).
  - `Не натискай бутона` — interactive Windows Forms demo (`ButtonTextUI`) and setup project (`ButtonSetup`).

### Requirements

- Windows with Visual Studio (2015 / 2017 or newer) or MSBuild
- .NET Framework 4.6.2 Developer Pack (for C# and Windows Forms projects)
- `MetroModernUI` (`MetroFramework.dll` 1.4.0.0) for `computerGraphics` (referenced from a local path outside the repository)
- C++ compiler (MSVC) for `Personal/CppCalc.cpp`

### Usage

Open the desired `.sln` file in Visual Studio, build the solution, and run with `F5` or `Ctrl+F5`.

Sample output from `TotoRandomNumbers_6_49`:

```text
Number 12
Number 4
Number 37
Number 19
Number 45
Number 8
```

Sample output from `frugiplaneti`:

```text
Аз съм планетата Меркурий. На 4.6 млрд. години съм и се намирам на 57 милиона километра от Слънцето.
Имам 0 на брой луни.
Диаметърът ми е 4880 километра.
...
```

### Parameters

The projects do not accept command-line arguments; they take interactive console input or Windows Forms UI input.

### Warnings

- This repository is an archive of early coursework and is not intended for production use.
- `TeamProjectBankAccount` contains hardcoded sample names and demo passwords in `TeamProject.cs`.
- Some exercises contain beginner bugs or unfinished parts (e.g., no division-by-zero guard in the calculators, infinite recursion in `Time.Hour`).
- `TeamProject.txt` is encoded in Windows-1251.

### License

This project is licensed under the [MIT License](LICENSE).
