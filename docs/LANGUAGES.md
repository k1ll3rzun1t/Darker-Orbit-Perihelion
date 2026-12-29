# Translating the game

English is the original. Every other language is made by players, and anybody can help. You need a text editor and nothing else.

The game's text is being moved into these files a part at a time. **1,390 texts are ready now:** the main menu, accounts, new profiles, the world settings, the server list, traits and ranks. Still to come: the game's own windows, items and messages, the Help wiki and the AI pilots' chat.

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
- **`<` and `>` cannot be used.** A text with one is shown in English.
- **The number after the colon** says which version of the English you translated. When the English changes, the text is marked. Look at yours again, then set the number it says.
- **Save as UTF-8.** Every good text editor does.

### Numbers

Some texts change with a number: "1 day", "3 days". They have several lines, ending in `_one`, `_two`, `_few`, `_many` and `_other`. Fill in `_other`, and those your language has a form of its own for. German needs `_one` and `_other`. Polish needs `_one`, `_few`, `_many` and `_other`. Leave the rest empty.

### Names

Keep the names of ships, aliens, maps, companies, clans and items the way players of your language know them. If they use the English name, keep it.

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
- The AI pilots chat in English. They will get languages of their own later.
