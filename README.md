# Tunisia: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Tunisia's case law, which global-law reads at `tunisia/national/caselaw/`. The legislation is in [lexifina/tunisia-law](https://github.com/lexifina/tunisia-law).

Decisions of Tunisia's courts and constitutional bodies that are published online, one file per decision and one commit per decision, in decision-date order, dated the day of decision:

| Folder | Contents | Source |
| --- | --- | --- |
| `cour-de-cassation/<année>/` | Arrêts of the Cour de cassation (محكمة التعقيب) | the Court's site www.cassation.tn (decision PDFs, text layer); Juricaf (AHJUCAF) |
| `cour-d-appel/<année>/` | Decisions of the Cours d'appel held by Juricaf | Juricaf (AHJUCAF) |
| `instance-provisoire-constitutionnalite/<année>/` | Decisions of the Instance provisoire de contrôle de la constitutionnalité des projets de loi (2014-2021), Arabic and French | Journal officiel (IORT, www.iort.gov.tn) |
| `conseil-constitutionnel/<année>/` | Avis of the Conseil constitutionnel on bills, Arabic and French | Journal officiel (IORT, www.iort.gov.tn) |

Each file has YAML front matter (court, date, number, url, source). Protected cases (minors, family and personal status, sexual offences, health, asylum) are left out. Text as published; 4 decision PDFs whose text layer is unreadable (a broken font mapping) are read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`). OCR text is checked (the decision's own number, an Arabic vocabulary test of the Court's typed decisions, the decision year) and held when it fails; PDFs not yet read are held too. 139 avis of the Conseil constitutionnel (2004-2008) that the IORT holds only as page scans of the Journal officiel are read by OCR from the JORT issue PDF the IORT serves (the French edition; the Arabic edition where the French one prints the title only), cut from the avis heading to the President's signature, and checked (the avis number in the heading, the Council's operative formula, the length); each says so in `text_source` and its commit. They are dated by the day of deliberation the avis states.

Currently: 465 decisions from 2001-12-07 to 2021-08-19, 86.4% of the 538 published by these sources (Juricaf Tunisia collection 28; Cour de cassation site decision PDFs 37; Instance provisoire decisions in the Journal officiel 61; Conseil constitutionnel avis in the Journal officiel 412); 71 held back (protected, unreadable text layer, or no text). By court: Conseil constitutionnel (المجلس الدستوري) 351, Instance provisoire de contrôle de la constitutionnalité des projets de loi (الهيئة الوقتية لمراقبة دستورية مشاريع القوانين) 60, Cour de cassation (محكمة التعقيب) 53, Cour d'appel 1.

The Tribunal administratif's site (www.ta.gov.tn) and the Ministry of Justice's jurisprudence portal were under maintenance when this was built; their decisions are not yet included or counted.

Contains information from Juricaf (https://juricaf.org), made available by the AHJUCAF under the Open Database License (ODbL) 1.0; see LICENSE.
