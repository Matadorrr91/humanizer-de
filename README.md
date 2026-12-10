<div align="center">

# ✍️ Humanizer DE

**Claude-Skill, der deutschen Texten den KI-Klang austreibt, ohne den Inhalt anzufassen.**

![Version](https://img.shields.io/badge/version-1.1.0-2b4c6f)
![Sprache](https://img.shields.io/badge/Sprache-Deutsch-41719c)
![Muster](https://img.shields.io/badge/Muster-25-41719c)
![Claude Skill](https://img.shields.io/badge/Claude-Skill-d97757)
![Lizenz](https://img.shields.io/badge/Lizenz-MIT-green)

</div>

---

## Vorher / Nachher

| 🤖 Vorher | 🧑 Nachher |
|---|---|
| In der heutigen schnelllebigen Welt spielt ein ganzheitlicher Ansatz eine entscheidende Rolle, um vielschichtige Herausforderungen nahtlos zu meistern. | Wer mehrere Probleme gleichzeitig lösen muss, sollte sie nicht einzeln behandeln. |
| Das ist nicht nur ein Update, sondern ein echter Neuanfang. Es geht nicht um Geschwindigkeit, sondern um Verlässlichkeit. | Das Update macht die Software vor allem verlässlicher. |
| Dann kam AlphaEvolve. Ohne Vorliebe für Symmetrie. Ohne ästhetische Vorprägung. Die alten Regeln waren Geschichte. | AlphaEvolve hatte keine Vorliebe für Symmetrie oder menschlich wirkende Entwürfe, deshalb galten die alten Regeln nicht mehr. |
| Lohnt sich der Preis? Ehrlich gesagt? Das hängt davon ab, wie oft du es nutzt. | Ob sich der Preis lohnt, hängt davon ab, wie oft du es nutzt. |

Alle Beispiele stammen aus [`SKILL.md`](SKILL.md), dort steht zu jedem der 25 Muster mindestens ein Paar.

## So arbeitet der Skill

```mermaid
flowchart LR
    A[📄 Text rein] --> B[🔍 Muster markieren<br/>stärkste zuerst]
    B --> C[✏️ Entwurf<br/>Fakten behalten]
    C --> D{🧪 Prüfen<br/>Fakt verloren?<br/>Muster übrig?}
    D -- ja --> C
    D -- nein --> E[✅ Endfassung]
```

1. **Markieren:** Den ganzen Text lesen, jedes Muster notieren, auch auf Absatzebene.
2. **Entwurf:** Umschreiben, ohne dass ein Name, eine Zahl, ein Datum oder ein Zitat verloren geht.
3. **Prüfen:** Laut lesen und gezielt nach den Mustern suchen, die Umschreibungen gern überleben (Kontraste, Abschlusssätze, Dreierlisten, Gedankenstriche, Fettdruck).
4. **Endfassung:** Jeden Punkt direkt sagen, Satzlängen variieren.

Gibst du eine eigene Schreibprobe mit, übernimmt der Skill deren Satzlänge, Wortwahl und Zeichensetzung.

## Die 25 Muster auf einen Blick

| Gruppe | Muster | Typisches Beispiel |
|---|---|---|
| 🎭 **A. Inszenieren statt sagen** | §1 bis §5 | „nicht nur … sondern auch“, „Das macht den Unterschied.“, „Tauchen wir ein“ |
| 🥁 **B. Rhythmus nach Schema** | §6 bis §10 | Dreierlisten, gleiche Satzanfänge, Gedankenstriche überall |
| 🎈 **C. Aufblähung** | §11 bis §17 | „maßgeblich“, „vielschichtig“, „Meilenstein“, Werbesprache, geborgte Autorität |
| 🖍️ **D. Formatierung nach Schema** | §18 bis §20 | Fett als Deko, Title Case, "falsche" Anführungszeichen |
| 💬 **E. Chat-Reste** | §21 bis §24 | „Gute Frage!“, „Ich hoffe, das hilft“, „Dieser Abschnitt erklärt …“ |
| 🎯 **F. Falscher Leser** | §25 | Hintergrund erklären, den das Gegenüber längst kennt |

§1 bis §5 reichen schon bei einem Treffer für eine Änderung. Schwächere Muster zählen erst, wenn mehrere zusammenkommen.

### Speziell fürs Deutsche

- Nomen groß, Überschriften in Satzschreibung statt englischem Title Case
- Anführungszeichen „…“ oder »…«, keine Gedankenstriche
- Komposita wie „Ende-zu-Ende-Verschlüsselung“ bleiben ganz
- Konjunktiv I und höfliches Sie sind kein KI-Muster
- Modische Anglizismen („Learnings“, „Deep Dive“) werden durch das deutsche Wort ersetzt
- Amtsdeutsch darf förmlich bleiben, dort fliegen nur Chat-Reste und Füllwörter raus

### Was bleibt, wie es ist

Chatnachrichten mit „lg“ und Kleinschreibung, echte Wut („widerlich“ bleibt „widerlich“), Zitate, Eigennamen und alles, was vor dem 30. November 2022 geschrieben wurde. Findet der Skill kein Muster, gibt er den Text unverändert zurück.

## Installation

```bash
git clone https://github.com/Matadorrr91/humanizer-de.git ~/.claude/skills/humanizer-de
```

Unter Windows landet der Ordner in `%USERPROFILE%\.claude\skills\humanizer-de`. Danach Claude Code neu starten.

## Benutzung

| Du schreibst | Du bekommst |
|---|---|
| `/humanizer-de` + eingefügter Text | erste Umschreibung, Liste der übrig gebliebenen Muster, Endfassung |
| `/humanizer-de bericht.md` | die Datei wird direkt überarbeitet, Code, Pfade und Links bleiben unberührt |
| „Klingt das nach KI?“ | Prüfung mit Begründung |

Der Skill soll Texte lesbarer machen. Er ist kein Werkzeug, um KI-Detektoren auszutricksen.

## Herkunft

Deutsche Bearbeitung von [blader/humanizer](https://github.com/blader/humanizer) v4.0.0, das auf Wikipedias [„Signs of AI writing“](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) beruht. Die deutschen Wortlisten sind eigene Zusammenstellung und nicht an deutschem Korpusmaterial belegt.

Lizenz: [MIT](LICENSE)
