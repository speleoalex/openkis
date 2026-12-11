# legacy

Script vecchi, tenuti solo come riferimento. Nessun file di openkis o di finis li richiama e
l'`.htaccess` della cartella ne blocca l'esecuzione dal web. Non vanno copiati sui portali.

- `captcha.php`: immagine del captcha dei tempi di flatnux. finis disegna il suo con `?fnapp=captcha`.
- `splx_geocode.php`: geocodifica di un indirizzo con il conteggio delle grotte in `ctl_DBCAVE`,
  tabella che non esiste più. Concatena nelle query SQL i valori restituiti dal geocoder: non
  rimetterlo in uso così com'è.
