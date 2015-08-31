Wer wie ich `nano` nicht ausstehen kann, sondern lieber einen vernünftigen Editor wie `vim` zum Bearbeiten seiner Commit-Nachrichten benutzen will, trage folgendes in die `.profile`-Datei in eurem Heimatverziechnis ein:

    export EDITOR="vim"

Oder ihr nutzt alternativ die Variante aus Lukas' tutorial:

    git config --global core.editor "vim"

Meine Variante oben setzt natürlich voraus, dass ihr obigen Befehl nicht, wie im Tutorial gesagt, mit dem Argument `"nano"` ausgeführt habt.
Der Standard-Editor für git ist nämlich nicht `vim`, sondern was auch immer hinter der Umgebungsvariable `$EDITOR` steckt, wenn ich mich nicht irre.