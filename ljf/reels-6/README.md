# Le Juste Frip — Reels 6 : rushes générés

Rushes bruts pour 3 Reels (r4, r5, r6) : 9 plans vidéo, 6 musiques, 3 voix off.
Aucune publication. Aucun montage (fait par DJIII).

## Vidéos — `minimax.video-gen.h3.generate` (MiniMax H3-Max, 768P, 9:16, 5 s, sans audio)

| Fichier | Plan |
|---|---|
| `r4-1.mp4` | dawn at a Parisian street flea market, vendors unpacking boxes onto folding tables, blue and orange morning light |
| `r4-2.mp4` | close-up of hands flipping through a rack of vintage jackets at an outdoor flea market at sunrise, shallow depth of field |
| `r4-3.mp4` | a hand pulls a vintage brown leather jacket off a clothing rack at a flea market, golden morning light, slow motion |
| `r5-1.mp4` | hands open a wooden wardrobe in a cozy Paris apartment bedroom and take out a vintage leather jacket, window light |
| `r5-2.mp4` | extreme close-up of a worn clothing label inside a vintage jacket collar, fingers turning it toward the camera, label text blurred *(2e prise)* |
| `r5-3.mp4` | top-down view of a vintage leather jacket laid flat on a white bed, a hand holds a smartphone above it taking a photo, phone screen not visible |
| `r6-1.mp4` | close-up of a hand holding a few euro coins and a 10 euro note above a flea market table covered with second-hand clothes |
| `r6-2.mp4` | two pairs of hands negotiating over a folded denim jacket at an outdoor flea market stall, one hand offering euro coins |
| `r6-3.mp4` | a hand holds a smartphone pointed at a denim jacket on a flea market stall as if scanning it, screen facing away from the camera |

Suffixe ajouté à chaque prompt : « realistic smartphone footage, vertical 9:16, natural light, slight handheld motion, no faces, no readable text, no logos ».

Caractéristiques communes : H.264, 768 × 1344 px, 5,17 s, 24 fps, **piste audio supprimée** (l'API renvoie un AAC muet).

Reprise : **r5-2 uniquement**. La 1re prise affichait une étiquette avec du texte pseudo-lisible (lettres déchiffrables) ; la 2e demande une étiquette vierge, rendu retenu.

## Musiques — `google-ai.music-gen.lyria-3-clip` (30 s, instrumental)

| Fichier | Prompt |
|---|---|
| `musique-r1.mp3` | light quiz-show suspense, ticking, 110 bpm |
| `musique-r2.mp3` | upbeat light French house, 120 bpm |
| `musique-r3.mp3` | minimal hip-hop beat, 90 bpm |
| `musique-r4.mp3` | warm lo-fi acoustic guitar, morning market, 90 bpm |
| `musique-r5.mp3` | playful plucked strings, cozy, 100 bpm |
| `musique-r6.mp3` | confident minimal beat, 95 bpm |

Durées réelles : 26,1 s à 30,8 s (r3 et r6 sous 30 s : boucler au montage).

## Voix off — ElevenLabs « Arabella » (`Z3R5wn05IrDiVCyEkUrK`, `eleven_multilingual_v2`)

Voix de bibliothèque « Arabella - Mysterious and Emotive » (déjà présente sur le compte, catégorie
`professional`). Réglages : `stability` 0,5 · `similarity_boost` 0,75 · **`speed` 0,9** (débit plus
posé que la 1re version, qui était en « Ohdji accent » à `speed` 1,0).

| Fichier | Texte | Durée |
|---|---|---|
| `voix-r4.mp3` | Samedi, sept heures. Les revendeurs sont déjà là. Ils ont quinze secondes par pièce. Eux, ils savent ce qu'elle vaut. Et toi ? | 10,29 s |
| `voix-r5.mp3` | Avant de mettre ta veste à cinq euros sur Vinted… regarde ce qu'elle vaut vraiment. Une photo, quinze secondes, et tu connais son prix de revente. — « Vinted » prononcé à l'anglaise via dictionnaire IPA `/ˈvɪntɪd/` (`OYkipzNc0OelqHThsnyR`) | 9,43 s |
| `voix-r5-alt.mp3` | Idem r5 avec « Vinted » écrit « Vinn-tid » (variante conservée pour comparaison) | 10,48 s |
| `voix-r6.mp3` | Le secret des revendeurs, c'est pas d'acheter pas cher. C'est de connaître leur prix maximum. Prix de revente, moins les frais, moins ta marge. Au-dessus, tu passes. | 12,25 s |

`voix-r5.mp3` est la version de référence (« Vinted » à l'anglaise par dictionnaire IPA, validée par
DJIII le 04/12) ; `voix-r5-alt.mp3` est la variante écrite « Vinn-tid », conservée pour comparaison.
Mesures de prononciation (F1/F2) et détail des reprises : fil Slack du 04/12.

## Coût réel (relevé au solde treg, pas à l'estimation)

Solde treg : 51,26444 $ → 47,02444 $ = **4,24 $** exactement.

- Vidéo : 10 générations réussies × 0,40 $ = **4,00 $** (0,08 $/s × 5 s ; 9 plans + 1 reprise)
- Musique : 6 × 0,04 $ = **0,24 $**
- Voix off : **193 crédits ElevenLabs** (55 + 65 + 73), hors treg
- Plafond demandé : 5,00 $ — consommé à 84,8 %

## Reprise des voix off — 04/12/2026 (voix « Arabella »)

- 5 rendus `eleven_multilingual_v2` : 55 (r4) + 64 (r5 « Vinted ») + 65 (r5-alt) + 73 (r6) + 62 (r5 refait
  avec le dictionnaire IPA) = **319 crédits**, relevés sur l'en-tête `character-cost`.
- Essai de voix « Arabella - Calm & Mature » : 55 crédits (non versionné).
- Aucune génération vidéo ni musique dans cette reprise : **0 $ treg**.
