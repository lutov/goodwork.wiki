## Available Language

Goodwork is available in following languages -

- ar    : Arabic,
- bn    : Bengali,
- bs    : Bosnian,
- da    : Danish,
- de    : German,
- en    : English,
- es-CR : Spanish (Costa Rica),
- es-ES : Spanish (Spain),
- es-MX : Spanish (Mexican),
- fa    : Farsi,
- fi    : Finnish,
- fr-FR : French (France),
- hi    : Hindi (India),
- hr    : Croatian,
- id    : Bahasa (Indonesia),
- it-IT : Italian (Italy),
- jp    : Japanese,
- ko-Kr : Korean,
- la    : Latin,
- ms    : Malay,
- ne    : Nepali,
- nl-NL : Dutch (Netherlands),
- pl    : Polish,
- pt-BR : Portuguese (Brazil),
- ru-RU : Russian (Russia),
- sr    : Serbian,
- sv-se : Swedish (Sweden),
- th    : Thai (Thai),
- tr-TR : Turkish (Turkey),
- vi-VN : Vietnamese,
- zh-CN : Simplified Chinese,


## Adding translation for new language

If you want to localized it in your own language then follow the below procedures.

* Create a directory inside `resources/lang` using the language code of your desired language.

* Copy all files from `resources/lang/en/` directory to your language directory.

* Add translation for your language for each key in each file.

```php
<?php

return [
    'failed'   => '**********',  // write your translation in the values
    'throttle' => '**** :****** ******.',

    // rest of the key
];
```

* Add your language code to localization config (`config/locale.php`) under `lang` key