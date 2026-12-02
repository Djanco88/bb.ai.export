# Gewichtungsbegründung Nutzwertmatrix GPU-Anbindung (Stand 19.11.2026)

Einordnung: Doku-Text für P2, Baustein A (Variantenvergleich GPU-Anbindung),
Ich-Form. Darstellungsform der Doku-Fassung 5.5 nach Nutzerentscheiden vom
19.11.2026 (nach Vergleich mit einer Referenzdoku, die keine
Nutzwertanalyse enthält): Der Haupttext Abschnitt 2.2.1 trägt nur die
Gewichte und eine zusammenfassende Begründung in zwei Sätzen; das
Gewichtungsverzeichnis am Doku-Ende führt nur Werte, Bezeichnung,
Fundstelle und Belegquellen-Kennung, keine Begründungstexte.
BG-Kennungsschema: BG{Gewicht}.{Nummer der Quelle im Quellenverzeichnis};
jede Quelle ist im Quellenverzeichnis genau einmal verlinkt (ein Link pro
Ursprung), im Doku-Text wird ausschließlich über die BG-Kennung verwiesen.
Die je-Gewicht-Begründungen (zunächst für 2.2.1, dann für das
Gewichtungsverzeichnis erstellt, beide Male per Nutzerentscheid entfernt)
stehen nur hier als Begründungsreserve für das Fachgespräch; G5 hat keine
externe Belegquelle (Antragsbedingung, Erfahrung, eigene Festlegung).
Umgesetzt im Canvas doku-gewichtung-baustein-a. Die Gewichte sind meine
Nutzervorgabe und standen vor der
abschließenden Variantenbewertung fest (Fassung 5.3 vom 19.11.2026;
Methodenregel: Gewichte vor der Bewertung festlegen; Folge im Anhang
dokumentiert). Herkunftszeichen je Aussage: belegt, Erfahrung
(eigene Testumgebung), DATENLÜCKE. Verzeichnisnummern werden erst beim
Kompilieren des nummerierten Quellenverzeichnisses gesetzt (P10); die
Gewichtungen zitieren im Doku-Text ausschließlich über die BG-Kennungen,
die bei Neunummerierung mitgepflegt werden.

## Doku-Text: Begründung der Gewichte

Die Gewichte G1 bis G8 habe ich als Nutzervorgabe festgelegt. Jedes Gewicht
begründe ich aus zwei Quellen: aus der Bedingung, die der gestellte Antrag
an die Lösung stellt, und aus der Faktenbasis, die ich aus meiner
Testumgebung und aus Internet-Recherche gewonnen habe. Wo die Faktenlage
lückenhaft ist, weise ich das aus; kein Gewicht stützt sich auf einen
geschätzten Wert.

G1 (2), N1 Inferenzleistung. Bedingung aus dem Antrag: Z1 verlangt einen
Antwortbeginn unter 4,0 Sekunden bei 256 Tokens Eingabelänge; das
Projektziel ist die GPU-beschleunigte lokale Inferenz auf der Arc Pro B60.
Faktenbasis: Die CPU-Referenzmessungen der Vorarbeit (Mistral-7B int4:
22,7 Sekunden über OVMS und 44,6 Sekunden über GenAI für 100 Token,
Messwert) liegen um ein Vielfaches über der Z1-Schwelle; mit dem CPU-Pfad
erreiche ich Z1 nicht. Die GPU-Leistung der B60 ist ungemessen (DATENLÜCKE,
Messung in P8). Resizable BAR ist für den xe-Treiber Pflicht (belegt). Das
Kriterium trägt das Kernziel des Projekts, daher doppelte Gewichtung.

G2 (1), N2 Latenzrisiko VF-Treiber-Overhead. Bedingung aus dem Antrag:
Genehmigt ist der vollständige Passthrough der Karte an die VM; SR-IOV ist
nicht Projektbestandteil und wird nur hypothetisch in P3 betrachtet.
Faktenbasis: Ein VF-Scheduling-Overhead ist über die GuC-Zeitscheibenplanung
im Kernel-ABI belegt (exec_quantum_ms, preempt_timeout_us, sched_priority);
die tatsächliche VF-Latenz ist DATENLÜCKE und nur mit aktiven VFs messbar.
Das Kriterium wirkt ausschließlich im SR-IOV-Zweig und dort erst
postprojektlich, daher einfache Gewichtung.

