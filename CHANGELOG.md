# Changelog

Every version of Secure Password Generator and what changed in it, newest first. Dates are the day I released each one.

## v1.1.3 (2027-01-01)

A security and correctness release. The random numbers in earlier versions were not affected, but some strength ratings were wrong and some settings did not do what they promised. If you used v1.1.2 or earlier, please read the [security notice](README.md#security-notice-v112-and-earlier), which lists the affected settings and says when to consider a new password.

Fixed
- Every strength figure now belongs to the value beside it. Generate, a single card's regenerate button, Syntax Overdrive, Mutation and Synergy cards, Copy All and Export all use one stored result per value. Before, TIER kept the label of an earlier password when a card was reused, and the regenerate button left the length and the time to crack unchanged.
- Times to crack now follow from the stated rate. The old labels did not: a three-word passphrase said "Hours" and takes under a second at 1 trillion guesses a second.
- Entropy is counted from the way a value is made, with every rule and filter included, and is the same wherever it is shown. The estimates, bonuses and penalties are gone.
- Min 3 of each class counts symbols too. If the rules cannot all be met, the page says why and generates nothing. Before, it dropped the rules without saying so.
- CLI-Safe keeps only letters, numbers and - _ +, never starts with a symbol, and joins passphrases with - _ or a dot. It was tested unquoted on Windows in Bash (Git for Windows), Windows PowerShell 5.1 and cmd.exe, and in no other shell. Before, it let through characters such as ; * ( ) # and !, and spaces in passphrases.
- Non-Ambiguous no longer deletes letters from passphrase words. It now applies to the added digits and the separators, which it missed before.
- Pool Depth takes words evenly from A to Z instead of the first ones in the alphabet.
- Repeated entries are gone from the word lists: 22 in the sentence-style lists and 4 in the themed ones. No word was removed. A word that is in two chosen themes counts once.
- Changing a setting now marks the cards on the page as out of date, as the README always said it did.

Changed
- The default passphrase has six EFF words, 77.5 bits, instead of three or four. Default offers 5 or 6 words and Extra 6 or 7. Simple starts at four words and, without added numbers, is rated WEAK or VERY WEAK.
- Sentence-style (Syntax) and themed phrases have their own word counts. Auto, the default, uses as many words as it takes to match six EFF words: 11 for a sentence, 12 to 15 for a single theme. Shorter counts are available with a warning.
- New tiers: VERY WEAK (under 40 bits), WEAK (under 60), FAIR (under 75), STRONG (under 112) and VERY STRONG. They go by min-entropy, which is how hard the likeliest result is to guess.
- RESIST is now OFFLINE (stolen fast hashes, 1 trillion guesses a second) and ONLINE (a login that never locks, 10 guesses a second).
- Times to crack are presented as illustrative averages from assumed guessing rates, not guarantees. INFO, the FAQ and About say that a strong rating does not protect against phishing, a password used on several sites, or a compromised device or website.
- HASH is now INFO. It explains the figures and adds the time against a slow hash such as bcrypt. The SHA-256 is offered only from 112 bits up, because a bare hash of a weak password helps whoever finds it.
- The presets are renamed to say what they are, such as NIST Length and Microsoft Entra ID, with a note that they are starting points and not official rules.
- The clipboard pill stays lit as Not cleared when the browser refuses to clear, and the page says that clipboard history may keep a copy.
- Awesome Mode's own tier words now follow the strength instead of replacing it.
- An export gives each value its own tier and offline time, and says if the settings were changed after generating.
- The README, the docs and the in-page text no longer claim more than the tool does, and say where the word lists come from.

Added
- A new link-preview description to go with the new preview picture.
- A Content Security Policy inside the file, so a downloaded copy also blocks every connection and outside resource.
- A security notice, an explanation of how strength is worked out, word list sources and licenses, and an acknowledgment of Fair Go PDF, whose MIT-licensed improvements are part of this release.

The function that draws random numbers and the EFF word list are unchanged.

## v1.1.2 (2026-11-17)

Fixed
- The regenerate button on a single card now works in Passphrase and Custom. Generate reuses the cards already on the page, and each card's button kept the mode it was first built in. After switching to Passphrase or Custom from another mode, the button called the wrong generator, hit an error and left the card unchanged. It now reads the mode at the moment it is pressed.

Changed
- The footer and the page's structured data show version 1.1.2.
- The README shows current screenshots of the generator, one in the standard look and one in Awesome Mode.

The random functions, the word lists and the password modes are unchanged.

## v1.1.1 (2026-11-15)

Added
- Word Count, Separator and Add numbers to words now work at every passphrase verbosity: Default, Extra, Advanced and Maximum as well as Simple. Before, only Simple had them.
- Word Count lists each count in the verbosity's range (3 or 4 for Default, 5 to 7 for Extra, 7 to 9 for Advanced, 10 to 14 for Maximum), plus Random, which picks a count for each phrase the way earlier versions did. Random is selected by default, so a passphrase from an untouched page is the same as in v1.0.1. Simple has no Random and still starts at 3 words. Each verbosity keeps its own choice.
- Separator and Add numbers to words also apply with Syntax on.
- Share and Buy me a coffee links in the RadMage Labs bar at the top and in the footer. Share always passes https://radmagelabs.com/password/, even from a downloaded copy. Where the device has a share sheet it opens that; otherwise, or if the sheet fails, it copies the link. Copying the link stops the clipboard's 8-second auto-clear, which would otherwise wipe the link. The coffee link opens in a new tab, so generated passwords stay in this one.

Changed
- Mask Output is off when the page opens, so generated values show straight away. Turn it on, or press Ctrl+Space, to hide them.
- With Additional separators & transforms on, the Separator row is hidden, because the toggle picks its own separators. Add numbers to words still applies, and its digits go on before any transform.
- With Add numbers to words on, entropy counts log2(100), about 6.64 bits, for each word's number at every verbosity. With transforms on too, that replaces the old 6-bit estimate for a number at the end of a word.
- The EFF status strip names the separators in use instead of always saying space-separated.
- The footer and the page's structured data show version 1.1.1.
- The README, the docs and the in-page Reference describe the options at every verbosity and say Mask Output starts off. The README links this changelog and the coffee page.

The random functions, the word lists and the password modes are unchanged.

## v1.0.1 (2026-10-26)

Changed
- Corp Mode no longer has an Intensity control. The slider and the Status chip beside it appear only in Awesome Mode, where they go with the flavors.
- In Corp Mode, passphrases always use the default intensity (Low), the same as a fresh page load before this release. With Additional separators & transforms on, that means one separator per phrase from - _ and . .
- A .txt export made in Corp Mode is titled "Secure Password Generator Export" and carries no Awesome Mode wording: the Flavor Engine title and the Intensity, Conflicts, Synergies, Flavors and Dual Output lines appear only in exports made in Awesome Mode.
- Corp Mode's About panel no longer mentions Intensity, and the separators toggle tooltip says "word transforms".
- The README and the docs list Intensity under Awesome Mode.

The generation engine is unchanged.
