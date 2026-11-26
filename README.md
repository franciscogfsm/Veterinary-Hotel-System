<div align="center">

<img src="docs/assets/banner.svg" width="820" alt="Veterinary Hotel: animals, keepers, vets, habitats and vaccines">

# Veterinary Hotel System

**Run a veterinary hotel from your terminal.**

Animals, keepers, vets, habitats and vaccines, with seasons that change<br>
and a satisfaction score for everyone in the hotel. Object-oriented Java, end to end.

[![Stars](https://img.shields.io/github/stars/franciscogfsm/Veterinary-Hotel-System?style=flat&color=E3B341)](https://github.com/franciscogfsm/Veterinary-Hotel-System/stargazers)
[![Licence](https://img.shields.io/github/license/franciscogfsm/Veterinary-Hotel-System?style=flat&label=licence&color=A42E2B)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/franciscogfsm/Veterinary-Hotel-System?style=flat&label=updated&color=2EA043)](https://github.com/franciscogfsm/Veterinary-Hotel-System/commits)
[![Top language](https://img.shields.io/github/languages/top/franciscogfsm/Veterinary-Hotel-System?style=flat&color=0969DA)](https://github.com/franciscogfsm/Veterinary-Hotel-System)
[![Built at IST](https://img.shields.io/badge/built%20at-T%C3%A9cnico%20Lisboa-009DE0?style=flat)](https://tecnico.ulisboa.pt)

<sub>Programação com Objetos · Instituto Superior Técnico · The interface is in Portuguese</sub>

</div>

## What you can do

- **Save and load.** Create, open and save the hotel's state to a file.
- **Seasons.** Advance the season and watch habitats and satisfaction change.
- **Animals.** Register them, move them between habitats and follow their health.
- **Staff.** Keepers look after habitats, vets give vaccines; each has their own satisfaction.
- **Habitats.** Create them, plant trees, set how each species feels about them.
- **Vaccines.** Stock, applications, and a warning when a vaccine is wrong for a species.
- **Reports.** Vaccination history per animal and per vet, and the hotel's global satisfaction.

## Run it

```bash
make
export CLASSPATH=$PWD/po-uilib/po-uilib.jar:$PWD/hva-core/hva-core.jar:$PWD/hva-app/hva-app.jar
java hva.app.App
```

## Architecture

| Module | What it holds |
| --- | --- |
| [`hva-core`](hva-core) | The domain: hotel, animals, species, employees, habitats, vaccines and the rules between them |
| [`hva-app`](hva-app) | The terminal menus and commands |
| [`po-uilib`](po-uilib) | The course's UI library |
| [`uml`](uml) | The initial class diagram (a starting point, not the final design) |

## Licence

[MIT](LICENSE) © Francisco Martins. `po-uilib` belongs to the course and keeps its own terms.
