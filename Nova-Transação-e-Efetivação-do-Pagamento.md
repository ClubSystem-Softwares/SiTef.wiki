O sistema do SiTef funciona de uma forma um pouco diferente dos demais _gateways_ de pagamento. Sabendo disso, devemos seguir o seguinte fluxo:

* Geramos inicialmente uma transação.
* Os dados gerados na transação serão utilizados para efetivar o pagamento

```php
<?php

require_once('vendor/composer.php');

use CSWeb\SiTef\Environment;
use CSWeb\SiTef\SiTef;

$env   = new Environment($merchantId, $merchantKey, $sandbox = false);
$sitef = new SiTef($environment);

$transacao = $sitef->addTransaction();

/**
 * Dados da Transação
 * @see https://esitef-homologacao.softwareexpress.com.br/api/docs/pagamento-rest-begin/
 */
$transacao->payment->status;
$transacao->payment->nit;
$transacao->payment->order_id;
$transacao->payment->merchant_usn;
$transacao->payment->amount;
```