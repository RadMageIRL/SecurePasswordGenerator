# Secure Password Generator

A single-file, client-side password and passphrase generator. Everything runs in
the browser - no build step, no dependencies, no network calls, no storage.
Open `Secure-Password-Generator.html` in any modern browser and it works.

Use it online at [radmagelabs.com/password](https://radmagelabs.com/password/), or download the
file and run it offline. What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

Generated values exist only in page memory and are gone the moment the tab is
closed. The tool is built for generating strong credentials for work accounts,
service accounts, databases, API tokens, and anything you need to memorize.

---

## Security notice: v1.1.2 and earlier

**The random numbers were not affected.** Every public version picks its characters and
words with `crypto.getRandomValues()` and rejection sampling, so no password was
predictable. v1.1.3 uses the same function as v1.1.2.

**Some strength ratings and settings were wrong**, in every version from the first one
in June 2026 to v1.1.2:

| Setting | What was wrong | Consider a new password if |
|---|---|---|
| **TIER**<br>every mode | A reused card kept the label of an earlier password, so a two-word passphrase could say STRONG. Nothing was ever rated below MODERATE. | You picked it by its TIER. Check it against the rows below. |
| **RESIST**<br>every mode | The times did not follow from the stated 1 trillion guesses a second. A three-word passphrase said "Hours"; at that rate it takes under a second. | You relied on that time. Check it against the rows below. |
| **Passphrase**<br>Simple and Default | Three or four words by default, 38 or 51 bits. EFF suggests six, 77 bits. | It has four words or fewer. With added numbers, three or fewer. |
| **Pool Depth**<br>1,000 to 4,000 words | Each word is weaker than one from the full list: 10 to 12 bits against 12.9. | It has five words or fewer, or six or fewer from the 1,000-word pool. With added numbers, three or fewer. |
| **Syntax**<br>sentence-style phrases | The word lists are short, about 6 to 7 bits a word, so a phrase needs about twice as many words as an EFF passphrase. | It has nine words or fewer. With added numbers, four or fewer. |
| **Flavors**<br>Awesome Mode | The word lists are shorter still, and the bits on the card could be about twice the real value. Four words from one theme are worth about 20 to 26 bits. | It is a themed phrase, Mutation and Synergy cards included. |
| **Custom**<br>short lengths | A short password was still rated MODERATE. | It is shorter than 10 characters with all four kinds, 11 with letters and numbers, 13 with one case of letters, or 19 with digits only. |
| **Min 3 of each class**<br>Custom; the Service Account and Azure AD presets | Symbols were never checked, and the rule was dropped without a word when the length was too short. | A policy requires those characters and the password lacks them. The strength was hardly affected. |
| **CLI-Safe**<br>any mode; the Service Account, Linux / CLI and Azure AD presets | It let through characters that shells act on, such as `;` `*` `(` `)` `#` and `!`, and spaces in passphrases. | You passed it unquoted on a command line. The shell may have cut it short or changed it. |
| **Non-Ambiguous**<br>passphrases | It deleted letters such as l and o from the words, which costs at most about 1 bit a word. | Not needed for this alone. |

The word and character limits in the table mark 60 bits, the line under which v1.1.3
rates a password WEAK.

It matters most where someone could guess offline: a password manager, disk encryption,
Wi-Fi, or a login whose password database may leak. Passwords from the five fixed modes,
Simple to High Security, have about 68 bits or more and do not need replacing because of
this notice.

**Why there is no formal advisory.** No CVE or formal advisory was published. No
password was predictable, disclosed or sent anywhere, and the page has no package or
update channel that an advisory would reach. The faults were wrong labels, a default
that was too short and settings that were not enforced. That is a real risk for anyone
who trusted them, which is why this notice stands at the top of the README, the docs and
the release.

v1.1.3 fixes all of these. The [changelog](CHANGELOG.md) has the details.

---

## Quick start

1. Open the HTML file in a browser (double-click, or serve it however you like).
2. Pick a **mode** (Simple → High Security, Custom, or Passphrase).
3. Set **QTY** and click **Generate**.
4. Click any card to copy it, or use **Copy All** / **Export .txt**.
5. Turn on **Mask Output** (off by default) to hide values on screen. CTRL + SPACE
   toggles it.

That's it. No install, no config files.

![Secure Password Generator in Passphrase mode, showing the word count and separator options and five generated passphrases](assets/screenshot-corp.png)

---

## Security model

| Property | Detail |
|---|---|
| **Randomness** | All randomness comes from `crypto.getRandomValues()` (CSPRNG). `Math.random()` is never used anywhere. |
| **Unbiased selection** | `secureRand()` uses rejection sampling so there is no modulo bias, even for large word pools. |
| **Strength figures** | Worked out from the choices that made each value, for an attacker who knows every setting. See [How strength is worked out](#how-strength-is-worked-out). |
| **Rules are kept or refused** | If a password cannot meet the rules you set, the page says why and generates nothing. |
| **Zero persistence** | No `localStorage`, no `sessionStorage`, no cookies, no server calls. Passwords live only in memory. |
| **Client-side only** | The entire app is one HTML file. Nothing is transmitted or logged. |
| **Verifying a download** | This README publishes the file's SHA-256; see [Verifying a download](#verifying-a-download). |
| **Content policy** | The file carries its own Content Security Policy, which blocks every connection, outside image, font and frame, in a downloaded copy too. |
| **Clipboard** | The page tries to clear the clipboard 8 seconds after a copy. That is a convenience, not a guarantee; see below. |

**What it cannot do**

- **Clipboard.** Browsers only allow clearing while the tab has focus. When they refuse,
  the pill stays lit as *Not cleared*. Clipboard history (Win + V on Windows), clipboard
  managers and synced clipboards can keep a copy that no web page can remove.
- **Content policy.** All of the page's code is inside the file, so the policy has to
  allow inline scripts. It stops data leaving the page. It does not protect a copy that
  someone has modified; check the [SHA-256](#verifying-a-download) for that.
- **Anything but guessing.** The bits, the rating and the times are about guessing. A strong
  rating does not protect against phishing, a password used on several sites, malware, a
  browser extension that reads pages, someone watching the screen, or a site that is
  compromised or stores passwords badly.

The file makes no network requests at all. It uses the system's own fonts, so it
works air-gapped as it is.

---

## Verifying a download

The SHA-256 of the current `Secure-Password-Generator.html` is:

```
8174fab2cf8c7faa15306f5c55f777d468032d5d244d2decd8b34aee52c912be
```

Check a downloaded copy before using it on sensitive systems:

- Windows: `certutil -hashfile Secure-Password-Generator.html SHA256`
- macOS or Linux: `shasum -a 256 Secure-Password-Generator.html`

Download the file with GitHub's **Download raw file** button. A Git checkout on
Windows can convert line endings, which changes the hash. The page does not show
a hash of itself, because a modified copy could display any value it liked.

---

## Modes

### Fixed character-set modes

Each password has at least one character of every kind its mode uses, and every password
that meets that rule is equally likely.

| Mode | Length | Characters | Strength |
|---|---|---|---|
| **Simple** | 12 | A to Z, a to z, 0 to 9, `! - +` | 70.8 bits |
| **Medium** | 16 | A to Z, a to z, 0 to 9, `! @ # $ % ^ & * - _ + =` | 99.1 bits |
| **Complex** | 24 | adds `( ) [ ] { } < > ? / \|` | 153.7 bits |
| **Extended** | 32 | adds `~ \`` | 206.1 bits |
| **High Security** | 64 | adds `: ;` | 414.4 bits |

### Custom

Full control over the characters, the length (1 to 256) and the rules.

**Kinds of character:** Uppercase, Lowercase, Numbers, Symbols (toggle any on/off).

**Rules:**
- *Starts with letter* - first character is always a letter.
- *No adjacent repeats* - no character appears twice in a row.
- *Min 3 of each class* - at least 3 characters of every kind that is switched on,
  symbols included.

If the rules cannot all be met, for example 3 of each of four kinds in 8 characters, the
page says so and Generate stays off.

**Presets.** One click sets the length, characters, filters and rules. They are starting
points, not official rules from the companies or standards they name, so check what your
own system accepts.

| Preset | Length | Settings | Strength |
|---|---|---|---|
| Service Account | 28 | CLI-Safe symbols, starts with a letter, 3 of each kind | 164.9 bits |
| Linux/CLI Secret | 24 | CLI-Safe symbols | 144.4 bits |
| API Key / Token | 48 | letters and numbers, starts with a letter | 285.5 bits |
| Database Password | 24 | letters and numbers, 3 of each kind | 142.5 bits |
| NIST Length | 20 | all kinds, Non-Ambiguous | 125.7 bits |
| Microsoft Entra ID | 16 | CLI-Safe symbols, 3 of each kind | 89.3 bits |
| AWS Secret | 32 | letters and numbers, starts with a letter | 190.2 bits |
| Wi-Fi WPA2/WPA3 | 20 | all kinds, Non-Ambiguous | 125.7 bits |

NIST SP 800-63B-4 asks for at least 15 characters when a password is the only factor, and
tells sites not to demand mixtures of character types. The NIST Length preset goes by that
length; it is not an official NIST format.

### Passphrase

Random words from the **EFF Large Wordlist** (7,776 words, 12.92 bits a word). The default
is **six words separated by spaces**, 77.5 bits, which is what EFF suggests.

**Passphrase options:**

- **Pool Depth** - 1,000 / 2,000 / 4,000 / 7,776 words, taken evenly from A to Z. A smaller
  pool makes every word weaker: 9.97 bits a word for 1,000, against 12.92 for the full list.
- **Verbosity** - how many words: Simple (2 to 4), Default (6, or 5), Extra (6 to 7),
  Advanced (7 to 9), Maximum (10 to 14). Without added numbers, Simple is rated WEAK or
  VERY WEAK, and the page says so.
- **Word Count** - pick an exact count from the verbosity's range, or **Random** for a
  different count in each phrase. Simple has no Random. Each verbosity keeps its own choice.
- **Separator** - space, `-`, `_`, `.`, `*`, `/` or `\`; switch on several to mix them, one
  picked at random per gap. Space is the default.
- **Add numbers to words** - two random digits after each word, 6.64 bits a word.
- **Additional separators & transforms** - off: plain words with the separator you pick.
  On: one of `-` `_` `.` for the whole phrase, and about one word in seven starts with a
  capital. Simple doesn't offer it.
- **Syntax** - sentence-style phrases: subject, verb, object, with adjectives and nouns
  around them. Each place in the sentence has its own list of 129 to 186 words, about
  7.3 bits a word, so a sentence needs more words than a random phrase. **Auto**, the
  default, uses 11 words to match six EFF words. Shorter counts are there, with a warning.

A line above the options shows the number of words, the bits and the rating before you
generate anything.

---

## Global filters

Two toggles apply on top of any mode:

- **Non-Ambiguous** - leaves out characters that are easy to mix up
  (`0 1 O I L l o | / \ . : ;`). Good for passwords you print or read aloud. In passphrases
  it changes only the added digits and the separators, never the words, so words keep
  their letters `l` and `o`.
- **CLI-Safe** - letters, numbers and `- _ +` only, never starting with a symbol.
  Passphrases are joined with `-`, `_` or `.` instead of spaces.

**CLI-Safe is not a promise.** Values of this kind were tested on Windows 11 as an unquoted
argument in three shells: Bash 5.3 from Git for Windows, Windows PowerShell 5.1 and cmd.exe.
Each one arrived unchanged. PowerShell 7, zsh, fish and the shells of Linux and macOS were
not tested. Programs, connection strings and file formats have their own rules too, and no set of
characters is safe in all of them. Quote the value, or pass it through standard input, a
file or a secret store. A password typed on a command line can also end up in the shell's
history and in the list of running processes.

If a filter and your rules leave nothing to choose from, the page says so.

---

## Output & card metadata

Each generated password is a card showing:

| Field | Meaning |
|---|---|
| **CHAR LEN** | Total character count, including separators. |
| **ENTROPY** | Min-entropy in bits, rounded down. |
| **TIER** | VERY WEAK, WEAK, FAIR, STRONG or VERY STRONG, by entropy. |
| **OFFLINE** | Estimated average time to guess it from stolen, fast hashes, assuming 1 trillion guesses a second. |
| **ONLINE** | Estimated average time to guess it through a login that never locks, assuming 10 guesses a second. |

**INFO** opens the explanation: which kind of entropy the figure is, what it assumes, the
time against a slow hash such as bcrypt, and the SHA-256 for values of 112 bits or more.
Weaker values get no SHA-256, because anyone who holds a bare hash of a weak password can
test guesses against it at full speed. The hash is for checking a copy, or for a system
that stores long random keys that way. It is not a way to store passwords.

**Card actions:** click a card to copy it; click the eye to reveal a masked
value; hold to peek. When you change a setting after generating, the cards dim and say
*Settings changed: regenerate*.

**Toolbar actions:** Generate, Copy All (copies unmasked values), Clear,
Export .txt (timestamped, with the settings and each value's own strength), and Mask
Output (off by default).

`Ctrl + P` / File → Print produces a clean credential sheet.

---

## How strength is worked out

The figure comes from how a value is made, not from how it looks. It assumes that the
attacker knows this page, every setting you used, the word lists and the number of words.

**Three numbers that are often mixed up**

- **Search space** - how many different results can come out.
- **Shannon entropy** - how surprising a result is on average.
- **Min-entropy** - how hard the *most likely* result is to guess. It is never higher than
  the other two, so this is the one on the card.

When every result is equally likely, all three are the same. That is so for every password
mode, and for passphrases without transforms. Word transforms make some results likelier
than others; INFO then shows all three.

**How each kind is counted**

- **Passwords** - the number of passwords that meet all the rules, counted in full: minimum
  per kind, starts with a letter, no adjacent repeats and the filters included.
- **EFF passphrases** - `words x log2(pool size)`, plus `log2(separators)` per gap if you mix
  several, plus 6.64 bits a word for added numbers (6 bits with Non-Ambiguous, which leaves
  64 of the 100 pairs).
- **Sentence-style** - the size of the list for each place in the sentence. Grammar adds
  nothing.
- **Themed phrases** - the number of *different* words in the themes you picked. A word in
  two themes counts once.
- **Transforms** - the odds of the likeliest form of each word.

**Ratings and times**

The times are illustrative calculations from assumed guessing rates, not guarantees.

| Tier | Entropy | Illustrative average time offline, assuming 1 trillion guesses a second |
|---|---|---|
| VERY WEAK | under 40 bits | under a second |
| WEAK | 40 to 60 bits | under a second to about a week |
| FAIR | 60 to 75 bits | about a week to 600 years |
| STRONG | 75 to 112 bits | 600 years to over a trillion years |
| VERY STRONG | 112 bits or more | over a trillion years |

- **Offline** means that someone has stolen the password hashes, or an encrypted file, and
  guesses on their own hardware. 1 trillion guesses a second stands for a few graphics
  cards against a fast, unsalted hash: one RTX 4090 does
  [about 0.29 trillion NTLM hashes a second](https://gist.github.com/Chick3nman/32e662a5bb63bc4f51b847bb422222fd).
  A larger attacker is faster, and a slow hash such as bcrypt makes it far harder; INFO
  shows 10,000 guesses a second for that.
- **Online** means guessing through a login page, where the site sets the speed and usually
  locks or slows the account. The page assumes 10 guesses a second with no lockout.
- Times are averages: half of all possibilities. Real attackers can be faster or slower, and
  hardware improves. Entropy and ratings say nothing about phishing, a password used on two
  sites, malware or a compromised website.
- The tier limits are my own. STRONG starts just below six EFF words. VERY STRONG starts at
  112 bits, the line NIST SP 800-63B-4 draws for random look-up secrets: shorter ones must
  be stored with a salt and a password hash.

---

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Enter` | Generate new passwords |
| `Ctrl + Space` | Toggle mask on/off |
| `Ctrl + Shift + Backspace` | Syntax Overdrive - 10 rapid generations, then lock |
| `Escape` | Close any open panel |

---

## SECURED pill commands

Click the **SECURED** pill (top-right), then type within 5 seconds:

| Command | Effect |
|---|---|
| `noclip` | Disable clipboard copy (pill pulses red while active) |
| `clip` | Re-enable clipboard |

---

## Awesome Mode (the fun part)

A green-on-black "Cryptographic Flavor Generator" skin with animated Matrix rain,
hidden behind Corp mode. By design, Corp mode leaks no hint that it exists - so
the entry points are documented here for maintainers.

![Awesome Mode: the green-on-black Cryptographic Flavor Generator with the Pirate flavor on and pirate-themed passphrases](assets/screenshot-awesome.png)

### Entering & exiting

| Method | Effect |
|---|---|
| `Ctrl + Alt + Shift` | Toggle Awesome Mode on/off - the keyboard route in and out |
| Type `awesome` | Into the SECURED pill (within 5s of clicking it) to switch on |
| Type `corp` | Into the SECURED pill to return to the standard Corp view |

The `Ctrl + Alt + Shift` shortcut is intentionally absent from Corp mode's in-app
About panel - it only surfaces in the reference once you're *already* in Awesome
Mode. It's listed here because this README is the full maintainer reference.

### Flavor System

In passphrase mode, Awesome Mode adds 16 themed word pools you can blend into
your passphrases: D&D, Gibson, Star Trek, Star Wars, Cosmic Horror, Mythology,
Linux Kernel, Corp Speak, Pirate, Dune, Dark Souls, Latin, Tolkien, Victorian,
Arthurian, and Hacker.

Themes are short lists, 33 to 84 words, so a themed word is worth 5 to 6.4 bits against
12.92 for an EFF word. **Auto**, the default word count, uses as many words as it takes to
reach 77.5 bits, 12 to 15 for a single theme. You can pick fewer, and the page then rates the phrase
for what it is.

- **Conflicts** - incompatible flavor pairs trigger a conflict flash; click it to
  generate a *Mutation* card blending both pools. The mutation's name in the phrase counts
  for nothing, because it is not random.
- **Synergies** - compatible pairs trigger a synergy flash; click it for a
  *Synergy Bonus* card with dual output.
- **Intensity** - an Awesome-only slider for how aggressive the transforms and
  delimiter variety get. Corp mode has no Intensity control and always uses the
  default (Low). Its tiers also drive the rain speed/color:
  stable → volatile → chaotic → breach.
- **Insane Mode** - activate all 16 flavors at once for a special skin; the rain
  switches to INSANE/MODE characters.

### Generate button morphs

In Awesome Mode the **Generate** button's label changes to reflect flavor state:

- **Single flavor** - shows that theme's action word.
- **Multiple flavors** - cycles through them.
- **Conflict active** - shows `CONFLICT`.
- **Synergy active** - shows `SYNERGIZE`.
- **Both active** - a glitch cycle between states.

### Other Awesome-only behavior

- **Tier wording** - Awesome Mode adds its own word after the strength, such as
  *REALITY BREACH*. The strength itself always stays visible.
- **Lore egg** - hover the Status chip for ~2 seconds at **Maximum** intensity to
  surface a lore one-liner.

Awesome Mode draws from the same random source, but flavors do change the strength: the
word lists are much shorter than EFF's. Go by the bits on the card.

---

## Acceptable use

- Generate credentials for accounts, service accounts, API tokens, and other systems.
- Store generated values in a password manager.
- Never share passwords over unencrypted channels (email, chat).
- Verify a downloaded copy's SHA-256 against [the published value](#verifying-a-download)
  before use on sensitive systems.
- Download offline copies only from this project's GitHub repository.

Questions or problems: open an issue on GitHub or email radmageirl@radmagelabs.com.
If you'd like to support future projects, you can
[buy me a coffee](https://buymeacoffee.com/radmageirl).

---

## Technical notes

- **Single file.** All HTML, CSS, and JS (including the full 7,776-word EFF
  wordlist) are inline. Nothing else is required to run it.
- **No dependencies / no build.** Pure vanilla JS with no network requests; works
  offline as it is.
- **Browser support.** Any modern browser with the Web Crypto API
  (`crypto.getRandomValues`, `crypto.subtle`).
- **Engine.** The code that makes the values and counts their strength sits in one marked
  block of the file (`ENGINE:START` to `ENGINE:END`) with no page code in it.

---

## Word lists and where they come from

- **EFF Large Wordlist.** 7,776 words by Joseph Bonneau for the Electronic Frontier
  Foundation, [published 2016-07-19](https://www.eff.org/deeplinks/2016/07/new-wordlists-random-passphrases).
  The copy here has the same words in the same order as
  [EFF's file](https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt), without the
  dice numbers. EFF publishes its own material under Creative Commons Attribution, unless
  otherwise noted. When the list came out, its copyright page linked
  [CC BY 3.0 US](https://creativecommons.org/licenses/by/3.0/us/)
  ([copy from July 2016](https://web.archive.org/web/20160721232015/https://www.eff.org/copyright)).
  Today the [page](https://www.eff.org/copyright) names
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) in its text and still links 3.0 US
  from its badge. Both ask for credit, a link to the license and a note of changes, which
  this entry gives. EFF does not endorse this project.
- **Sentence-style lists** (subjects, verbs, objects, adjectives, nouns) and **themed
  lists.** Original work by RadMageIRL for this project, under the MIT License like the rest
  of the code. v1.1.3 removed 26 repeated entries and no words.
- Some themed words are names from games, books, films and shows. Those names belong to
  their owners, who have no connection with this project and do not endorse it.

---

## Acknowledgments

The password tool in [Fair Go PDF](https://github.com/Sr-Oz/FairGoPDF) follows this
generator's modes, presets and word counts, and improves on them. v1.1.3 adapts three of
those improvements: counting how likely a random draw is to meet the rules, working out
guessing times from a stated rate, and taking smaller word pools evenly from the whole
list. Each was tested against independent counts. The code is used under the MIT
License, and its notice is in the file. Thank you to its contributors.

---

## License

[MIT](LICENSE). The EFF word list keeps its own license, described above.
