This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-php-client#readme). The README is the full guide and is always the most current.

## Install

```bash
composer require hotkv/client
```

## Quick start

```php
use HotKV\Client;

$client = new Client('hotkv://127.0.0.1:6379');

$client->set('greeting', 'hello from HotKV');
echo $client->get('greeting');

$client->hset('user:1', ['name' => 'Ada', 'plan' => 'pro']);
print_r($client->hgetall('user:1'));

$client->close();
```

`Client` also accepts an option array or a `HotKV\ClientOptions` instance:

```php
$client = new Client([
    'host' => '127.0.0.1',
    'port' => 6379,
    'username' => 'default',
    'password' => 'secret',
    'database' => 2,
    'clientName' => 'checkout-service',
    'connectTimeout' => 2.0,
    'commandTimeout' => 5.0,
]);
```

The core data types (strings, keys, lists, sets, hashes, sorted sets, streams,
geo, bitmaps, HyperLogLog, pub/sub, SCAN, and the common server and scripting
commands) have typed methods with PHPDoc types. Many server commands do not
(see [Command coverage](https://github.com/hotkv-ltd/hotkv-php-client#command-coverage)); every one of them is still
reachable through the generic escape hatch, which sends the arguments as given
and returns the decoded reply:

```php
$client->command('OBJECT', 'ENCODING', 'greeting');
$client->execute(['OBJECT', 'ENCODING', 'greeting']);
$client->command('BF.ADD', 'filter', 'item');   // no typed method for BF.*
```

Arguments are strings, ints, floats or bools. Strings are binary safe. Floats
are written as plain decimal text (see [Floating point arguments](https://github.com/hotkv-ltd/hotkv-php-client#floating-point-arguments)).
