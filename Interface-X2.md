## Example usage interface X2
In `config/webmoney.php`
```php
return [
    'X2' => [
        'WMID'       => 'Your WMID',
        'payer'      => 'Your purse',
        'key'        => 'Key.kwm to bin2hex() or path to the key',
        'password'   => 'Your password for key',
    ]
];
```

In any `Controller`:
```php
use Pusha\LaravelWebMoney\WMX2;

$X2 = new WMX2([
    'reqn'        => '',
    'payee'       => '',
    'amount'      => '',
    'description' => '',
    'tranID'      => '',
]);

$result = $X2->withdraw();

if($result === 0)
{
    // Success
}
else
{
    // Failed. Description of the error in the $result variable
}
```

## Key.kwm to bin2hex()
```php
$file_path = '/full/path/to/key.kwm';
$handle = fopen($file_path, "r");
$kwm = fread($handle, filesize($file_path));
$hex = bin2hex($kwm);

echo $hex;
```