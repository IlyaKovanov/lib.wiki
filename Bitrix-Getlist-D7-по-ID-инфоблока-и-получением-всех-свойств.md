```php
<?
namespace Webeks\Core;
use \Bitrix\Main\Entity\ReferenceField;

class WebeksIBlock {

    //GETLIST D7 по ID инфоблока и получением всех свойств
    static function d7IblockGetList($IBLOCK_ID, $LIMIT, $FILTER = [], $RUNTIME = []){
        $arFields = [];
        //собираем массив ключей свойств инфоблока и альясов для них
        \Bitrix\Main\Loader::includeModule('iblock');
        $rsProperty = \CIBlockProperty::GetList('', ['IBLOCK_ID' => $IBLOCK_ID]);
        while($element = $rsProperty->Fetch())
        {
            $arFields[$element["CODE"].'_'] = $element["CODE"];
        }

        $fields = ['ID', 'NAME'];
        $arSelect = array_merge($fields, $arFields);
        
        $entityDataClass = \Bitrix\Iblock\Iblock::wakeUp($IBLOCK_ID)->getEntityDataClass();
        try {	
            $resObject = $entityDataClass::getList(['select' => $arSelect, 'filter' => $FILTER, 'runtime' => $RUNTIME,'limit' => $LIMIT, 'count_total' => 1]);
            return $resObject;
        } catch (Error $e) {
	    echo $e->getMessage();
        }
    }
    
}
```
пример использования
```php
use Webeks\Core\WebeksIBlock;
//выводим массив полей одного элемента с ID = 5 из инфоблока IBLOCK_ID = 3 
//если нужно выводить поля PREVIEW_PICTURE и прочие, нужно добавить их в массив $fields
$res = d7IblockGetList(3, 1, ["ID" => "5"])->fetchAll();
```