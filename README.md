![Vox style video editing](assets/banner-sq.jpg)

# Vox style video editing

Mëso si të shkruash promptin dhe si ta montosh videon në stilin e një dokumentari: figura historike bardh e zi, pika halftone, harta, letër e grisur, shigjeta dhe e verdha vetëm për të theksuar. Skill-i për Claude quhet **Paintcut** dhe është pa pagesë. Rezultati është një video vertikale prej 30 deri në 45 sekondash.

**[Shiko filmat](#tre-filma-në-këtë-stil)** · **[Instalimi](#instalimi)** · **[Hap pas hapi](#hap-pas-hapi)** · **[Prompti](#si-ta-shkruash-promptin)** · **[Montazhi](#si-ta-montosh-videon)** · **[Probleme](#nëse-diçka-nuk-funksionon)**

> [!IMPORTANT]
> **Ky skill kërkon Claude Opus 5.6.** Zgjidhe këtë model para se të fillosh. Në aplikacion e gjen te lista e modeleve, poshtë kutisë së chat-it. Në terminal shkruaj `/model`.

<table>
<tr>
<td width="34%"><a href="films/stili-i-ri.mp4"><img src="assets/stili-i-ri.webp" alt="Skenë prove me Lincoln, hartë, halftone dhe të verdhë"></a></td>
<td width="66%" valign="top"><b>Pamja që jep prompti</b><br><br>Bardh e zi, halftone, harta dhe e verdha vetëm për theksin.<br><br>Kjo është një skenë prove 7 sekonda, pa zë, e bërë në EffectCraft. <a href="films/stili-i-ri.mp4"><b>▶ Hape të plotë</b></a></td>
</tr>
</table>

## Tre filma në këtë stil

Kliko mbi një film për ta hapur të plotë, me zë. Filmat janë në anglisht.

<table>
<tr>
<td width="33%"><a href="films/trevi.mp4"><img src="assets/trevi.webp" alt="Pjesë nga filmi për Fontana di Trevi"></a></td>
<td width="33%"><a href="films/cezari.mp4"><img src="assets/cezari.webp" alt="Pjesë nga filmi për Cezarin"></a></td>
<td width="33%"><a href="films/panteoni.mp4"><img src="assets/panteoni.webp" alt="Pjesë nga filmi për Panteonin"></a></td>
</tr>
<tr>
<td align="center"><a href="films/trevi.mp4"><b>▶ Trevi</b></a> · 31 sek</td>
<td align="center"><a href="films/cezari.mp4"><b>▶ Cezari</b></a> · 35 sek</td>
<td align="center"><a href="films/panteoni.mp4"><b>▶ Panteoni</b></a> · 35 sek</td>
</tr>
</table>

Filmat u bënë para këtij skill-i dhe kanë ngjyra të ngrohta. Montazhi është i njëjtë. Prompti më poshtë jep pamjen e re: bardh e zi me të verdhë.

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

Regjistrim ekrani: dy komandat që Claude bën për ty. [Hape si video](films/hapat/1-instalimi.mp4).

[![Instalimi i skill-it në ekran](assets/1-instalimi.webp)](films/hapat/1-instalimi.mp4)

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
<td width="50%" valign="top"><img src="assets/icons/hapi-5.svg" width="150" alt="Hapi 5"><br><b>5. Kërko filmin</b><br>Plotëso <a href="#si-ta-shkruash-promptin">promptin</a> dhe kërko skenarin përpara.</td>
<td width="50%" valign="top"><img src="assets/icons/hapi-6.svg" width="150" alt="Hapi 6"><br><b>6. Lexo skenarin</b><br>Ndrysho fjalitë tani. Më vonë duhet regjistrim i ri dhe kohë të reja për skenat.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/icons/hapi-7.svg" width="150" alt="Hapi 7"><br><b>7. Shiko draftin</b><br><a href="#si-ta-montosh-videon">Korrigjo montazhin</a>, skenë pas skene.</td>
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

### Hapi 6: çfarë bën Claude

Claude e ndan pamjen në shtresa. Kur kamera lëviz, shtresat afër lëvizin më shumë se ato larg. [Hape si video](films/hapat/3-shtresat.mp4).

[![Shtresat e një skene në EffectCraft](assets/3-shtresat.webp)](films/hapat/3-shtresat.mp4)

### Hapi 8: çfarë merr

Videon MP4, projektin e EffectCraft që mund ta ndryshosh, listën e burimeve dhe një rresht me kreditet për poshtë postimit. Eksporti këtu është përshpejtuar 16 herë. [Hape si video](films/hapat/5-eksporti.mp4).

[![Eksporti në MP4](assets/5-eksporti.webp)](films/hapat/5-eksporti.mp4)

## Si ta shkruash promptin

Kopjo këtë prompt dhe ndrysho vetëm pjesët në kllapa. Çdo rresht kontrollon një pjesë të videos.

[![Prompti në Claude Code](assets/2-prompti.webp)](films/hapat/2-prompti.mp4)

```text
/paintcut:paintcut
Bëj një video për: [tema jote]

ZËRI: shqip, do ta regjistroj vetë.
NGJYRAT: vetëm bardh e zi. E verdha #FFD60A vetëm për të theksuar.
FIGURAT: foto dhe piktura të vërteta historike, të prera si letër,
bardh e zi, me pika halftone dhe një buzë të bardhë.
SFONDI: harta të vërteta, letër e grisur dhe teksturë letre.
SHENJAT: shigjeta, rrathë dhe vija si me marker, një në një kohë.
KAMERA: lëviz ngadalë në çdo skenë, me shtresa afër dhe larg.
SHKRIMET: titull i trashë, një etiketë për skenë, titra të shkurtra.
TINGULLI: pa muzikë, një efekt për çdo lëvizje të rëndësishme.
MADHËSIA: 1080 x 1920, 30 deri në 45 sekonda.
FUNDI: shkruaj "[teksti yt]". Kuadri i fundit lidhet me të parin.

Më trego skenarin, listën e skenave dhe burimet para animimit.
```

| Pjesa | Çfarë kontrollon | Mund ta ndryshosh kështu |
| --- | --- | --- |
| Zëri | Kush flet dhe në çfarë gjuhe | "Përdor zë AI në anglisht" |
| Ngjyrat | Paleta dhe theksi | "Përdor të kuqe në vend të së verdhës" |
| Figurat | Fotot, prerja, halftone | "Pikat e halftone më të mëdha" |
| Sfondi | Hartat, letra, tekstura | "Hartë e errët, me rrugë të bardha" |
| Shenjat | Shigjetat, rrathët, vijat | "Vetëm shigjeta, pa rrathë" |
| Kamera | Lëvizja dhe thellësia | "Nis nga larg dhe afrohu te detaji" |
| Shkrimet | Titulli, etiketat dhe titrat | "Pa titra, vetëm etiketa" |
| Tingulli | Efektet dhe muzika | "Shto muzikë të ulët nga file-i im" |
| Madhësia | Formati dhe zgjatja | "1080 x 1350" |
| Fundi | Logoja, teksti, loop-i | "Përdor logo.png te folderi" |

Rreshti i fundit është më i rëndësishmi: fjalët ndryshohen lehtë në skenar, por me vështirësi pas animimit.

## Si ta montosh videon

Shiko draftin në telefon dhe korrigjo një skenë në një kohë. Formula: **numri i skenës + çfarë sheh + çfarë do.**

E njëjta skenë para dhe pas një korrigjimi. [Hape si video](films/hapat/4-korrigjimi.mp4).

[![Skena para dhe pas korrigjimit](assets/4-korrigjimi.webp)](films/hapat/4-korrigjimi.mp4)

| Pjesa e montazhit | Çfarë i shkruan Claude |
| --- | --- |
| Kamera | "Në skenën 3 afroje kamerën ngadalë te fytyra." |
| Thellësia | "Në skenën 2 largoje sfondin dhe afroje figurën." |
| Prerja | "Buza e figurës është e grisur. Pastroje dhe lër një vijë të hollë letre." |
| Lëvizja | "Krahu shkëputet kur ngrihet. Rregulloje te supi." |
| Etiketat | "Etiketa të dalë pikërisht kur thuhet fjala." |
| Halftone | "Pikat e mbulojnë fytyrën. Bëji më të vogla te sytë." |
| Theksi | "Ka shumë të verdhë. Lëre vetëm te fjala kryesore." |
| Shenjat | "Vizato një shigjetë të verdhë te detaji, vetëm një herë." |
| Harta | "Afroje hartën te qyteti dhe vizato rrugën me pika." |
| Kalimet | "Përdor letrën e grisur vetëm kur ndryshon pjesa." |
| Ritmi | "Skena 4 zgjat shumë. Shkurtoje në 2 sekonda." |
| Tingulli | "Ule efektin, që zëri të dëgjohet qartë." |
| Loop-i | "Bëje kuadrin e fundit njësoj si të parin." |

## Zëri në shqip

Chatterbox nuk e ka shqipen te [gjuhët që mbështet](https://github.com/resemble-ai/chatterbox#supported-languages) dhe projekti nuk mirëmbahet më. Për një film në shqip, regjistro zërin tënd: mjafton telefoni dhe një dhomë e qetë. Zërin AI përdore për filma në anglisht, italisht ose një gjuhë tjetër të listës.

## Pa Claude Code

Skill-in mund ta shtosh edhe në aplikacionin Claude. Aty shkruan skenarin, listën e skenave dhe burimet e pikturave. Filmin e gatshëm e bën vetëm aty ku Claude mund të përdorë programet më sipër.

1. [Shkarko paintcut.zip](https://github.com/mariomara1996-creator/paintcut/raw/main/download/paintcut.zip).
2. Në Claude hap **Plugins**, pastaj **Add** dhe **Upload plugin**. Nëse sheh **Customize**, hap **Customize**, pastaj **Skills**, **+**, **Create skill**, **Upload a skill**.
3. Zgjidh Opus 5.6, hap një chat të ri dhe bëj paste promptin.

Nëse skill-i del gri, ndiz code execution te **Settings**, në pjesën **Capabilities**.

## Nëse diçka nuk funksionon

| Problemi | Provo këtë |
| --- | --- |
| Claude bën një video të zakonshme, pa këtë stil | Fillo me `/paintcut:paintcut`, pastaj shkruaj promptin |
| Opus 5.6 nuk del te lista | Përditëso aplikacionin, ose shkruaj `claude update` në terminal |
| Claude nuk e gjen EffectCraft | Hap një sesion të ri. Në terminal shkruaj `/mcp` dhe kontrollo që `effectcraft` është i lidhur |
| Zëri AI nuk instalohet | Thuaji Claude të përdorë Python 3.11, ose regjistro zërin vetë |
| Do versionin e fundit | `claude plugin marketplace update paintcut`, pastaj `claude plugin update paintcut@paintcut` |

## Mirë ta dish

- Ky është versioni 1. Instalimi nga GitHub është provuar vetëm në një kompjuter Linux dhe ende askush nuk ka bërë një film të plotë me këtë paketë. Prit që të duhet të korrigjosh disa gjëra dhe [na shkruaj çfarë nuk punoi](https://github.com/mariomara1996-creator/paintcut/issues).
- Plugin-i është [një file me udhëzime](skills/paintcut/SKILL.md) që mund ta lexosh. Udhëzimet janë në anglisht, por me Claude mund të flasësh shqip. Nuk ka skripte dhe nuk dërgon të dhëna.
- Kontrollo licencën e çdo pikture, tingulli dhe zëri që përdor.
- Ky projekt nuk ka lidhje me Vox, Anthropic ose krijuesit e EffectCraft.

## Licenca dhe kreditet

Skill-in mund ta përdorësh, ta ndryshosh dhe ta shesësh pa pagesë, sipas [licencës MIT](LICENSE). Figurat te folderi `assets` nuk përfshihen në këtë licencë. Shiko [CREDITS.md](CREDITS.md).

---

Krijuar nga **SYBINA** · [@sybina.al](https://www.instagram.com/sybina.al/)
