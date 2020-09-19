Para fazer a instalação do package, basta utilizar o composer:

```sh
$ composer require csweb/sitef
```

Após realizada a instalação, podemos chamar a classe `SiTef` em nosso código

```php
<?php

require_once('vendor/composer.php');

use CSWeb\SiTef\Environment;
use CSWeb\SiTef\SiTef;

$env   = new Environment($merchantId, $merchantKey, $sandbox = false);
$sitef = new SiTef($environment);
```
