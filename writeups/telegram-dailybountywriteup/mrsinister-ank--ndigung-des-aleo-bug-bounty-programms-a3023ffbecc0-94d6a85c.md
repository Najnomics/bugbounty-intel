# Ankündigung des Aleo Bug Bounty-Programms

- **Source URL:** https://medium.com/@mrsinister/ank%C3%BCndigung-des-aleo-bug-bounty-programms-a3023ffbecc0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20231012150655/https://medium.com/@mrsinister/ank%C3%BCndigung-des-aleo-bug-bounty-programms-a3023ffbecc0
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3461 (id 3461)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Ankündigung des Aleo Bug Bounty-Programms

--

# Update vom Juli 2023

Vor etwas mehr als einem Monat haben wir unsere Absicht angekündigt, in Zusammenarbeit mit HackerOne und Bugcrowd ein Bug Bounty-Programm zu starten. Zum Zeitpunkt dieser Ankündigung hatten wir nur die Möglichkeit, Berichte über HackerOne über ein privates Einreichungsformular einzureichen. Aleo freut sich nun bekannt zu geben, dass unser Bug Bounty-Programm vollständig auf beiden Plattformen verfügbar ist. Ethische Hacker können unsere Programmseiten auf anzeigen [Bugcrowd](https://bugcrowd.com/aleo-mbb-og) und [HackerOne](https://hackerone.com/aleo?type=team).

Alle Details des Programms bleiben dieselben wie zuvor, die auf den Programmseiten auf den jeweiligen Plattformen oder unten in diesem Blogbeitrag angezeigt werden können. Einige wichtige Punkte sind:

- Der Programmumfang konzentriert sich derzeit nur auf Aleos [snarkOS](https://github.com/AleoHQ/snarkOS) und [snarkVM](https://github.com/AleoHQ/snarkVM) Repositorys.
- Kopfgelder werden basierend auf dem Schweregrad des Fehlers bezahlt. [HackerOne Common Vulnerability Scoring System ( CVSS )](https://docs.hackerone.com/organizations/severity.html) und [BugCrowd Vulnerability Rating Taxonomie](https://bugcrowd.com/vulnerability-rating-taxonomy), wird jeweils als Basis verwendet, um den Schweregrad eines Fehlers zu bestimmen. In einigen Fällen kann der Schweregrad jedoch von diesen Bewertungssystemen abweichen.
- Aleo muss konform bleiben [OFAC-Programme](https://ofac.treasury.gov/sanctions-programs-and-country-information), und kann daher keine Kopfgelder an Einwohner in von OFAC sanktionierten Ländern auszahlen.

Auch hier ist Aleo sehr stolz darauf, mit Bugcrowd und HackerOne, zwei führenden Unternehmen im Bereich ethisches Hacken, für unser erstes Bug-Bounty-Programm zusammenzuarbeiten. Wir freuen uns darauf zu sehen, welche Beiträge die Gemeinden Bugcrowd, HackerOne und Aleo zum Aufbau eines sichereren Aleo-Ökosystems leisten.

— — —

Aleo setzt sich für eine Sicherheits-Mindheit ein. Aus diesem Grund freuen wir uns, das Aleo Bug Bounty-Programm zu starten, mit dem Sicherheitsforscher und White-Hat-Hacker belohnt werden sollen, mit denen wir Schwachstellen im Aleo-Kernprotokoll identifizieren und melden können. In Zusammenarbeit mit unseren Partnern bei HackerOne und Bugcrowd möchten wir qualifizierte Entwickler weltweit dazu anregen, das Aleo-Netzwerk zu stärken. Wir haben einen anfänglichen Belohnungspool von $ 500.000 USD für diejenigen, die sich der Herausforderung stellen möchten!

Für dieses erste Bug-Bounty-Programm konzentrieren wir uns auf Fehler im Zusammenhang mit unserem Kernprotokoll, insbesondere dem [snarkOS](https://github.com/AleoHQ/snarkOS/) und [snarkVM](https://github.com/AleoHQ/snarkVM/) GitHub-Repositorys. Da sich Aleo derzeit in Testnet befindet, möchten wir schwerwiegende Schwachstellen identifizieren und beheben, die das Aleo-Netzwerk erheblich beeinträchtigen würden. Durch die Lösung dieser Probleme vor dem Mainnet werden wir proaktiv die höchsten Sicherheitsstandards einhalten. Im Laufe der Zeit wird sich der Umfang dieses Programms erweitern, um allgemeiner zu werden und die fortlaufende Sicherheit und Verbesserung des Aleo-Ökosystems zu gewährleisten.

Wir fordern Sicherheitsforscher und White-Hat-Hacker auf, sich unserer Mission anzuschließen, das Aleo-Ökosystem im Vorgriff auf den Start des Mainnet zu sichern. Durch die Teilnahme am Aleo Bug Bounty-Programm können Sie einen bedeutenden Einfluss auf die allgemeine Sicherheit der Plattform haben und gleichzeitig Anerkennung finden und für Ihre wertvollen Beiträge belohnt werden.

# Übersicht

Dieses Bug-Bounty-Programm wurde sowohl auf HackerOne gestartet und wir arbeiten daran, bald auf Bugcrowd zu starten. Wir arbeiten mit diesen Plattformen zusammen, um den Talentpool von Sicherheitsforschern und White-Hat-Hackern zu erweitern, die möglicherweise an diesem Programm teilnehmen möchten. Konzentration auf Schwachstellen innerhalb der [snarkOS](https://github.com/AleoHQ/snarkOS/) und [snarkVM](https://github.com/AleoHQ/snarkVM/) GitHub-Repositorys können Teilnehmer derzeit Fehlerberichte über unsere Bug-Bounty-Programmseite einreichen [HackerOne;](https://hackerone.com/aleo?type=team) Die Option, einen Bericht über Bugcrowd einzureichen, wird bald verfügbar sein! Für dieses Programm haben wir einen anfänglichen Prämienpool von insgesamt $ 500.000 USD. Der Geldbetrag, den Sie pro eingereichtem Fehlerbericht erhalten können, hängt vom Schweregrad der identifizierten Sicherheitsanfälligkeit und ihren Auswirkungen auf das Aleo-Kernprotokoll ab.

# Programmbeschreibung

Das Aleo Bug Bounty-Programm soll die Entdeckung und Meldung von Schwachstellen im Folgenden fördern [AleoHQ](https://github.com/AleoHQ) NUR GitHub-Repositorys:

Die eingereichten Fehlerberichte gelten als im Umfang, wenn sie eine Sicherheitsanfälligkeit verursachen, die sich auf eines dieser beiden Repos auswirkt. Im Allgemeinen ist unser Programmumfang ziemlich groß. Teilnehmer, die einen akzeptierten Fehlerbericht einreichen, erhalten eine USD-Belohnung entsprechend dem Schweregrad des Problems, wie durch definiert [HackerOne Common Vulnerability Scoring System ( CVSS )](https://docs.hackerone.com/organizations/severity.html). Bitte beachten Sie, dass in einigen Fällen die Priorisierung / Bewertung von diesem Bewertungssystem abweichen kann. Auf der Programmseite skizzieren wir spezifische Beispiele für einen kritischen Fehler bei hohen, mittleren oder geringen Schweregrad. Weitere Informationen finden Sie in der [HackerOne](https://hackerone.com/aleo?type=team) Einreichungsseite.

Unten finden Sie eine Tabelle mit den verschiedenen Schweregraden dieses Programms sowie den zugehörigen Belohnungsbereichen. Das Aleo-Kernteam behält sich das Recht vor, unabhängig von der Schwere des Fehlers einen zusätzlichen Bonus für außergewöhnliche Berichte zu gewähren.

Es ist auch möglich, dass außerordentlich schwerwiegende Probleme oder solche mit unverhältnismäßiger Wirkung über $ 25.000 belohnt werden. Der Betrag, der in diesem Fall vergeben werden kann, ist unbegrenzt. Es liegt im Ermessen des Aleo-Kernteams, den Betrag zu bestimmen.


# So nehmen Sie teil

**Gehen Sie folgendermaßen vor, um am Aleo Bug Bounty-Programm teilzunehmen:**

1. Identifizieren Sie eine Sicherheitsanfälligkeit, die sich auf die [snarkOS](https://github.com/AleoHQ/snarkOS/) und / oder [snarkVM](https://github.com/AleoHQ/snarkVM/) GitHub-Repositorys.
2. Senden Sie einen Fehlerbericht auf Aleos Programmseite über[HackerOne.](https://hackerone.com/aleo?type=team)ein. Sie müssen ein Konto erstellen und deren Regeln und Richtlinien befolgen.b.Die Einreichungsseite enthält Informationen darüber, was zum Einreichen eines gültigen Fehlerberichts erforderlich ist. Bitte befolgen Sie diese Anweisungen.
3. Warten Sie auf die Überprüfung durch unser Triage-Team. Wir werden Sie so schnell wie möglich über unsere Bewertung informieren. Abhängig von der Komplexität des Fehlerberichts kann dies einige Zeit dauern.
4. Wenn ein Fehlerbericht als gültig akzeptiert wird, werden Sie über den Prämienbetrag informiert und anhand der Bankdaten bezahlt, die Sie bei der Anmeldung bei H1 oder BC angegeben haben.

Die erste Überprüfung der eingereichten Fehlerberichte wird von unserem Triage-Team für Plattformpartner ’ durchgeführt. Nach dieser ersten Überprüfung werden die Mitglieder des Aleo-Kernteams eine eingehende Bewertung durchführen und die angemessene Belohnung anhand ihrer Schwere ermitteln. Im Falle eines doppelten Fehlerberichts erhält die erste Person, die das Problem gemeldet hat, die Belohnung. Denken Sie daran, sich an den beschriebenen Programmumfang zu halten [HackerOne](https://hackerone.com/aleo?type=team), da Einreichungen außerhalb dieses Geltungsbereichs nicht berücksichtigt werden. Sie können derzeit Fehler über HackerOne einreichen, aber wir haben bald die Möglichkeit, Fehler zu übermitteln [Bugcrowd](https://bugcrowd.com/aleo-mbb-og) auch.

# Relevante Links

Der Erfolg von Aleo hängt von der Wachsamkeit und dem Fachwissen qualifizierter Mitarbeiter ab. Dieses Bug-Bounty-Programm ist ein Beweis für unser Engagement, diejenigen zu belohnen, die uns helfen, ein Höchstmaß an Sicherheit für unsere Benutzer zu gewährleisten.

Warten Sie nicht — gehen Sie zu Aleos Bug-Bounty-Programmseite [HackerOne](https://hackerone.com/aleo?type=team) mehr über den Programmumfang, die Regeln und den Einreichungsprozess zu erfahren. Gemeinsam können wir ein sichereres und zuverlässigeres Aleo-Ökosystem aufbauen.

# Allgemeine Geschäftsbedingungen

Um eine Belohnung zu erhalten, müssen Sie KYC / AML abschließen und das OFAC-Screening gemäß den internen Richtlinien von Aleo bestehen. Wenn Sie den KYC / AML-Prozess nicht erfolgreich abschließen, werden Sie automatisch disqualifiziert. Wenn Sie sich für HackerOne anmelden, müssen Sie diesen Vorgang automatisch abschließen.

Sie müssen auch alle von HackerOne festgelegten Bedingungen sowie die [Nutzungsbedingungen des Aleo Ecosystem Contributor-Programms](https://www.aleo.org/aleo-general-terms).

*Originalartikel:* [https://www.aleo.org/post/announcing-the-aleo-bug-bounty-program](https://www.aleo.org/post/announcing-the-aleo-bug-bounty-program)
