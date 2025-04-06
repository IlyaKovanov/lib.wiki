## JOIN вытаскиваем имя клиента из поля привязка к элементам инфоблока
```php
\Bitrix\Main\Loader::includeModule('iblock');

use Bitrix\Iblock\Elements\ElementBookingTable;
use Bitrix\Iblock\Elements\ElementKlientsTable;
use \Bitrix\Main\Entity\ReferenceField;

$bookingTable = ElementBookingTable::getList([
    'select' => [
        'NAME',
        'ID',
        'KLIENT_ID_' => 'KLIENT_ID',
        'KLIENT_NAME' => 'KLIENT.NAME', // Выбор имени клиента из инфоблока Klients
    ],
    'runtime' => [
        new ReferenceField(
            'KLIENT', // Имя связи
            ElementKlientsTable::class, // Класс таблицы, с которой мы связываемся
            [
                '=this.KLIENT_ID_VALUE' => 'ref.ID', // Условие связывания
            ],
            [
                'join_type' => 'LEFT' // Тип соединения (LEFT JOIN)
            ]
        ),
    ],
    'limit' => 10,
]);

// Получаем и выводим результаты
$result = $bookingTable->fetchAll();
print_r($result);
```