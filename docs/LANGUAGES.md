# Translating the game

English (UK) is the original, and English (US) is made from it by a word list. Every other language is made by players, and anybody can help. You need a text editor and nothing else.

All of the game's text is in these files: **24,483 texts**, the Help window's articles and the AI pilots' chat among them. You don't have to do them all, and a part that is done helps at once. [The files](#the-files) says where to begin.

## Start a language

1. Look at the table in the [README](../README.md#languages), and at the open issues: somebody may be working on it already.
2. Open an [issue](https://github.com/k1ll3rzun1t/Darker-Orbit-Perihelion/issues) that says which language, and the name you want shown for it. The table will say you are working on it.
3. Copy the folder `languages/blank` and give it your language's name in small English letters: `german`, `brazilian_portuguese`.
4. Fill in `language.json` in that folder:

| Line | What it is | Example |
|---|---|---|
| `name` | The language's own name for itself | `Deutsch` |
| `english` | Its name in English | `German` |
| `tag` | Its code | `de`, `pt-BR` |
| `by` | Who made it | `Someone, SomeoneElse` |
| `state` | How it stands | `Being worked on` |

To help with a language that is here already, use its own folder instead.

## Translate

Each file has the English above every text:

```
 # "Your password is changed."
 ACCOUNT_YOUR_PASSWORD_IS_CHANGED:0 ""
```

Write yours between the quotes. Leave everything else as it is.

```
 # "Your password is changed."
 ACCOUNT_YOUR_PASSWORD_IS_CHANGED:0 "Dein Passwort ist geändert."
```

- **You don't have to finish.** An empty text is shown in English.
- **`$NAME$` is a value** the game puts in, such as a number or a pilot's name. Keep it, spelled as it is. It can stand anywhere in your sentence.
- **`**text**` is bold.** Put the stars around the same part.
- **`\n` is a new line. `\"` is a quotation mark.**
- **`[[topic:pet|the P.E.T.]]` is a link** to a page of the Help window. Translate what stands after the `|`, and leave the rest as it is.
- **`<` cannot be used, nor codes such as `&amp;`.** Write the sign itself (`&`). A text with one is shown in English.
- **A key that ends in `_SHORT`** stands in a very small place, such as a button's corner. Keep it to a few letters.
- **The number after the colon** says which version of the English you translated. When the English changes, the text is marked. Look at yours again, then set the number it says.
- **Save as UTF-8.** Every good text editor does.

### Numbers

Some texts change with a number: "1 day", "3 days". They have several lines, ending in `_one`, `_two`, `_few`, `_many` and `_other`. Fill in `_other`, and those your language has a form of its own for. German needs `_one` and `_other`. Polish needs `_one`, `_few`, `_many` and `_other`. Leave the rest empty.

### Names

Keep the names of ships, aliens, maps, companies, clans and items the way players of your language know them. If they use the English name, keep it.

## The files

Begin at the top. What is done shows in the game at once, and the rest stays in English.

| File | What is in it | Texts |
|---|---|---|
| `main_menu` | The main menu | 294 |
| `common` | Words that every page has | 30 |
| `starting` | The loading screen, and the connection to a server | 109 |
| `account` | Accounts: logging in, the account page | 180 |
| `servers` | What the servers answer | 283 |
| `game` | The small windows of the game, its log and its messages | 1,235 |
| `settings` | The Settings window: its pages, its explanations, the keys, Cosmetics | 410 |
| `pilots` | Ranks, companies, traits and attributes | 181 |
| `pilot_windows` | The windows about pilots: Pilot Info, Pilot Sheet, Contacts, their moods and names | 653 |
| `items` | Items, ammunition, gear, abilities, formations and jumpgates: their tooltips, the action bar | 1,306 |
| `ships` | The shipyard, ship builds, Ship Warp, the P.E.T., the Skylab, refining and the Assembly | 1,064 |
| `shop` | The shop and the auction | 190 |
| `boxes` | Boxes: bonus, booty, cargo and event boxes, their keys and prizes, the Unboxing window | 233 |
| `missions` | Missions: their names, what they ask for, their stories | 2,019 |
| `clans` | Clans: their window, battle stations, relations | 788 |
| `gates` | The Galaxy Gates and the other gates, and the maps with rules of their own | 468 |
| `events` | Events: daily, weekly and monthly ones, the calendar, the daily login | 730 |
| `achievements` | Achievements and titles: their names, what they ask for, their colours | 833 |
| `world_settings` | A world's settings: New Profile, its Advanced page | 616 |
| `help_articles` | Help: the window, and the articles about ships, aliens, items, maps and gates | 675 |
| `help_systems` | Help: the articles about the game's systems, its events and the DLCs | 1,412 |
| `help_pilots` | Help: the articles about the AI pilots | 679 |
| `help_planner` | Help: the Build Planner | 361 |
| `chat_words` | The AI pilots' own words, and what they understand | 226 |
| `chat_parts` | What stands in a line of the chat: times, prices, reasons, and what the pilots tell each other of the game | 430 |
| `chat_answers` | What the AI pilots answer a player in the chat | 1,991 |
| `chat_life` | What the AI pilots say of everything else | 1,279 |
| `chat_fights` | What the AI pilots say of fights, clans and battle stations | 1,819 |
| `chat_groups` | What the AI pilots say in groups, on orders and at the gates | 1,577 |
| `chat_events` | What the AI pilots say at events | 823 |
| `chat_characters` | What the pilots with a character of their own say: each keeps their own way of talking | 608 |
| `dashboard` | The server dashboard: its pages, its login, and what a server answers there | 981 |

## The AI pilots' chat

In a world whose settings say so, the AI pilots talk in your language and understand it. Their files are the ones that begin with `chat`. They count apart from the game's percentage.

- **Write a line as a player would chat it:** short, in small letters, without a full stop. It does not have to say word for word what the English says.
- **`{name}`, `{map}` and the like are filled in by the game.** Use those of the English line, in any order. You may leave one out if the line still says enough.
- **`{:)}` is a smile** that some pilots add. `{hi}`, `{lol}` and `{gg}` are drawn from the words in `chat_words`.
- **A line may stay empty.** The pilots then say the others you wrote for the same moment. If there are none, they say the English one.
- **`chat_words` first.** A key with `HEAR_` lists what a player may write, as `your word:the English word`. The more of these you write, slang included, the better the pilots understand. The top of the file says how.
- **`chat_parts` next.** These stand inside a line: "back in {when}" with "23 min".

## Try it in the game

The game cannot be downloaded yet. You can translate before then, and try it once it is out.

1. In the main menu, open **Languages**. The bottom of the page shows a folder on your PC.
2. Put your language's folder in it.
3. Open **Languages** again and choose yours.

After a change, choose another language and then yours again, or restart the game.

## Send it

Attach the folder, as a `.zip`, to your issue. If you know GitHub, a pull request with the folder in `languages/` is just as good. Send it as often as you like; it does not have to be finished.

- Write it yourself. A machine's translation nobody has checked is not taken.
- By sending it you let it be part of the game, for free, for everybody. You are named as its translator, unless you'd rather not be.

## Not yet possible

- Languages written from right to left, such as Arabic and Hebrew, are not laid out properly.
- Chinese, Japanese and Korean use your PC's own font, not the game's.
- The rules and terms, the installer and the launcher stay in English for now.
- What a server writes into its log and console is English.
