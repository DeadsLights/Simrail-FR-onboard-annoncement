# Bonjour joueur de Simrail!

J'ai crée cette bibliothèque d'audio en `.wav` d'annonces des gares générées en TTS par **Simone Hérault**, la voix iconique de la SNCF. 

> Il y a actuellement **`76`** fichiers audio, d'autre seront ajoutés dans le futur.

> [!IMPORTANT]
> ***Ceci n'est ni affilié ni endorsé par la SNCF et/ou SIMRAIL S.A.***

Pour plus d'informations, veuillez contacter @`DeadsLights` aka moi même.

## Pourquoi est ce que j'ai fais ça ?
Je me suis dit que ce serait sympathique d'avoir un système globalement pareil que le [SRP](https://simrailpassenger.fr/index.html) mais avec la belle voix de Simone!
Néanmoins, je me suis vite rendu compte que mes capacités en informatique sont très limités et j'ai donc abandonné le projet rapidement.
Mais mais mais, je n'allais pas laisser cet amas de son à moité rater pourrir dans ma corbeille, alors je les ai mis à disposition!

> *Servez-vous, c'est gratuit, mais si vous les utilisez à but commercial, ce serait super de me le dire ❤️*


<details><summary><strong>Contribution</strong></summary>
<p>
<li> Si vous souhaitez contribuer, faites une <strong>PR (Pull Request)</strong> en y ajoutant les gares qui manques ou des sons modifiés etc... Détaillez ce que vous avez fait, comment... En bref, faites preuve de bon sens.</li>
</p>
</details> 


| GARE | QUALITÉ SON |
| :---- | :---- |
|Baby|❌**Coupé trop tôt**|
|Bedon|✅Correct|
|Bedzin|✅Correct|
|Biala-Rawska|✅Correct|
|Brynow|✅Correct|
|Chelm|✅Correct|
|Dabrowa-gornicza-zabkowice|✅Correct|
|Dabrowa-gornicza|✅Correct|
|Dabrowice-skierniewickie|✅Correct|
|Deblin|✅Correct|
|Gajewniki|✅Correct|
|Galkowek|✅Correct|
|Gora-wlodowska|✅Correct|
|Grodzkisk-mazowiecki|✅Correct|
|Idzikovice|✅Correct|
|Jaktorox|✅Correct|
|Justinow|✅Correct|
|Katowice-janow|✅Correct|
|Katowice-zawodzie|✅Correct|
|Katowice-muchioviec|✅Correct|
|Knapowka|❌**Coupé trop tôt**|
|Koluszki|✅Correct|
|Korytow|✅Correct|
|Krosnowa|✅Correct|
|Lask|✅Correct|
|Lazy-la|✅Correct|
|Lazy-lc|✅Correct|
|Lazy|✅Correct|
|Lipce-reymontowskie|✅Correct|
|Lublin-glowny|✅Correct|
|Lodz-anrezejov|✅Correct|
|Lozd-dabrowa|❌**Coupé trop tôt**|
|Lodz-fabryczna|❌**Coupé trop tôt**|
|Lodz-kaliska|❌**Coupé trop tôt**|
|Lodz-lublinek|✅Correct|
|Lodz-marsyn|✅Correct|
|Lodz-niciarniana|✅Correct|
|Lodz-widzew|✅Correct|
|Lodz-zabieniec|✅Correct|
|Makow|✅Correct|
|Myslovice|❌**Coupé trop tôt**|
|Naleczow|✅Correct|
|Olszamovice|✅Correct|
|Opoczno-poludnie|✅Correct|
|Pabianice|✅Correct|
|Pilichowice|✅Correct|
|Plycwa|✅Correct|
|Pruszkow|✅Correct|
|Prylek-duzy|❌**Coupé trop tôt**|
|Psary|✅Correct|
|Pulawy|✅Correct|
|Rojowiec|✅Correct|
|Retkinia|❌**Coupé trop tard avant**|
|Rogow|✅Correct|
|Rokiciny|✅Correct|
|Sieradz|❌**Coupé trop tard avant**|
|Skierniewice-rawka|❌**Coupé trop tôt**|
|Skierniewice|❌**Coupé trop tard avant**|
|Slotwiny|✅Correct|
|Sosnowiec-glowny|✅Correct|
|Staszic|✅Correct|
|Strazlki|✅Correct|
|Swidnik|✅Correct|
|Szegili|✅Correct|
|Wagry|✅Correct|
|Warszawa-centralna|✅Correct|
|Warszawa-wlochy|✅Correct|
|Warszawa-wschodnia|✅Correct|
|Warszawa-zachodnia|✅Correct|
|Wloszczowa-polnoc|✅Correct|
|Zakowice-poludniowe|✅Correct|
|Zawercie|✅Correct|
|Zdunska-wola|❌**Coupé trop tôt**|
|Zgierz|✅Correct|

> [!TIP]
> Pour changer des fichier mp3 en wav, utilisez ce scripte python où vous voulez ^^
```python
> # importez les modules requis
from os import path
from pydub import AudioSegment

# assignez le fichier
input_file = "hello.mp3"
output_file = "result.wav"

# convertissez un mp3 en wav
sound = AudioSegment.from_mp3(input_file)
sound.export(output_file, format="wav")
```


> [!NOTE]
> Je ferais une release quand tout les sons seront parfait. (Ou pas 😉)
