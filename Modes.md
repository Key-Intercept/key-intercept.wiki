This is a comprehensive list of all modes currently available on Key-Intercept. As well as a description on how they work.

# Running Order

Each mode in key intercept takes turns applying itself over your message. Since these are chained together, past modes are able to be affected by future ones. This is the execution order of each mode:

1. [Rules Mode](./Rules.md)
2. [Horny Mode](#horny-mode)
3. [Pet Mode](#pet-mode)
4. [Bimbo Mode](#bimbo-mode)
5. [Gag Mode](#gag-mode)
6. [Drone Mode](#drone-mode)
7. [UWU Mode](#uwu-mode)
8. [Censored Mode](#censored-mode)

**What does this mean?**

Well, this means that if a pet is gagged, their words will be convered to pet noises, which will then be edited by the gag. However, a gagged drone will still have their Header and Footer text as expected and this will not be affected by the gag.

# Gag mode

> This is Tom's favourite one

This mode simulates the user having a gag in their mouth. They will be almost entirely uncomprehensible, only able to pronounce vowels and the constonants "G" and "H". These were chosen to try and simulate the sound of a person being gagged.

The algorithm used for this is intelligent and will adapt to the user's message. It works by:

1. iterating over each letter in the message
2. If the letter is a vowel, punctuation, space or the letters G or H, do not change it
3. Otherwise, replace it with either G or H chosen randomly (this will adapt to the case of the character in question)

```md
Gag -> Gag
Test -> Hehg
I am saying a message -> G ah gahigg a heghage
```

As a result of the intelligence of this algorithm, it is theoretically possible to guess what the user is trying to say.

# Pet Mode

This mode causes the user to begin to transform into a pet. Currently there are 7 animal types available, each with their own set of noises:

- Puppy: woof, wruff, ruff, arf
- Kitty: meow, mrow, nya, mreow, mew
- Cow: moo, mmmooo
- Fox: yip, eeeekkkk, waaaaaaaahh, eeeee, grrrrr, grr-uff, eeeek
- Bird: tweet, squark, chirp, caw
- Bee: bzzzz, buzz
- Bunny: squeak, pyon

> For around 12 hours, fox also had the sound "woman being murdered", however, this was removed at the request of a user.

This program works by iterating over each word, for each one, a random number is generated. If this number is less than "pet-amount" then the word will be replaced with a random noise for the selected animal. This allows the simulation of a user "transforming" or "becoming" a pet rather than instantly being incomprehensible due to animal noises.

# Drone Mode

Drone mode has 3 primary features: the header & footer text, depersonalisation and the *glitches*.

The header and footer text work by defining 2 pieces of text, 1 which will appear above the users message, and the other which will be below. These are wrapped in "\`" to give it a `code like effect`. There are 4 options that will adapt to your message. These are:

- Speech Mode (default)
- Action mode (message wrapped in `*`)
- Whisper Mode (message begins with `-# `)
- Loud Mode (message wrapped in `**`)

These blocks will also wrap around blocks of text, meaning if you send multiple messages without interruption, the blocks will only appear above the first and beneath the last, unless the mode changes.

The depersonalisation works by using basic regex to stop the user from referring to themself using 1st person pronouns. Instead limiting them to refer to themselves as "This One" and "It"

The glitches are an optional feature, where in which drones can be "damaged" which will increase the chance of "glitches". Where these glitches manifest in the form of `beep`s, `bzzt`s and word slurring. After health becomes less than 10, it will "bluescreen", causing any message to be replaced with "`This Drone haaaaas receieved bzzzzt, ppplease provide repaiirs using beep '/repair', tthank youu. Returned Error: 0x7547372482`"

# Bimbo Mode

This mode is designed to cause the user to appear *dumb*. It does this by over using certain "gargle words" as well as limiting the maximum character length of words, to force the user to use shorter words.

The mode will randomly insert random words from a set of "gargle words" throughout the message, as well as forcing "like totally" it to appear after any pronoun.

The gargle words are as follows:

- like
- hehe
- uhh
- totally
- so dumbb

It will then also check the character count of each word, if it is over the specified limit, then the word will go until the maximum allowed word size - 2 (to avoid edge cases) and replace the rest of the message with "uhhh long words harddd hehe"

> Fun Face: This was developed at the same time as Pet Mode for a user who requested the ability to have a user sound like a "Bimbo Cow"

# Horny Mode

> I do not like this mode its boring imo

Horny Mode will randomly insert "horny" words between the words in the message.

The current list of horny words is: "hmmph", "nngh", "ahhh", "ooh", "oohh", "mmm", "hehe", "hehehe", "heheh", "eheh", "ehehe", "eheheh", "guhh", "pleasee", "need to cumm", "oh goshh", "ohhh", "ahhh", "cummm", "gggg"

# UWU Mode

This mode will make someone talk with a bit of an uwu twist.

It will automatically convert the following:

- "th" --> "d"
- "r" --> "w"
- "u" --> "uw"

# Censored Mode

This mode will stop you saying certain things, it will replace any of these words with a "Censored replacement"

The Censored replacement will repeat enough times to cover the entire length of the censored word.