G3 (0,5), N3 Dauerlaufstabilität. Bedingung aus dem Antrag: Z2 verlangt
24 Stunden Dauerlauf ohne Ausfall oder Neustart. Faktenbasis: Zum
Entscheidungszeitpunkt liegt über die Dauerlaufstabilität der Karte in
meiner Umgebung weder eine Messung noch eine Herstellerquelle vor.
Vorhanden sind Community-Berichte (Freezes nach 6 bis 24 Stunden unter
VFIO mit vollem ReBAR, Berichte im Issue-Tracker und ein zweiter
unabhängiger Thread; die Berichte existieren belegt, ihr Inhalt ist vom
Hersteller unbestätigt). Für die eigene Umgebung ist die
Dauerlaufstabilität daher eine Annahme, die ich erst mit dem Test T4 in
P8 prüfe und nach der Prüfung als Messwert nachtrage. Wegen dieses
Angabezustands und der geringen Zahl unabhängiger Berichte habe ich das
Gewicht auf 0,5 herabgesetzt.

G4 (1), N4 Netzsicherheit und Isolation. Bedingung aus dem Antrag: Z3
verlangt die Beschränkung der Erreichbarkeit auf das Bezugssegment,
umgesetzt über Firewall-Rich-Rules; die Plattform wird in die
Unternehmensumgebung eingebunden. Faktenbasis: AlmaLinux 10 liefert SELinux
im enforcing-Modus und firewalld als Standard (belegt), Ubuntu liefert
AppArmor statt SELinux (belegt); für den Fallback-Container bewerte ich
die Host-Nähe als Risikofaktor (eigene Bewertung). Die Unterschiede liegen
in der Basishärtung der Distributionen und sind nicht
entscheidungstreibend, daher einfache Gewichtung.

G5 (1), N5 Umsetzungsaufwand im Prüfungszeitrahmen. Bedingung aus dem
Antrag: Der Prüfungszeitrahmen beträgt 38,0 von höchstens 40 Stunden,
Umsetzung vom 11.12. bis 21.12.2026; Anpassungen an der Vorarbeit zählen
zur Prüfungszeit. Faktenbasis: Für die Alma-Route liegt Vorwissen aus
meiner Testumgebung vor (Quadlet-, Netz- und Treiberkettenbefunde von
Rocky Linux 10.2, Erfahrung); Paket- und Kernelstände der Kandidaten sind
recherchiert (belegt). Das Scriptpaket bleibt außerhalb der N5-Bewertung
(eigene Festlegung: bei Bedarf schnell nachbaubar). Einfache Gewichtung.

G6 (3), N6 Kernel-Abhängigkeit. Bedingung aus dem Antrag: Genehmigt sind
eine VM mit RHEL-Distribution (AlmaLinux 10.3) und der vollständige
Passthrough der Karte; für die Prüfungszeit gilt ein Versions-Freeze.
Faktenbasis: Die Kernel-Version entscheidet über die SR-IOV-Machbarkeit:
SR-IOV ab Kernel 6.17 (nur Arc Pro, PF default-on), sriov_admin-Sysfs ab
6.19, vram_quota ab 7.0 (belegt); der EL10-Standardkernel 6.12 enthält
kein In-Tree-SR-IOV für BMG (Quelltextbefund, belegt); Ubuntu 26.04
bringt Kernel 7.0, Ubuntu 24.04.4 HWE 6.17, Debian 13 nur 6.12 (belegt).
Der Kernel ist damit das härteste Differenzierungsmerkmal zwischen den
Varianten und berührt beide Architekturzweige, daher das höchste Gewicht 3.

G7 (1), N7 Boot-Integrität und Secure Boot. Bedingung aus dem Antrag: Nach
einem planmäßigen Reboot muss der Inferenzdienst ohne manuelles Zutun
zurückkommen (Gesamtverifikation mit Skript 90); der Versions-Freeze steht.
Faktenbasis: Container-Restart-Richtlinien überleben einen Reboot ohne
Daemon-Anbindung nicht, Quadlet-Units sind die Lösung (Vorarbeitsbefund
aus der Testumgebung, belegt); ELRepo kernel-ml ist unsigniert, Secure
Boot müsste dafür geopfert werden (belegt); Arch erreicht Secure Boot nur
über eigene Keys mit sbctl (belegt). Das Ziel ist in allen Linux-Familien
über Quadlets erreichbar, daher einfache Gewichtung.

