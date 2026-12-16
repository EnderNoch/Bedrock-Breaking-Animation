# Bedrock Breaking Animation

A resource pack for Minecraft Java Edition 26.4 that draws the cracks on a block you are breaking
the way Bedrock Edition does: dark, solid cracks that cut into the block, instead of Java's softer
cracks that also lighten parts of the block.

*[Po polsku niżej.](#user-content-po-polsku)*

<p><img src="icon.png" width="128" alt="Bedrock Breaking Animation icon"></p>

![Breaking stages 2, 5 and 8 on stone, dirt, sand and oak planks: vanilla Java on the left, this pack on the right](images/comparison.png)

*Left: vanilla Java. Right: with this pack, the same as Bedrock. Stages 2, 5 and 8 on stone, dirt,
sand and oak planks, worked out from the game's blending, pixel for pixel.*

## Install

1. Get the pack from [Modrinth](https://modrinth.com/resourcepack/bedrock-breaking-animation): in
   the Modrinth App search for **Bedrock Breaking Animation** and click **Install**, or download
   the `.zip` from Modrinth or [Releases](https://github.com/EnderNoch/Bedrock-Breaking-Animation/releases/latest)
   and put it, still zipped, in the profile's `resourcepacks` folder.
2. In the game: **Options → Resource Packs**, move **Bedrock Breaking Animation** to the
   right-hand list and click **Done**.

## Good to know

- **The crack pictures are the same in both editions.** Bedrock and Java ship identical
  `destroy_stage` textures (the Minecraft Wiki files are named "JE2 BE2", and they match the 26.4
  client byte for byte). What differs is the blending: Java multiplies the block by twice the
  crack's grey, so the light parts of a crack brighten the block, while Bedrock multiplies by the
  grey once, so every part of a crack darkens it. Mojang tracks this as
  [MCPE-46176](https://bugs.mojang.com/browse/MCPE/issues/MCPE-46176).
- **The pack halves the greys.** Java's doubling then lands on Bedrock's result: dark crack pixels
  keep 24% of the block's colour and light ones 61%, the same as Bedrock to within half a percent.
- **Improved Transparency is covered too.** With that option on, the game draws a second set of
  cracks (`destroy_oit_stage`) with ordinary transparency; the pack replaces those with black
  cracks at the matching opacity, so both settings look the same.
- **The animation itself is unchanged.** Ten stages, the same crack shapes and timing; only the
  shading changes.
- **Other packs that change the cracks** win only if they sit above this one in the list.

## Building

```
python3 tools/make_textures.py path/to/26.4.jar
./publish.sh build
```

The first line makes the textures, the icon and the comparison picture from the vanilla client
jar. The zip ends up in `dist/`. `./publish.sh` without `build` also uploads it to Modrinth as the
version in `VERSION` (set `CHANGELOG="what changed"` first); the token is read from
`MODRINTH_TOKEN`, or else from `~/.config/modrinth/token`.

## License

The scripts, pack configuration and README images are MIT licensed, see [LICENSE](LICENSE). The
crack textures are made from Minecraft's own textures, which belong to Mojang.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

---

## Po polsku

*[In English above.](#user-content-bedrock-breaking-animation)*

Paczka zasobów do Minecraft Java Edition 26.4, która rysuje pęknięcia na niszczonym bloku tak jak
Bedrock Edition: ciemne, wyraźne rysy wcięte w blok zamiast łagodniejszych pęknięć z Javy, które
przy okazji rozjaśniają część bloku.

<p><img src="icon.png" width="128" alt="Ikona Bedrock Breaking Animation"></p>

![Etapy niszczenia 2, 5 i 8 na kamieniu, ziemi, piasku i dębowych deskach: po lewej zwykła Java, po prawej ta paczka](images/comparison.png)

*Po lewej zwykła Java. Po prawej z tą paczką, tak samo jak w Bedrocku. Etapy 2, 5 i 8 na kamieniu,
ziemi, piasku i dębowych deskach, wyliczone z mieszania kolorów w grze co do piksela.*

### Instalacja

1. Pobierz paczkę z [Modrinth](https://modrinth.com/resourcepack/bedrock-breaking-animation): w
   Modrinth App wyszukaj **Bedrock Breaking Animation** i kliknij **Install** albo pobierz plik
   `.zip` z Modrinth lub z [Releases](https://github.com/EnderNoch/Bedrock-Breaking-Animation/releases/latest)
   i wrzuć go, bez rozpakowywania, do folderu `resourcepacks` profilu.
2. W grze: **Opcje → Paczki zasobów**, przenieś **Bedrock Breaking Animation** na prawą listę i
   kliknij **Gotowe**.

### Dobrze wiedzieć

- **Obrazki pęknięć są w obu edycjach takie same.** Bedrock i Java mają identyczne tekstury
  `destroy_stage` (pliki na Minecraft Wiki nazywają się „JE2 BE2” i zgadzają się z klientem 26.4
  bajt w bajt). Różni się mieszanie: Java mnoży blok przez podwojoną szarość pęknięcia, więc jasne
  części pęknięcia rozjaśniają blok, a Bedrock mnoży przez szarość raz, więc każda część pęknięcia
  go przyciemnia. Mojang ma to zgłoszone jako
  [MCPE-46176](https://bugs.mojang.com/browse/MCPE/issues/MCPE-46176).
- **Paczka zmniejsza szarości o połowę.** Podwojenie w Javie daje wtedy wynik z Bedrocka: ciemne
  piksele pęknięcia zostawiają 24% koloru bloku, a jasne 61%, tak samo jak w Bedrocku z
  dokładnością do pół procenta.
- **Opcja Ulepszona przejrzystość też jest obsłużona.** Gdy jest włączona, gra rysuje drugi zestaw
  pęknięć (`destroy_oit_stage`) ze zwykłą przezroczystością; paczka podmienia go na czarne
  pęknięcia o pasującej nieprzezroczystości, więc przy obu ustawieniach wygląda to tak samo.
- **Sama animacja się nie zmienia.** Dziesięć etapów, te same kształty pęknięć i to samo tempo;
  zmienia się tylko cieniowanie.
- **Inne paczki, które zmieniają pęknięcia**, wygrywają tylko wtedy, gdy są nad tą paczką na liście.

### Budowanie

```
python3 tools/make_textures.py ścieżka/do/26.4.jar
./publish.sh build
```

Pierwsza linia robi tekstury, ikonę i obrazek porównania z pliku jar klienta vanilli. Plik zip
ląduje w `dist/`. `./publish.sh` bez `build` wysyła go też na Modrinth jako wersję z pliku
`VERSION` (najpierw ustaw `CHANGELOG="co się zmieniło"`); token jest czytany z `MODRINTH_TOKEN`, a
jeśli go nie ma, z `~/.config/modrinth/token`.

### Licencja

Skrypty, konfiguracja paczki i obrazki w README są na licencji MIT, zobacz [LICENSE](LICENSE).
Tekstury pęknięć powstały z tekstur samego Minecrafta, które należą do Mojang.

To nie jest oficjalny produkt Minecraft. Nie jest zatwierdzony przez Mojang ani Microsoft ani z
nimi powiązany.
