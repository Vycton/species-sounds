# Species sounds

Short, cleaned recordings of the different sounds of 446 animal species that can be heard in the Netherlands (birds, grasshoppers and crickets, frogs and toads, bats and other mammals): 840 sounds, 3,395 clips. Made for [Anki Naturalist](https://github.com/Vycton/anki-naturalist), whose sound cards download from here.

- `audio/`: the clips (mp3, a few seconds each)
- `spectrograms/`: a spectrogram of each clip, with the same file name. The hunting calls of 16 bats (files named `...-calls-...`) have a picture of their calls instead: three calls zoomed in, with a dotted line at the frequency where each is loudest
- `sounds.json`: the sounds per species (scientific name), each with its clips and their credits
- `credits.tsv`: one line per clip: recordist, place, year, source, link and licence

## Where the recordings come from

- The [Animal Sound Archive](https://www.tierstimmenarchiv.de/) of the Museum für Naturkunde Berlin
- [xeno-canto](https://xeno-canto.org/)
- [iNaturalist](https://www.inaturalist.org/), for some of the bats

All credit goes to the recordists. Each clip's recordist, original recording and licence are in `credits.tsv`.

## Licences

Every clip keeps the Creative Commons licence of its recording, given per clip in `credits.tsv`. Most are CC BY-NC-SA: no commercial use, and what you make from them must carry the same licence. Do not treat this repository as having one licence for everything.

**The clips were changed.** They are cut from longer recordings, silence before the sound is removed, background noise is filtered and the volume is evened out. Bats and other ultrasonic sounds are brought down to a pitch people can hear. The spectrograms are made from the changed clips and carry the same licence as their clip.

## How they were made

Recordings were split into calls and grouped by how alike they sound. A clip is only kept when a recogniser (BirdNET, Perch or BatDetect2) gives the right species at least 0.5, and a sound needs at least two such clips. Sounds marked `"doubt": 1` in `sounds.json` were not confirmed by a recogniser. The groups and their names were made from spectrograms, not by an expert, so mistakes are possible.

The bats' hunting calls with a picture (`"calls"` in `sounds.json`) were chosen differently: by the recordist's identification, and because their peak frequency and shape agree with the other recordings of the species. The recordings were found through [ChirosetEurope](https://doi.org/10.5281/zenodo.20773227). `"calls"` gives the measured peak in kHz (typical, from, to) and the length. `"either"` names species whose calls sound the same.

Some older clips of these bats are still in the folders, but no longer in `sounds.json`.

## Made with AI

The recordings are real and made by the credited recordists. The rest was made with AI: Claude (Anthropic) wrote the software that cut, filtered and grouped them, named the sounds from their spectrograms (not by listening), and wrote this text. BirdNET, Perch and BatDetect2, which are AI models too, checked the species.

If a recording is yours and you want it changed or removed, please open an issue.
