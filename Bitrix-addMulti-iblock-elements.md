```php
use Bitrix\Main\Loader;
use Bitrix\Iblock\ElementTable;
Loader::includeModule('iblock');

// ВАЖНО: addMulti требует, чтобы в каждом элементе массива был IBLOCK_ID
$data = [
    [
        'IBLOCK_ID' => 25, // ID вашего инфоблока (не API_CODE)
        'NAME'      => 'test - 1',
        'CODE'      => 'test-1', // Символьный код элемента, а не API_CODE инфоблока
        'ACTIVE'    => 'Y',
    ],
    [
        'IBLOCK_ID' => 25,
        'NAME'      => 'test - 2',
        'CODE'      => 'test-2',
        'ACTIVE'    => 'Y',
    ],
];

$result = ElementTable::addMulti($data, true); // Второй параметр true = игнорировать ошибки отдельных записей

if ($result->isSuccess()) {
    echo "Добавлено записей: " . count($data);
} else {
    print_r($result->getErrorMessages());
}
```