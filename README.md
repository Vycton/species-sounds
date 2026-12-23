# Species sounds

Short, cleaned recordings of the different sounds of 442 animal species that can be heard in the Netherlands (birds, grasshoppers and crickets, frogs and toads, bats and other mammals): 837 sounds, 3,378 clips. Made for [Anki Naturalist](https://github.com/Vycton/anki-naturalist), whose sound cards download from here.

- `audio/`: the clips (mp3, a few seconds each)
- `spectrograms/`: a spectrogram of each clip, with the same file name
- `sounds.json`: the sounds per species (scientific name), each with its clips and their credits
- `credits.tsv`: one line per clip: recordist, place, year, source, link and licence

## Where the recordings come from

- The [Animal Sound Archive](https://www.tierstimmenarchiv.de/) of the Museum für Naturkunde Berlin
- [xeno-canto](https://xeno-canto.org/)

All credit goes to the recordists. Each clip's recordist, original recording and licence are in `credits.tsv`.

## Licences

Every clip keeps the Creative Commons licence of its recording, given per clip in `credits.tsv`. Most are CC BY-NC-SA: no commercial use, and what you make from them must carry the same licence. Do not treat this repository as having one licence for everything.

**The clips were changed.** They are cut from longer recordings, silence before the sound is removed, background noise is filtered and the volume is evened out. Bats and other ultrasonic sounds are brought down to a pitch people can hear. The spectrograms are made from the changed clips and carry the same licence as their clip.

## How they were made

Recordings were split into calls and grouped by how alike they sound. A clip is only kept when a recogniser (BirdNET, Perch or BatDetect2) gives the right species at least 0.5, and a sound needs at least two such clips. Sounds marked `"doubt": 1` in `sounds.json` were not confirmed by a recogniser. The groups and their names were made from spectrograms, not by an expert, so mistakes are possible.

If a recording is yours and you want it changed or removed, please open an issue.
