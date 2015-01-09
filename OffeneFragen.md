###Logging
* [[Logging-Modul|https://docs.python.org/2/library/logging.html]] verwenden. Wenn ArcPy-Logging dann etwa so [[http://ideas.arcgis.com/ideaView?id=087E00000004H3yIAE]]. Es sollte sowohl nach arcpy (arcpy.AddMessage) als auch ins eigene Logfile geschrieben werden.
* Jede Funktion sollte Meldungen in den Stati INFO, WARNING und ERROR loggen.
* das Loglevel muss pro Task eingestellt werden können. Das geht via:
    * Visual Cron-Variable
    * Feld in tb_geodb_import (lieber nicht)
    * zentrales Config-File
* Es wird in ein Logfile geloggt.

###Task-Konfiguration und Rückgabewerte
* allgemeine Config (Pfade, Connectionfiles etc.): diese wird als File abgelegt. Das File kann selber ein Python-Script sein, das dann einen z.B. Dict enthält. Eine Serialisierung nach XML oder JSON ist nicht zwingend nötig.
* DataDictionary (Oracle)
* Config eines auszuführenden Tasks (Pfade aufs konkrete Geoprodukt etc.): das ist vielleicht ein Dict oder ein JSON oder XML. Jeder Task hat sein eigenes File. Er teilt sich nichts mit anderen Tasks.
* Das Einlesen der Config kann in jeder Funktion standardmässig implementiert sein oder - besser - auf Stufe einer abstrakten Klasse implementiert und dann vererbt werden. Der Codeunterhalt wird damit einfacher.
* Gedanken zu Python Configs: [[http://www.drdobbs.com/open-source/program-configuration-in-python/240169310?pgno=1]]
* Irgendwo brauchts aber eine Start-Config, einen Ausgangspunkt. Das könnte z.B. eine Umgebungsvariable sein GEODBEXPORTHOME. Diese würde dann auf die Config auf dem Freigabeshare zeigen.

###Code-Vorgaben
* Wenn möglich die Vorgaben aus [[PEP8|http://legacy.python.org/dev/peps/pep-0008/]] übernehmen. Es gibt auch Erweiterungen, die das prüfen und korrigieren können:
    * [[pep8|https://pypi.python.org/pypi/pep8]]
    * [[autopep8|https://pypi.python.org/pypi/autopep8/]]
    * [[pyLint|http://www.pylint.org/]] (Integration in Eclipse: [[http://pydev.org/manual_adv_pylint.html]])
* Jedes Modul hat einen standardisierten Header mit Metainformationen (docstring)
* Wollen wir etwas wie [[Sphinx|https://pypi.python.org/pypi/Sphinx/1.2.3]] einsetzen?
* Es braucht eine Namenskonvention:
    * Gross-/Kleinschreibung von Funktionen, Variablen (CamelCase?)
    * Sprache von Funktionen, Variablen ist englisch
* viele, kleine Funktionen; kein Spaghetti-Code
* arcpy nur wenn wirklich ArcGIS-Funktionalität notwendig ist. Für Oracle-Queries wenn immer möglich cx_Oracle verwenden. Da stellt sich dann die Frage, wie mit den Credentials umgegangen wird, wo sie gespeichert werden.
* wann und wie try/catch-Statements einsetzen
* Fun with lists: [[http://matthiaseisen.com/fwl/py/#apply-a-function-to-every-list-element]]
* Ablage: [[https://docs.python.org/2/tutorial/modules.html#packages]] und [[http://as.ynchrono.us/2007/12/filesystem-structure-of-python-project_21.html]] und [[http://www.jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/]]
* Unicode-Sandwich verwenden (s. [[http://pyvideo.org/video/2625/character-encoding-and-unicode-in-python]])

###Dokumentation
* möglichst viel direkt im Code dokumentieren
* Den Rest als reStructuredText in separaten Dateien beschreiben
* Das ganze mit Sphinx [[http://sphinx-doc.org/]] zu einer Doku zusammenführen.
* Irgendwelche Word-Dokumente sind dann überflüssig

###Entwicklungsumgebung-/Vorgehen
* IDE verwenden (Eclipse und pydev) => [[SetupEnvironment]]
* Quellcode-Versionierung (git)
* Arbeiten in Code-Sprints (z.B. 6 Funktionen in einer Woche), danach jeweils testen. Code-Sprints in der Agenda reservieren, evtl. ausserhalb des Büros.
* Code Review
* iteratives Vorgehen: zuerst einen kleinen Ablauf implementieren, dann ausbauen und weitere UseCases dazunehmen
* BugTracker, Wiki, Issues: Github oder Forge (Server notwendig).

###Testing
* Wie wollen wir testen? Immer nur von Hand oder auch mit Unit Tests?
* Unit Tests mindestens pro Funktion und pro UseCase sind sinnvoll.
* Unit Tests z.B. mit py.test [[http://pytest.org/latest/]]
* Interessanter Vortrag [[http://nedbatchelder.com/text/test0.html]]

###Build & Deploy
* [[Python Packaging User Guide|https://python-packaging-user-guide.readthedocs.org/en/latest/index.html]]
* Womöglich reicht ein Deployment über git in ein produktives Repository. Von dort beziehen alle Clients den Code
* [[http://pyvideo.org/video/2631/python-packaging-simplified-for-end-users-app-d]]

###Credentials
* Passworte irgendwie mit einer Python-Encryption-Library in einem File abspeichern. Das File kann nur mit einem Passwort geöffnet werden. Der Benutzer muss das Passwort eingebe. Das geht aber nicht auf dem Server. Allenfalls kann auf das Passwort verzichtet werden. Das File ist sowieso nur in einem Verzeichnis, auf das nur die Importleute zugreifen können.
* Ideal wäre pyDES, da es keine C-Libraries braucht und nur in Python implementiert ist.