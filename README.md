# Grenada law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Grenada's case law, which global-law reads at `grenada/national/caselaw/`.

Judgments of the Eastern Caribbean Supreme Court in and for Grenada (the High Court of Justice and the Eastern Caribbean Court of Appeal), as the Eastern Caribbean Supreme Court publishes them on [judgments.eccourts.org](https://judgments.eccourts.org/category/grenada/), and judgments of the Judicial Committee of the Privy Council on appeal from Grenada (jcpc.uk). One file and one commit per judgment, in the order the judgments were given, each commit dated the day of judgment the court records and credited to the court. The text is the court site's own text of the judgment or, where the site serves none, the text layer of the linked PDF; 13 judgments whose PDF is page scans with no text layer are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`); OCR text is checked (an English vocabulary test, the year of judgment) and goes through the same protection. Protected matters (children, family and matrimonial disputes, sexual offences, mental health, asylum) are left out. Layout: `<court>/<year>/<date>-<title>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 707 judgments from 1992-02-13 to 2026-12-02 (87.2% of the 811 Grenada entries on the ECSC judgments site plus Privy Council appeals on jcpc.uk); 104 held back (protected matters, scans without text, entries without a date).

| Court | Judgments here |
|---|---:|
| Judicial Committee of the Privy Council | 7 |
| Eastern Caribbean Court of Appeal | 177 |
| High Court of Justice of Grenada | 523 |
