Rangpunkte von einem User könnten mit der folgenden Methode an einem User Object erhöht werden.

```ruby
incr_user_rank(points)
```
`current_user.incr_user_rank(500)`


## Rangliste

- Eine Tabelle mit allen Spielern und ihren Rangpunkten.
- Die Tabelle wird entsprechend der Rangpunkte sortiert.
- Es ist auch möglich nur den passenden Bereich des aktuell eingeloggten Nutzers anzeigen zu lassen.
- Ein Spieler erhält Rangpunkte durch Spielzeit oder am Ende eines Kampfes.