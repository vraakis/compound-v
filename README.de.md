<div align="center">

<img src="assets/banner.svg" alt="Compound V" width="100%">

### Plugins, die mehr aus Claude herausholen.

Ein Plugin ist eine Erweiterung, die Claude etwas Neues beibringt.<br>Einmal installieren, Befehl eintippen, loslegen.

<sub>Kostenloses Hobby-Projekt, nicht von Anthropic.</sub>

[English](README.md) · **Deutsch**

<a href="#installieren"><img src="assets/button-install-de.svg" alt="Installieren" height="42"></a>&nbsp;&nbsp;<a href="plugins/grill-v/README.de.md"><img src="assets/button-grill-v-de.svg" alt="Grill V ansehen" height="42"></a>

</div>

## Die Plugins

<table>
<tr>
<td width="500" valign="top"><a href="plugins/grill-v/README.de.md"><img src="assets/icon-grill-v.svg" alt="" width="104"></a><br><br><strong><a href="plugins/grill-v/README.de.md">Grill V</a></strong><br>Fragt dich zu deiner Idee aus, bis der Plan klar ist.<br><br><code>/grill-v</code></td>
<td width="500" valign="top"><a href="plugins/team-v/README.de.md"><img src="assets/icon-team-v.svg" alt="" width="104"></a><br><br><strong><a href="plugins/team-v/README.de.md">Team V</a></strong><br>Mehrere KIs arbeiten zusammen an einer großen Aufgabe. Braucht viel mehr Kontingent.<br><br><code>/team-v</code></td>
</tr>
</table>

## So sieht das aus

<div align="center">

<img src="assets/example-de.svg" alt="Ein Gespräch mit Grill V in fünf Schritten: Idee eintippen, kurz oder gründlich wählen, Fragen beantworten, einen Einwand hören, Plan speichern. Daneben füllt sich der Plan." width="100%">

<sub>Gezeichnetes Beispiel, gekürzt auf zwei von fünf Fragen.</sub>

</div>

## Installieren

### In der Claude-App oder auf claude.ai

1. Öffne in der Seitenleiste der Claude-App **Plugins**. Steht dort **Anpassen**, klick erst darauf und dann auf **Plugins**. Im Browser geht es über [claude.ai/customize/plugins](https://claude.ai/customize/plugins).
2. Klick auf **Hinzufügen**, dann auf **Marktplatz hinzufügen**. Wirst du nach der Quelle gefragt, nimm **Aus einem Repository hinzufügen**.
3. Gib diesen Link ein und bestätige:

   ```
   https://github.com/vraakis/compound-v
   ```

4. Installiere Grill V oder Team V aus der Liste.
5. Öffne eine neue Sitzung und starte, zum Beispiel mit deiner Idee:

   ```
   /grill-v Ich will eine Einkaufsliste als App für meine Familie
   ```

Die Knöpfe können je nach Version etwas anders heißen.

### Im Terminal

Das Terminal ist das Fenster, in das man Befehle tippt. Starte dort `claude` und gib ein:

```
/plugin marketplace add vraakis/compound-v
```

Danach für Grill V:

```
/plugin install grill-v@compound-v
```

Oder für Team V:

```
/plugin install team-v@compound-v
```

### Neue Fassung holen

- **In der Claude-App:** Such auf der Seite **Plugins** beim Marktplatz Compound V nach Updates.
- **Im Terminal:** Gib `/plugin` ein, öffne **Marketplaces**, wähle `compound-v` und dann **Update marketplace**. Von selbst kommen Updates dort meist nicht.

## Gut zu wissen

| Nur Text | Sammelt nichts | Dein OK zählt |
|---|---|---|
| Keine Programme, keine versteckten Teile. | Die Plugins selbst sammeln nichts. Was du Claude schreibst, verarbeitet Anthropic. | Grill V soll nur mit deinem OK speichern, Team V erst nach deinem Ja loslegen. |

- Claude kann Fehler machen und Dateien ändern. Sichere Wichtiges vorher.
- Die Plugins sind kostenlos, ohne Gewähr und ohne Anspruch auf Hilfe. Es gilt die [MIT-Lizenz](LICENSE).
- Andere Projekte heißen auch Compound V. Dieses hier gehört zu keinem davon.

---

<sub>Das ist ein inoffizielles Projekt. Es gehört nicht zu Anthropic und nicht zu den Machern von „The Boys“.</sub>