G8 (2), N8 Erweiterbarkeit postprojektlich. Bedingung aus dem Antrag: Die
Plattform wird in die Unternehmensumgebung eingebunden; im Rack-Kontext des
Unternehmens ist eine Crestron-VC-4-Integration die konkrete
Anschlussnutzung nach Projektende. Faktenbasis: VC-4 4.0005.00068
unterstützt offiziell Red Hat, Rocky Linux und AlmaLinux, je 8.x, 9.x und
10.x; Windows wird als Plattform nicht genannt (belegt, Release Notes).
Die Vorarbeit hat VC-4 im Parallelbetrieb mit dem KI-Stack auf Rocky
Linux 10.2 betrieben (Erfahrung, Testumgebung). Die VC-4-Fähigkeit ist
ein Alleinstellungsmerkmal der RHEL-Familie, daher doppelte Gewichtung.

## Verifizierte Quellen des Abschnitts (Stand 19.11.2026, mit URL)

Vorläufiges Register für den Doku-Abschnitt, alphabetisch, alle URLs am
19.11.2026 verifiziert: AlmaLinux-Blog 10.3 (almalinux.org/blog/
2026-11-16-almalinux_103_and_99_stable/), ArchWiki Secure Boot
(wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot),
Crestron Release Notes 4.0005.00068, Debian-13-Pressemitteilung
(debian.org/News/2025/20250809, Kernel 6.12 LTS), dri-devel-RFC SR-IOV Xe
(lists.freedesktop.org/archives/dri-devel/2023-November/430327.html,
Scheduling-Parameter), ELRepo-Wiki kernel-ml (nicht für Secure Boot
signiert), Intel compute-runtime Issue 880 (github.com/intel/
compute-runtime/issues/880, Community, GSD-12154), Intel Support-Artikel
000093216 (SR-IOV Arc Pro B-Series), Level1Techs-SR-IOV-Anleitung B60 auf
PVE 9.2 (Kernel 7.0.14), Linux-Kerneldoku drm/xe (docs.kernel.org/gpu/xe/),
Red Hat RHEL 10 Using SELinux Kapitel 2 (SELinux default enforcing),
Red Hat RHEL 10 firewalld Kapitel 1, sbctl(8) Handbuchseite (man.archlinux.org/
man/sbctl.8), Ubuntu Server-Doku AppArmor (ubuntu.com/server/docs/how-to/
security/apparmor/), Ubuntu 26.04 Release Notes Summary for LTS Users
(GA-Kernel von 6.8 auf 7.0). Offen: Kernel-Schwellen der SR-IOV-Reihe,
CS10-Quelltextbefund, ReBAR-Nachweis, zweiter Dauerlauf-Thread, URLs aus
dem Recherche-Register nachtragen.

## Interne Plausibilitätsprüfung (kein Doku-Text, Stand 19.11.2026)

- Plausibel und prüffest: G1, G4, G5, G6, G7, G8. Die Begründungskette
  Antragsbedingung zu Faktenbasis zu Gewicht ist je nachvollziehbar und
  mit Herkunftszeichen belegt.
- Prüffall G3, Nutzerklärung 19.11.2026: Das Gewicht 0,5 ist über den
  Angabezustand von N3 begründet. Zum Entscheidungszeitpunkt liegen nur
  Community-Berichte ohne Herstellerquelle vor; für die eigene Umgebung
  ist N3 eine Annahme, deren Prüfung erst mit T4 erfolgt. Damit ist auch
  das Gefälle zu G2 (1) erklärbar: N2 beruht auf einem unmittelbar
  belegten Systembefund (Kernel-ABI), N3 nicht.
- Verteidigungslinien: 1) Das Gewicht folgt dem Angabezustand (Annahme
  bis T4), nicht der Prüfschärfe; Z2 wird über T4 unabhängig von der
  Gewichtung geprüft und über den dokumentierten Fallback als
  Gegenmaßnahme abgesichert. 2) Die Zellwerte bewerten das
  Unterscheidungsmerkmal (VFIO-Risikolage gegen Host-nahen Fallback),
  nicht die Bedeutung von Z2.
- Optionsrechnung (nur bei Nutzeranweisung ausführen): Anhebung G3 von
  0,5 auf 1 ändert keine Rangfolge. Passthrough-Zweig: Alma 49,0,
  Ubuntu 49,0, Fallback 46,0, Windows 41,0, Arch 38,0. SR-IOV-Zweig:
  Fallback 46,0, Ubuntu 43,0, Arch 37,0, Alma 36,0, Windows 32,0. Die
  Hauptentscheidung ist gegen diese Prüffrage robust.
- Darstellungsfolge: Das Änderungsprotokoll (Anhang) zeigt Zellwerte ab
  Fassung 5.1 und Gewichte ab 5.3. Der Doku-Text formuliert deshalb
  korrekt: Die Gewichte standen vor der abschließenden Variantenbewertung
  fest (Fassungen 5.4 und 5.5), nicht vor jeder historischen Zellwertgabe.
