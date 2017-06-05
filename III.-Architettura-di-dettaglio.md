# **La creazione del database avverrà tramite il seguente codice:**

CREATE TABLE `users` (

  `id` int(11) NOT NULL,

  `first_name` varchar(100) COLLATE utf8_unicode_ci NOT NULL,

  `last_name` varchar(100) COLLATE utf8_unicode_ci NOT NULL,

  `email` varchar(100) COLLATE utf8_unicode_ci NOT NULL,

  `password` varchar(255) COLLATE utf8_unicode_ci NOT NULL,

  `phone` varchar(15) COLLATE utf8_unicode_ci NOT NULL,

  `created` datetime NOT NULL,

  `modified` datetime NOT NULL,

  `status` enum('1','0') COLLATE utf8_unicode_ci NOT NULL DEFAULT '1'

) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

----------------------------------------------------------------------
Il database contiene una tabella che io ho chiamato "users", la quale ha gli attributi:
* id, chiave primaria (P.K.);
* first_name;
* last_name;
* email;
* password;
* phone.

----------------------------------------------------
Tutte le altre informazioni si possono trovare nell'architettura di "Alto livello" 
[visualizza](https://github.com/CicalaSimona5Bi/CityArduinoUno/wiki/IV.-Architettura-di-alto-livello)

----------------------------------------------------------------------
Tutto ciò serve per registrarsi o/e accedere alla tesina; nel caso in cui i dati siano esistenti si può accedere direttamente, in caso contrario bisogna registrarsi o l'accesso non si potrà effettuare.

![database](https://github.com/CicalaSimona5Bi/CityArduinoUno/blob/master/database.jpg)
