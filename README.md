# Shattered Peace

**An alternate-history mod for Hearts of Iron IV: Germany fell apart in 1924. Who will put it back together, and how?**

The Great War did not end in November 1918. It dragged on into the summer of 1919, and the Allies won a victory that ruined them almost as badly as their enemies. Versailles was harsher, the Reich sank into civil war and hyperinflation, and in 1924 it dissolved. On 1 January 1936, eleven German states stand where one stood before, each with its own crown or republic, its own army and its own money.

| | |
|---|---|
| Game version | Hearts of Iron IV 1.20.* |
| Mod version | 0.1.0, in development |
| Language | English |
| DLC | None required (see [Requirements](#requirements)) |
| Start date | 1 January 1936, with a bookmark of its own |

![The introduction window](docs/introduction.jpg)

*The first thing you see in a new game: the story, your state, how to play, and the roads open to you.*

## The eleven states

| Tag | State | Government in 1936 | Own focuses |
|---|---|---|---|
| PRE | Prussia | Hohenzollern regency | 56 |
| BAY | Bavaria | Monarchy (Wittelsbach) | 53 |
| SAX | Saxony | Monarchy (Wettin) | 45 |
| HAN | Hanover | Monarchy (Welf) | 45 |
| RHI | Rhineland | Republic under French protection | 46 |
| WUR | Württemberg, with Baden | Monarchy | 38 |
| HES | Hesse | Monarchy | 33 |
| THU | Thuringia | Republic | 33 |
| MEK | Mecklenburg | Monarchy | 37 |
| SIL | Silesia | Republic | 42 |
| SHL | Schleswig-Holstein, with Hamburg | Republic | 35 |

Each state has its own focus tree, plus 111 focuses that all of them share: Economy, Military and The German Question. New to the mod? Prussia is the recommended start.

Every tree begins with one focus. On the left stand the branches of politics, and each leads straight down into its own road to unity: from the first focus to the proclamation it is one line. To the right follow the state's own economy and foreign policy, and the shared branches.

## Four roads to unity

| Road | For | How it works |
|---|---|---|
| **The New Zollverein** | Democracies, constitutional monarchies | A customs union that grows into a constitution |
| **The Crown** | Monarchies | A Congress of Princes chooses a Kaiser |
| **The Revolution** | Communist states | Council republics gather in a Red Front |
| **Blood and Iron** | Fascist states | Ultimatums and wars |

- **All of Germany.** Only the last focus of a road unites the country, and it needs all 24 German lands: yours, your subjects' or your union's. Its tooltip names the ones that are missing and who holds them. Land that a foreign power has taken does not count, and can be claimed back later.
- **Integrate.** Every state begins with cores on its own land only. New land becomes a core through the decision *Integrate*: 25 political power and 60 days if it joined willingly, 50 and 120 days if it was conquered, and half of that after the proclamation.
- **Legitimacy** (0 to 100) measures how far the other German states accept you as the heir of Germany.
- **Particularism and Unity** is a balance of power: a state that leans towards Particularism cannot proclaim a united Germany.
- **After the proclamation** the tree changes to United Germany (95 focuses), with a name, a flag and a political branch that depend on the road.
- **A road outlives its leader.** If the founder, the Kaiser or the Central Council falls, another state can take over, or the road can be started again.

## Also in the mod

- **An introduction for new players.** A window with the story of this world, your state, the four roads and how to play, written for each of the eleven states, with a note on what really happened. The emblem in the top bar opens it again.
- **Pressure from outside.** From 1938, while Germany is still divided, France, Poland and Denmark press the German states on their borders. The others can answer with a Common Front.
- **Historical people.** Leaders, advisers and commanders are real people, placed in the state they came from. Many portraits were made from historical photos.
- **A look of its own.** The whole interface in Prussian blue and brass. It applies to every country, and it may clash with other mods that restyle the interface.
- **Compatible neighbours.** The trees of Czechoslovakia, Denmark, France, the Netherlands, Romania, Switzerland, Turkey, the United Kingdom and Yugoslavia were adapted to a world without a German Reich.

![The main menu](docs/main_menu.jpg)

![The loading screens](docs/loading_screens.jpg)

![The political view of Prussia](docs/interface.jpg)

![The focus tree of Prussia: each branch of politics leads down to its road](docs/focus_tree_in_game.jpg)

![The last focus of a road, and the lands that are missing](docs/proclamation.jpg)

![The German Question, with the legitimacy of the eleven states](docs/german_question.jpg)

*The introduction and the last four are screenshots from the game. The picture of the main menu is composed from the mod's own textures.*

![Portraits](docs/portraits.jpg)

![Event pictures](docs/event_pictures.jpg)

![Balance of power icons](docs/balance_of_power.png)

## Game rules

| Rule | Options |
|---|---|
| German AI Behaviour | Peaceful, **Balanced**, Aggressive |
| Unification Speed | Slow, **Normal**, Fast |
| Foreign Pressure | **On**, Weak, Off |
| Introduction | **Show**, Hide |
| Test Tools | **Off**, On (adds decisions for testing) |

Defaults are in bold.

## Requirements

No DLC is required. Features that use a DLC have a fallback, for example research bonuses in place of military industrial organisations. A few leaders use portraits from *Götterdämmerung*, and may show a generic face without it.

## Installation

1. Download or clone this repository into a folder named `shattered_peace` inside
   `Documents/Paradox Interactive/Hearts of Iron IV/mod/`.
2. In the same `mod` folder, create a text file named `shattered_peace.mod`:

   ```
   name="Shattered Peace"
   path="mod/shattered_peace"
   supported_version="1.20.*"
   replace_path="gfx/loadingscreens"
   ```

   Without the last line everything works, but the loading pictures of the game appear among ours.
3. Start the launcher, add **Shattered Peace** to your playset and start the game.

Start a new game after an update that changes focus trees or the starting setup.

## What is where

| Folder | Contents |
|---|---|
| `common/national_focus/` | Focus trees: `sp_<TAG>.txt` for each state, `sp_shared_*.txt` for the shared branches, `sp_united_germany.txt`. Files without `sp_` are adapted base-game trees |
| `common/scripted_effects/`, `common/scripted_triggers/` | The rules of the roads, legitimacy, the balance of power and foreign pressure |
| `common/decisions/` | Decisions of the German Question and of single states |
| `common/ideas/`, `common/characters/` | National spirits; leaders, advisers and commanders |
| `events/` | `sp_ger_*` for all of Germany, `sp_<tag>_*` for single states, `sp_jb_*` for United Germany, `sp_fp_*` for foreign pressure |
| `history/` | The map, governments and armies of 1 January 1936 |
| `localisation/english/` | All texts |
| `gfx/`, `interface/` | Portraits, flags, icons and event pictures; `gfx/interface/` also holds the restyled panels. To play with the original look, delete every file in it except the folders `bop`, `goals/SP_*` and `ideas/SP` |
| `docs/` | Pictures for this page |

## State of the mod

The content for the eleven states and for United Germany is in place. Still to come: final balance, final texts and music.

Known issues:

- `error.log` contains warnings about `recruit_character`. They are harmless.
- With *Historical AI Focuses* off, the world outside Germany can go very different ways, and neighbours may attack a divided Germany.

See [CHANGELOG.md](CHANGELOG.md) for what changed and when.

## Reporting a problem

Open an issue with the state you played, the date in the game, what you expected and what happened. A screenshot of the tooltip and the file `error.log` (in `Documents/Paradox Interactive/Hearts of Iron IV/logs/`) help most.

## History and fiction

The mod is alternate history built on real people, movements and claims. Its fascist states are movements of veterans and Freikorps; there is no Nazi regime, imagery or racial ideology in it.

## Credits

Sources, authors and licences of all historical photos and paintings are listed in [CREDITS.txt](CREDITS.txt). Pictures made from sources under CC BY-SA are shared under the same licence. The interface textures are restyled from those of the game. The logo is set in Cinzel by Natanael Gama (SIL Open Font License). Hearts of Iron IV belongs to Paradox Interactive; this is an unofficial fan project.
