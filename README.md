![Stil editimi Dokumentary (Vox Style)](assets/banner-sq.jpg)

# Stil editimi Dokumentary (Vox Style)

Kthe një pyetje që të habit në një film të shkurtër ku pikturat e vjetra lëvizin. Ky është një skill pa pagesë për Claude, me emrin **Paintcut**. Ti jep pyetjen. Ai të ndihmon të bësh një film vertikal prej 30 deri në 45 sekondash për TikTok, Reels ose Shorts: njerëz të prerë nga piktura, harta, një narrator, efekte zanore dhe një fund që lidhet me fillimin.

**[Instalimi](#instalimi)** · **[Hap pas hapi](#hap-pas-hapi)** · **[Shembuj nga filma](#shembuj-nga-filma-të-vërtetë)** · **[Probleme](#nëse-diçka-nuk-funksionon)**

> [!IMPORTANT]
> **Ky skill kërkon Claude Opus 5.6.** Zgjidhe këtë model para se të fillosh. Në aplikacion e gjen te lista e modeleve, poshtë kutisë së chat-it. Në terminal shkruaj `/model`.

<table>
<tr>
<td width="33%"><img src="assets/throw.webp" alt="Një burrë nga një pikturë hedh një monedhë në Fontana di Trevi"></td>
<td width="33%"><img src="assets/numbers.webp" alt="Një mal me monedha, 22 tonë, kthehet në pesëmbëdhjetë makina të kuqe"></td>
<td width="33%"><img src="assets/glass.webp" alt="Një xham thyhet te vrima në çatinë e Panteonit, pastaj një çift nga një pikturë qëndron në shi"></td>
</tr>
<tr>
<td>Një figurë nga një pikturë e vitit 1850 hedh një monedhë.</td>
<td>Një numër i madh kthehet në diçka që e përfytyron dot.</td>
<td>Një vizatim shpjegon idenë, pastaj një pikturë tregon skenën.</td>
</tr>
</table>

Këto janë pjesë pa zë nga dy filma të përfunduar. Skill-i u shkrua sipas mënyrës si u bënë ata.

## Instalimi

Të duhet [Claude Code](https://code.claude.com/docs/en/desktop-quickstart), sepse programet e animimit punojnë në kompjuterin tënd. Claude Code kërkon një plan Claude me pagesë.

### Pa terminal

Hap aplikacionin Claude, kliko **Code**, zgjidh **Local** dhe një folder. Pastaj bëj paste këtë prompt:

```text
Më instalo këtë plugin në Claude Code, për të gjitha projektet e mia:
https://github.com/mariomara1996-creator/paintcut

Përdor këto dy komanda:
claude plugin marketplace add mariomara1996-creator/paintcut
claude plugin install paintcut@paintcut

Nëse komanda claude mungon, instalo Claude Code CLI nga burimi zyrtar.
Para çdo komande më shpjego shkurt çfarë bën.
```

Kur mbaron, hap një sesion të ri (**New session**).

### Me terminal

```bash
claude plugin marketplace add mariomara1996-creator/paintcut
claude plugin install paintcut@paintcut
```

## Hap pas hapi

![Tri faza: përgatit, bëj filmin, posto](assets/fazat.svg)

<table>
<tr>
<td width="50%" valign="top"><img src="assets/icons/hapi-1.svg" width="150" alt="Hapi 1"><br><b>1. Hap Claude Code</b><br>Zgjidh <b>Opus 5.6</b>. Për çdo film përdor një folder të ri, bosh.</td>
<td width="50%" valign="top"><img src="assets/icons/hapi-2.svg" width="150" alt="Hapi 2"><br><b>2. Instalo skill-in</b><br>Bëj paste promptin te <a href="#instalimi">Instalimi</a>, pastaj hap një sesion të ri.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/icons/hapi-3.svg" width="150" alt="Hapi 3"><br><b>3. Përgatit programet</b><br>Claude kontrollon çfarë mungon dhe duhet të kërkojë lejen tënde para se të shkarkojë.</td>
<td width="50%" valign="top"><img src="assets/icons/hapi-4.svg" width="150" alt="Hapi 4"><br><b>4. Zgjidh zërin</b><br>Për shqip, regjistro zërin tënd. Zëri vjen para animimit, sepse çdo figurë lëviz sipas fjalëve.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/icons/hapi-5.svg" width="150" alt="Hapi 5"><br><b>5. Kërko filmin</b><br>Jep një pyetje të vetme dhe kërko skenarin përpara.</td>
<td width="50%" valign="top"><img src="assets/icons/hapi-6.svg" width="150" alt="Hapi 6"><br><b>6. Lexo skenarin</b><br>Ndrysho fjalitë tani. Më vonë duhet regjistrim i ri dhe kohë të reja për skenat.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/icons/hapi-7.svg" width="150" alt="Hapi 7"><br><b>7. Shiko draftin</b><br>Thuaj me fjalë të thjeshta çfarë nuk shkon.</td>
<td width="50%" valign="top"><img src="assets/icons/hapi-8.svg" width="150" alt="Hapi 8"><br><b>8. Posto filmin</b><br>Vendos kreditet dhe, nëse zëri është AI, ndiz etiketën AI.</td>
</tr>
</table>

### Hapi 3: programet

| Programi | Çfarë bën |
| --- | --- |
| [EffectCraft](https://getartcraft.com/apps/effectcraft) | Animon dhe eksporton filmin. Pa pagesë dhe [open-source](https://github.com/storytold/effectcraft), për Windows, macOS dhe Linux |
| [FFmpeg](https://ffmpeg.org/download.html) | Bashkon zërin me efektet dhe krijon file-in final |
| [Python](https://www.python.org/downloads/) | Pret figurat dhe i bën të lëvizin |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) | Narrator AI pa pagesë, disa GB. Nuk të duhet nëse regjistron zërin tënd |

> [!WARNING]
> Për EffectCraft përdor vetëm dy linqet më sipër. Në GitHub ka kopje me emra të tjerë, që nuk janë shkarkimi zyrtar.

Pasi të lidhet EffectCraft, hap një sesion të ri në të njëjtin folder, që Claude ta shohë. Në terminal, mbyll Claude Code dhe shkruaj `claude --continue --model claude-opus-5-6`.

### Hapi 5: prompti i filmit

```text
/paintcut:paintcut
Bëj një film për këtë pyetje: pse është e pjerrët Kulla e Pizës?

Narratori në shqip. Zërin do ta regjistroj vetë.
Në fund shkruaj "Na ndiq për më shumë".
Më trego skenarin dhe burimet para se të fillosh animimin.
```

### Hapi 7: si të korrigjosh

- "Monedhat duken si spam. Përdor më pak."
- "Pjesën e mesit nuk e kuptoj. Bëje më të thjeshtë."
- "Krahu i burrit shkëputet kur hedh monedhën."
- "Bëje kuadrin e fundit njësoj si të parin."

### Hapi 8: çfarë merr

Videon MP4, projektin e EffectCraft që mund ta ndryshosh, listën e burimeve dhe një rresht me kreditet për poshtë postimit.

## Shembuj nga filma të vërtetë

Këto kuadro janë nga filma për Romën, në të njëjtin stil. Shiko si secili nis nga një gjë e çuditshme, jo nga një temë.

<table>
<tr>
<td width="33%"><img src="assets/film-trevi.jpg" alt="Monedha të mëdha bien para Fontana di Trevi"></td>
<td width="33%"><img src="assets/film-cezari.jpg" alt="Busti i Cezarit në sfond të kuq, i shënuar me një X"></td>
<td width="33%"><img src="assets/film-panteoni.jpg" alt="Vrima në çatinë e Panteonit, me vija të kuqe që tregojnë të çarat"></td>
</tr>
<tr>
<td><b>22 tonë monedha</b><br>Ndjenja: dua të kthehem atje.<br>Truku: 22 tonë bëhen rreth 15 makina.</td>
<td><b>Dhoma ku vdiq Cezari</b><br>Ndjenja: tradhti.<br>Truku: një fytyrë, një ngjyrë, një X.</td>
<td><b>I çarë, i hapur, ende në këmbë</b><br>Ndjenja: habi.<br>Truku: vijat e kuqe tregojnë pikërisht të çarat.</td>
</tr>
</table>

Si ndërtohet një film, me shembullin e Trevit:

| Pjesa | Shembulli |
| --- | --- |
| Pyetja | "A e di pse punëtorët i nxjerrin paratë nga kjo fontanë?" |
| Numri | 22 tonë monedha nga janari deri në shtator 2026 |
| Numri bëhet send | Rreth 15 makina |
| Përgjigjja, afër fundit | Paratë shkojnë te Caritas, një organizatë bamirësie |
| Loop-i | Fjalia e fundit të kthen te pyetja e parë |

## Zëri në shqip

Chatterbox nuk e ka shqipen te [gjuhët që mbështet](https://github.com/resemble-ai/chatterbox#supported-languages) dhe projekti nuk mirëmbahet më. Për një film në shqip, regjistro zërin tënd: mjafton telefoni dhe një dhomë e qetë. Zërin AI përdore për filma në anglisht, italisht ose një gjuhë tjetër të listës.

## Shkruaj një kërkesë më të mirë

| Shto këtë | Shembull |
| --- | --- |
| Një pyetje | "Pse jetojnë mace aty ku u vra Cezari?" |
| Çfarë duhet të ketë patjetër | "Të tregojë një ditë të plotë në jetën e një ushtari" |
| Zëri | "Do ta regjistroj vetë" ose "përdor zë AI në anglisht" |
| Fundi | "Përdor logon time, logo.png, dhe shkruaj Na ndiq për më shumë" |
| Madhësia | "1080 x 1350" (madhësia normale është 1080 x 1920) |

## Pa Claude Code

Skill-in mund ta shtosh edhe në aplikacionin Claude. Aty shkruan skenarin, listën e skenave dhe burimet e pikturave. Filmin e gatshëm e bën vetëm aty ku Claude mund të përdorë programet më sipër.

1. [Shkarko paintcut.zip](https://github.com/mariomara1996-creator/paintcut/raw/main/download/paintcut.zip).
2. Në Claude hap **Plugins**, pastaj **Add** dhe **Upload plugin**. Nëse sheh **Customize**, hap **Customize**, pastaj **Skills**, **+**, **Create skill**, **Upload a skill**.
3. Zgjidh Opus 5.6, hap një chat të ri dhe kërko një film.

Nëse skill-i del gri, ndiz code execution te **Settings**, në pjesën **Capabilities**.

## Nëse diçka nuk funksionon

| Problemi | Provo këtë |
| --- | --- |
| Claude bën një video të zakonshme, pa këtë stil | Fillo me `/paintcut:paintcut`, pastaj shkruaj pyetjen |
| Opus 5.6 nuk del te lista | Përditëso aplikacionin, ose shkruaj `claude update` në terminal |
| Claude nuk e gjen EffectCraft | Hap një sesion të ri. Në terminal shkruaj `/mcp` dhe kontrollo që `effectcraft` është i lidhur |
| Zëri AI nuk instalohet | Thuaji Claude të përdorë Python 3.11, ose regjistro zërin vetë |
| Do versionin e fundit | `claude plugin marketplace update paintcut`, pastaj `claude plugin update paintcut@paintcut` |

## Mirë ta dish

- Ky është versioni 1. Instalimi është testuar vetëm nga një kopje lokale dhe ende askush nuk ka bërë një film të ri me këtë paketë. Prit që të duhet të korrigjosh disa gjëra dhe [na shkruaj çfarë nuk punoi](https://github.com/mariomara1996-creator/paintcut/issues).
- Plugin-i është [një file me udhëzime](skills/paintcut/SKILL.md) që mund ta lexosh. Udhëzimet janë në anglisht, por me Claude mund të flasësh shqip. Nuk ka skripte dhe nuk dërgon të dhëna.
- Kontrollo licencën e çdo pikture, tingulli dhe zëri që përdor.
- Ky projekt nuk ka lidhje me Vox, Anthropic ose krijuesit e EffectCraft.

## Licenca dhe kreditet

Skill-in mund ta përdorësh, ta ndryshosh dhe ta shesësh pa pagesë, sipas [licencës MIT](LICENSE). Figurat te folderi `assets` nuk përfshihen në këtë licencë. Shiko [CREDITS.md](CREDITS.md).

---

Krijuar nga **SYBINA** · [@sybina.al](https://www.instagram.com/sybina.al/)
