Wenn ihr ein neues Rails-Projekt anlegt oder den Befehl `bundle` bzw. `bundle install` absetzt, bekommt ihr vielleicht den Fehler, dass ihr dazu nicht berechtigt seid. Außerdem werdet ihr nach einem Passwort gefragt. Brecht den Befehl an der Stelle ab (`CTRL+C`) und wechselt gegebenenfalls in das neu angelegte Projektverzeichnis. Die Lösung steht in der Fehlermeldung: Führt den Befehl

    bundle install --path vendor/bundle

aus.

Hintergrund ist folgender: Die Option `--path` sagt, wohin die Gems, also die Bibliotheken, von denen euer Projekt abhängt (siehe `Gemfile`) installiert werden sollen. Ohne Angabe wird irgendwo in `/local/rbenv` installiert, da habt ihr aber keine Schreibrechte für.