# Planificator întâlniri

**Proiect academic — Planificarea creării aplicației**

![Status](https://img.shields.io/badge/Stadiu-Prototip-2563EB)
![Figma](https://img.shields.io/badge/Design-Figma-F24E1E)
![UML](https://img.shields.io/badge/Modelare-PlantUML-475569)

## Descrierea proiectului

Planificator întâlniri este un concept de aplicație destinat organizării întâlnirilor, gestionării participanților și optimizării timpului prin intermediul unui calendar și al notificărilor automate.

## Scop și obiective

- Simplificarea programării întâlnirilor.
- Prevenirea conflictelor de programare.
- Gestionarea participanților și a mementourilor.
- Asigurarea unei interfețe intuitive.

## Utilizatori țintă

Elevi, studenți, profesori, angajați, manageri și echipe de lucru.

## Funcționalități

| Utilizator | Administrator |
| --- | --- |
| Programarea întâlnirilor | Gestionarea utilizatorilor |
| Modificarea și anularea întâlnirilor | Gestionarea întâlnirilor |
| Consultarea calendarului | Generarea rapoartelor |
| Configurarea notificărilor | Configurarea sistemului |

## Modulele aplicației

| Modul | Responsabilitate |
| --- | --- |
| Autentificare | Gestionarea accesului |
| Întâlniri | Programare, modificare și anulare |
| Calendar | Vizualizarea programului |
| Participanți | Gestionarea invitaților |
| Notificări | Alerte și mementouri |
| Administrare | Gestionarea sistemului |

## Documentație SRS

### Cerințe funcționale

- Programarea și modificarea întâlnirilor.
- Verificarea disponibilității intervalelor orare.
- Selectarea participanților și trimiterea notificărilor.
- Gestionarea conturilor de către administrator.

### Cerințe nefuncționale

- Securitatea datelor personale.
- Compatibilitate multiplatformă.
- Performanță și fiabilitate.
- Interfață accesibilă și intuitivă.

[Accesează documentația SRS](./SRS)

## Diagrame UML

| Diagramă | Descriere |
| --- | --- |
| Use Case | Interacțiunile utilizatorului și administratorului cu sistemul |
| Activity | Fluxul de programare a unei întâlniri |

[Accesează diagramele UML](./UML)

## Prototip Figma

Prototipul prezintă panoul principal, calendarul, formularul de programare a întâlnirilor și interfața de notificări.

[Accesează prototipul](./Prototip)

## Tehnologii și instrumente

| Instrument | Utilizare |
| --- | --- |
| Figma | Proiectarea interfeței |
| PlantUML | Modelarea diagramelor |
| Microsoft Word | Documentația SRS |
| Git și GitHub | Controlul versiunilor și publicarea proiectului |
| Markdown | Documentarea repository-ului |

## Structura repository-ului

```text
Planificator-Intalniri/
├── Prototip/
├── SRS/
├── UML/
└── README.md
```

## Comenzi Git

Inițializarea și publicarea proiectului:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/razvanush/Planificator-Intalniri.git
git push -u origin main
```

Actualizarea proiectului:

```bash
git add .
git commit -m "Actualizare proiect"
git push
```

## Resurse

- [Figma](https://www.figma.com/)
- [PlantUML](https://plantuml.com/)
- [Documentația Git](https://git-scm.com/doc)
- [Documentația GitHub](https://docs.github.com/)

## Concluzie

Documentația SRS, diagramele UML și prototipul Figma definesc structura și comportamentul aplicației înainte de implementare.

---

**Proiect academic | CEITI | 2026**
