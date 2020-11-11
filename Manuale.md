Questo plugin creare una tabella (non spatial) che viene utilizzata dal file javascript **valueMap_in_attributeTable.js** che permette di visualizzare, nel tool Tabella Attributi di Lizmap Web Client, la descrizione invece del codice per le colonne della tabella con widget Value Map. Di default infatti, nel tool Tabella Attributi di Lizmap Web Client viene visualizzato il codice e non la descrizione del ValueMap. 
La tabella è automaticamente creata e compilata dal Plugin con tutti i codici e le descrizioni di tutte le colonne con widget Value Map, inoltre viene automaticamente nominata _**valuemap**_ e caricata nel progetto QGIS. La tabella valuemap è composta da 4 colonne:
* _fieldname_ --> contiene il nome della colonna con widget ValueMap
* _cod_ --> contiene il codice del ValueMap
* _description_ --> contiene la descrizione del ValueMap
* _layer_ --> contiene il nome del relativo layer

La tabella _**valuemap**_ viene salvata nella cartella _**media**_ relativa a l progetto QGIS. Se la cartella media non esiste, questa viene automaticamente creata.

La tabella _**valuemap**_ deve essere pubblicata come **layer WFS** in Lizmap Web Client (non è necessario che venga visualizzata in legenda).

Il Plugin inoltre, scrive direttamente nel file **valueMap_in_attributeTable.js** i nomi dei layer per i quali sono state trovate colonne con widget ValueMap. Il file javascript deve essere salvato nella cartella appropriata (media/js/nome_progetto). Se non esiste già, il file viene automaticamente salvato dal Plugin nella cartella appropriata. Se la cartella non esiste, questa viene creata automaticamente.

Con Lizmap 3.3 lo script valueMap_in_attributeTable.js funziona solo con colonne di tipo testo. I campi numerici saranno supportati a partire dalla versione 3.4 di Lizmap. Al momento, è necessario salvare il file **attributeTable.js**, che si trova nella cartella del plugin, nella cartella _media/js/nome_progetto_. Salvando questo file nella cartella appropriata, il file valueMap_in_attributeTable.js funziona anche con le colonne numeriche.
