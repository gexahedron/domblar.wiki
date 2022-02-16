22 edo has several interesting tunings (which I haven't much tried, yet). Features to try out:
* it distinguishes 10/9 and 9/8, it is not a meantone system (so, should have different comma pumps, or different chord progressions)
* diatonic scale it produces is instead derived from superpyth temperament
* * same melodic structure as meantone's diatonic scale LLsLLLs
* * but thirds approximate 9/7 and 7/6, rather than 5/4 and 6/5
* * septimal comma of 64/63 vanishes, rather than the syntonic comma of 81/80
* * quasi-equal pentatonic scale (step patterns 4 4 5 4 5)
* * more uneven heptatonic scale (step patterns 4 4 1 4 4 4 1)
* tempers out the porcupine comma or maximal diesis of 250/243
* * generator for porcupine is a flat minor whole tone of 10/9, two of which is a slightly sharp 6/5, and three of which is a slightly flat 4/3, implying the existence of an equal-step tetrachord
* * forms MOS's of 7 and 8, which in 22-EDO are tuned respectively as 4 3 3 3 3 3 3 and 3 1 3 3 3 3 3 3 (and their respective modes)
* 164¢ "flat minor whole tone" is a key interval in 22edo, in part because it functions as no less than three different consonant ratios in the 11-limit: 10/9, 11/10, and 12/11. It is thus extremely ambiguous and flexible
* 22edo does not contain a neutral third but both the 5-limit thirds have a "neutral-like" quality since they are tempered closer together rather than farther apart as in 12edo
* also supports Orwell temperament
* * septimal subminor third as a generator (5 degrees)
* * MOS scales with step patterns 3 2 3 2 3 2 3 2 2 and 1 2 2 1 2 2 1 2 2 1 2 2 2
* In the 7-limit 22edo tempers out certain commas also tempered out by 12-et; this relates 12 equal to 22 in a way different from the way in which meantone systems are akin to it. Both 50/49, (the jubilee comma), and 64/63, (the septimal comma), are tempered out in both systems
* * (tritone substitution) Hence because of 50/49 they both equate the two septimal tritones of 7/5 and 10/7
* * and because of 64/63 they both do not distinguish between a dominant seventh chord and an otonal tetrad
* 22edo instrument can play any music in 11edo
* contains Paul Erlich's decatonic scales (pajara)
* * https://en.xen.wiki/w/Pajara

https://en.xen.wiki/w/22_EDO_Chords
* triads - major, minor, supermajor, subminot, magical, tiny, giant
* While triads show promise, the real fun is tetrads in 22 EDO

https://en.xen.wiki/w/22edo_modes
...

https://en.xen.wiki/w/William_Lynch%27s_Thoughts_on_Septimal_Harmony_and_22_EDO
...

https://en.xen.wiki/w/Porcupine
...

https://en.xen.wiki/w/Superpyth
...

some music for inspiration maybe
* Sevish - Starfish - https://www.youtube.com/watch?v=Z0seAc_Snk4
* jollybard - porcupine - https://jollybard.bandcamp.com/track/porcupine
* qantuum live - Trippin' balls in ET22 (FoxDot) - https://www.youtube.com/watch?v=fBGPkJUaNig
* Paul Erlich - Tibia
...



My code can produce MOS scales:
* 5 notes
* * Orwell[5] - 55255
* * Superpyth[5] - pentatonic - 45454
* 6 notes
* * Doublewide[6] - 551551
* * Hedgehog[6] - 353353
* * Astrology[6] - 434434
* 7 notes
* * Porcupine[7] - 3334333
* * Superpyth[7] - diatonic - 4144414
* 8 notes
* * Porcupine[8] - 33333331
* * Hedgehog[8] - 33323332
* * Pajara[8] - (2, 2, 2, 5, 2, 2, 2, 5)
* 9 notes
* * Orwell[9] - 232323232
* 10 notes
* * Pajara[10] - symmetric decatonic - 2232222322
* * Astrology[10] - 3131331313
* 12 notes
* * Pajara[12] - 222221222221
* 13 notes
* * Orwell[13] - 2122122212212

more (all of them are from 11 edo):
* * (2, 6, 2, 6, 6) - https://en.xen.wiki/w/3L_2s
* * machine[5] - (4, 4, 4, 4, 6)
* * machine[6] - (2, 4, 4, 4, 4, 4)
* * (2, 2, 2, 4, 4, 4, 4)
* * joan[7] - (2, 2, 2, 6, 2, 2, 6) - https://en.xen.wiki/w/2L_5s (antidiatonic)
* * orgone[7] - (2, 4, 2, 4, 2, 4, 4)
* * (2, 2, 2, 2, 2, 4, 4, 4)
* * (2, 2, 2, 4, 2, 4, 2, 4)
* * (2, 2, 4, 2, 2, 4, 2, 4) - https://en.xen.wiki/w/3L_5s
* * (2, 2, 2, 2, 2, 2, 2, 2, 6) (pathological (?))
* * (2, 2, 2, 2, 2, 2, 2, 4, 4)
* * (2, 2, 2, 2, 2, 2, 4, 2, 4)
* * (2, 2, 2, 2, 2, 4, 2, 2, 4)
* * joan[9] - (2, 2, 2, 2, 4, 2, 2, 2, 4) - https://en.xen.wiki/w/2L_7s (joanatonic)
* * (2, 2, 2, 2, 2, 2, 2, 2, 2, 4) (pathological (?))
* * 11 edo - (2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2)
* * https://en.xen.wiki/w/11edo_modes

So, the code can produce all of useful MOS scales

TODO:
* how do I actually use this?
* * закодить гармонии надо
* * и глянуть прогрессии аккордов

scales/modes I like:
* 2, 2, 2, 5, 2, 2, 2, 5
* 3, 3, 4, 3, 3, 3, 3
* 3, 3, 3, 3, 3, 1, 3, 3
* 3, 3, 3, 3, 1, 3, 3, 3 (sounds very bright)