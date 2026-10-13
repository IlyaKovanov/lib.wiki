## страница для добавления вебхука (например local/rest)
```php
<?php require_once($_SERVER['DOCUMENT_ROOT'] . "/bitrix/modules/main/include/prolog_admin.php");
/**
 * @var CMain $APPLICATION
 */
?>
<a href="javascript:;" class="adm-btn adm-btn-green"
	onclick="BX.PopupMenu.show('rest_hook_menu', this, [{
		'href':'/rest/event/0/',
		'text':'Исходящий вебхук'
	},{
		'href':'/rest/ap/0/',
		'text':'Входящий вебхук'
	}])">
	Добавить вебхук
</a>
<?$APPLICATION->IncludeComponent(
   "bitrix:rest.hook",
   ".default",
   Array(
      "COMPONENT_TEMPLATE" => ".default",
      "SEF_FOLDER" => "/rest/",
      "SEF_MODE" => "Y",
      "SEF_URL_TEMPLATES" => [
          "list"=>"",
          "event_list"=>"event/",
          "event_edit"=>"event/#id#/",
          "ap_list"=>"ap/",
          "ap_edit"=>"ap/#id#/",
      ]
   )
);?>   

      <style>
        .webform-button.webform-button-create{
            background: #025ea1;
            padding: 10px 15px;
            text-align: center;
            color:#fff;
            cursor: pointer;
        }
      </style>
<?require($_SERVER["DOCUMENT_ROOT"] . "/bitrix/modules/main/include/epilog_admin.php");
```
## В init.php
```php
\Bitrix\Main\Loader::includeModule('iblock');
// В init.php регистрируется свой контроллер для инфоблока с API_CODE = "Blog"
class BlogIBlockController extends \Bitrix\Iblock\Controller\DefaultElement
{
    // Метод ДОЛЖЕН быть статическим — как в родителе
    public static function getAllowedList(): array
    {
        return ['ID', 'IBLOCK_ID', 'PREVIEW_TEXT', 'PREVIEW_PICTURE', 'NAME'];
    }
}
$serviceName = 'iblock.element.Blog.rest.controller'; // blogApi — ваш API_CODE
$serviceConfig = [
    'constructor' => static function () {
        return new BlogIBlockController();
    },
];

$serviceLocator = \Bitrix\Main\DI\ServiceLocator::getInstance();

try {
    $serviceLocator->addInstanceLazy($serviceName, $serviceConfig);
} catch (Exception $e) {
    AddMessage2Log($serviceName . ' error - ' . $e->getMessage());
}


// Добавляем свой REST-метод, который отдаст готовую ссылку
AddEventHandler('rest', 'OnRestServiceBuildDescription', function () {
    return [
        'iblock' => [
            'blog.Element.getWithPicture' => [
                'callback' => ['BlogRestHelper', 'getElementWithPicture'],
                'options' => [],
            ],
        ],
    ];
});

class BlogRestHelper
{
    public static function getElementWithPicture($query, $nav, \CRestServer $server): array
    {
        $iblockId = (int)($query['iblockId'] ?? 0);
        $elementId = (int)($query['elementId'] ?? 0);

        if ($iblockId <= 0 || $elementId <= 0) {
            throw new \Bitrix\Rest\RestException('iblockId and elementId are required', 400);
        }

        // Получаем элемент через D7 ORM
        $element = \Bitrix\Iblock\Elements\ElementBlogTable::getList([
            'filter' => ['=ID' => $elementId],
            'select' => ['ID', 'NAME', 'PREVIEW_TEXT', 'PREVIEW_PICTURE'],
        ])->fetch();

        if (!$element) {
            throw new \Bitrix\Rest\RestException('Element not found', 404);
        }

        // Преобразуем ID картинки в путь
        if (!empty($element['PREVIEW_PICTURE'])) {
            $element['PREVIEW_PICTURE_URL'] = $_SERVER['REQUEST_SCHEME'] . '://' . SITE_SERVER_NAME . \CFile::GetPath($element['PREVIEW_PICTURE']);
        } else {
            $element['PREVIEW_PICTURE_URL'] = null;
        }

        // Можно удалить оригинальный ID, если он больше не нужен
        // unset($element['PREVIEW_PICTURE']);

        return ['element' => $element];
    }
}
```
## в url_riwrite.php<br>
ВАЖНО! первой строкой, без этого не работало
```php
0 => array (
    'CONDITION' => '#^/rest/(\\d+)/#',
    'RULE' => '',
    'ID' => NULL,
    'PATH' => '/bitrix/services/rest/index.php',
    'SORT' => 1,
),
```