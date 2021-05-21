# To-Do App

## Librerie utilizzate

https://get.foundation

## Funzioni utili

### Array associato => CSV

Un file CSV è un file di testo che consente di rappresentare una tabella di dati. La prima riga, solitamente, contiene le intestazioni di colonna. Ogni record è una riga con campi separati da un apposito carattere separatore (solitamente `,`). I campi del record possono essere racchiusi da apici.

Esempio:

```
ID,User,Email
110,ryuujin,ryuujin@github.com
```

oppure

```
"ID","User","Email","Note"
"110","ryuujin","ryuujin@github.com","Utente \"admin\""
```

In PHP può essere utilizzata la funzione `fputcsv` indicando il carattere separatore e il carattere di "enclosure".

Da un array associativo è possibile recuperare gli eventuali nomi di colonna in maniera semplice:

```php
$array = [...]; //array associativo
$columns = array_keys($array[0]);
```





