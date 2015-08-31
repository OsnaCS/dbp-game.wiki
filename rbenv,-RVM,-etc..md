Alles, was ihr in den Ruby und Rails tutorials so über RVM lest, könnt ihr ignorieren. Wir benutzen hier `rbenv`, eine etwas leichtgewichtigere Alternative, die auch schon richtig installiert une konfiguriert ist. Ihr müsstet nur einmal folgende drei Zeilen in die `.profile`-Datei in eurem Heimatverzeichnis schreiben (am besten am Ende) und euch einmal neu anmelden:

    export RBENV_ROOT=/local/rbenv
    PATH="$RBENV_ROOT/bin:$RBENV_ROOT/plugins/ruby-build/bin:$PATH"
    eval "$(rbenv init -)"
