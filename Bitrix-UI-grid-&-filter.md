## на инфоблоке
статья здесь https://prominado.ru/blog/gridy-i-filtry-v-bitrix/
```php
<?require($_SERVER['DOCUMENT_ROOT'].'/bitrix/header.php');
use \Bitrix\Iblock\PropertyEnumerationTable;
use Bitrix\Main\Grid\Options as GridOptions;
use Bitrix\Main\UI\PageNavigation;

CModule::IncludeModule("iblock");

$list_id = 'example_list';

$grid_options = new GridOptions($list_id);
$sort = $grid_options->GetSorting(['sort' => ['DATE_CREATE' => 'DESC'], 'vars' => ['by' => 'by', 'order' => 'order']]);
$nav_params = $grid_options->GetNavParams();

$nav = new PageNavigation($list_id);
$nav->allowAllRecords(true)
	->setPageSize($nav_params['nPageSize'])
	->initFromUri();
if ($nav->allRecordsShown()) {
	$nav_params = false;
} else {
	$nav_params['iNumPage'] = $nav->getCurrentPage();
}

$ui_filter = [
    ['id' => 'ID', 'name' => 'ID', 'type'=>'number', 'default' => true],
	['id' => 'NAME', 'name' => 'Название', 'type'=>'text', 'default' => true],
	['id' => 'DATE_CREATE', 'name' => 'Дата создания', 'type'=>'date', 'default' => true],
];
?>
    <h2>Фильтр</h2>
    <div>
		<?$APPLICATION->IncludeComponent('bitrix:main.ui.filter', '', [
			'FILTER_ID' => $list_id,
			'GRID_ID' => $list_id,
			'FILTER' => $ui_filter,
			'ENABLE_LIVE_SEARCH' => true,
			'ENABLE_LABEL' => true
		]);?>
    </div>
    <div style="clear: both;"></div>

    <hr>

    <h2>Таблица</h2>
<?php
$filterOption = new Bitrix\Main\UI\Filter\Options($list_id);
$filterData = $filterOption->getFilter([]);

foreach ($filterData as $k => $v) {
    $test[$k] = $v;
	// Тут разбор массива $filterData из формата, в котором его формирует main.ui.filter в формат, который подойдет для вашей выборки.
	// Обратите внимание на поле "FIND", скорее всего его вы и захотите засунуть в фильтр по NAME и еще паре полей
	$filterData['NAME'] = "%".$filterData['FIND']."%";

    if($test['ID_numsel'] == 'exact'){
        $filterData['=ID'] = $test["ID_from"];
    } 
    //else {
    //     $filterData['>=ID'] = $test["ID_from"];
    //     $filterData['=<ID'] = $test["ID_to"];
    // }
    
}

$filterData['IBLOCK_ID'] = 4;
$filterData['ACTIVE'] = "Y";

$columns = [];
$columns[] = ['id' => 'ID', 'name' => 'ID', 'sort' => 'ID', 'default' => true];
$columns[] = ['id' => 'NAME', 'name' => 'Название', 'sort' => 'NAME', 'default' => true];
$columns[] = ['id' => 'DATE_CREATE', 'name' => 'Создано', 'sort' => 'DATE_CREATE', 'default' => true];

$res = \CIBlockElement::GetList($sort['sort'], $filterData, false, $nav_params,
	["ID", "IBLOCK_ID", "NAME", "CODE", "PROPERTY_MANAGER", "PROPERTY_AIM_OF_REQUEST", "DATE_CREATE",
		"PROPERTY_LAST_NAME", "PROPERTY_E_MAIL", "PROPERTY_FIRST_NAME", "PROPERTY_STATUS_OF_REQUEST"]
);
$nav->setRecordCount($res->selectedRowsCount());
while($row = $res->GetNext()) {
	$list[] = [
		'data' => [
			"ID" => $row['ID'],
			"NAME" => $row['NAME'],
			"DATE_CREATE" => $row['DATE_CREATE'],
		],
		'actions' => [
			[
				'text'    => 'Просмотр',
				'default' => true,
				'onclick' => 'document.location.href="?op=view&id='.$row['ID'].'"'
			], [
				'text'    => 'Удалить',
				'default' => true,
				'onclick' => 'if(confirm("Точно?")){document.location.href="?op=delete&id='.$row['ID'].'"}'
			]
		]
	];
}

$APPLICATION->IncludeComponent('bitrix:main.ui.grid', '', [
	'GRID_ID' => $list_id,
	'COLUMNS' => $columns,
	'ROWS' => $list,
	'SHOW_ROW_CHECKBOXES' => false,
	'NAV_OBJECT' => $nav,
	'AJAX_MODE' => 'Y',
	'AJAX_ID' => \CAjax::getComponentID('bitrix:main.ui.grid', '.default', ''),
	'PAGE_SIZES' =>  [
		['NAME' => '20', 'VALUE' => '20'],
		['NAME' => '50', 'VALUE' => '50'],
		['NAME' => '100', 'VALUE' => '100']
	],
	'AJAX_OPTION_JUMP'          => 'N',
	'SHOW_CHECK_ALL_CHECKBOXES' => false,
	'SHOW_ROW_ACTIONS_MENU'     => true,
	'SHOW_GRID_SETTINGS_MENU'   => true,
	'SHOW_NAVIGATION_PANEL'     => true,
	'SHOW_PAGINATION'           => true,
	'SHOW_SELECTED_COUNTER'     => true,
	'SHOW_TOTAL_COUNTER'        => true,
	'SHOW_PAGESIZE'             => true,
	'SHOW_ACTION_PANEL'         => true,
	'ALLOW_COLUMNS_SORT'        => true,
	'ALLOW_COLUMNS_RESIZE'      => true,
	'ALLOW_HORIZONTAL_SCROLL'   => true,
	'ALLOW_SORT'                => true,
	'ALLOW_PIN_HEADER'          => true,
	'AJAX_OPTION_HISTORY'       => 'N'
]);

require($_SERVER['DOCUMENT_ROOT'].'/bitrix/footer.php');
?>
```
## на ORM
```php
<?php
include($_SERVER["DOCUMENT_ROOT"] . "/bitrix/header.php");
$APPLICATION->SetTitle("Тестовый список");

use \Bitrix\Iblock\PropertyEnumerationTable;
use Bitrix\Main\Grid\Options as GridOptions;
use Bitrix\Main\UI\PageNavigation;

CModule::IncludeModule("iblock");

$list_id = 'example_list';

$grid_options = new GridOptions($list_id);
$sort = $grid_options->GetSorting(['sort' => ['DATE_CREATE' => 'DESC'], 'vars' => ['by' => 'by', 'order' => 'order']]);
$nav_params = $grid_options->GetNavParams();

$nav = new PageNavigation($list_id);
$nav->allowAllRecords(true)
	->setPageSize($nav_params['nPageSize'])
	->initFromUri();
if ($nav->allRecordsShown()) {
	$nav_params = false;
} else {
	$nav_params['iNumPage'] = $nav->getCurrentPage();
}

$ui_filter = [
	['id' => 'NAME', 'name' => 'Название', 'type'=>'text', 'default' => true],
	['id' => 'DATE_CREATE', 'name' => 'Дата создания', 'type'=>'date', 'default' => true],
];
?>
    <h2>Фильтр</h2>
    <div>
		<?$APPLICATION->IncludeComponent('bitrix:main.ui.filter', '', [
			'FILTER_ID' => $list_id,
			'GRID_ID' => $list_id,
			'FILTER' => $ui_filter,
			'ENABLE_LIVE_SEARCH' => true,
			'ENABLE_LABEL' => true
		]);?>
    </div>
    <div style="clear: both;"></div>

    <hr>

    <h2>Таблица</h2>
<?php
$filterOption = new Bitrix\Main\UI\Filter\Options($list_id);
$filterData = $filterOption->getFilter([]);

foreach ($filterData as $k => $v) {
	// Тут разбор массива $filterData из формата, в котором его формирует main.ui.filter в формат, который подойдет для вашей выборки.
	// Обратите внимание на поле "FIND", скорее всего его вы и захотите засунуть в фильтр по NAME и еще паре полей
	$filterData['NAME'] = "%".$filterData['FIND']."%";
}

$filterData['IBLOCK_ID'] = 68;
$filterData['ACTIVE'] = "Y";

$columns = [];
$columns[] = ['id' => 'ID', 'name' => 'ID', 'sort' => 'ID', 'default' => true];
$columns[] = ['id' => 'NAME', 'name' => 'Название', 'sort' => 'NAME', 'default' => true];
$columns[] = ['id' => 'DATE_CREATE', 'name' => 'Создано', 'sort' => 'DATE_CREATE', 'default' => true];

$res = \CIBlockElement::GetList($sort['sort'], $filterData, false, $nav_params,
	["ID", "IBLOCK_ID", "NAME", "CODE", "PROPERTY_MANAGER", "PROPERTY_AIM_OF_REQUEST", "DATE_CREATE",
		"PROPERTY_LAST_NAME", "PROPERTY_E_MAIL", "PROPERTY_FIRST_NAME", "PROPERTY_STATUS_OF_REQUEST"]
);
$nav->setRecordCount($res->selectedRowsCount());
while($row = $res->GetNext()) {
	$list[] = [
		'data' => [
			"ID" => $row['ID'],
			"NAME" => $row['NAME'],
			"DATE_CREATE" => $row['DATE_CREATE'],
		],
		'actions' => [
			[
				'text'    => 'Просмотр',
				'default' => true,
				'onclick' => 'document.location.href="?op=view&id='.$row['ID'].'"'
			], [
				'text'    => 'Удалить',
				'default' => true,
				'onclick' => 'if(confirm("Точно?")){document.location.href="?op=delete&id='.$row['ID'].'"}'
			]
		]
	];
}

$APPLICATION->IncludeComponent('bitrix:main.ui.grid', '', [
	'GRID_ID' => $list_id,
	'COLUMNS' => $columns,
	'ROWS' => $list,
	'SHOW_ROW_CHECKBOXES' => false,
	'NAV_OBJECT' => $nav,
	'AJAX_MODE' => 'Y',
	'AJAX_ID' => \CAjax::getComponentID('bitrix:main.ui.grid', '.default', ''),
	'PAGE_SIZES' =>  [
		['NAME' => '20', 'VALUE' => '20'],
		['NAME' => '50', 'VALUE' => '50'],
		['NAME' => '100', 'VALUE' => '100']
	],
	'AJAX_OPTION_JUMP'          => 'N',
	'SHOW_CHECK_ALL_CHECKBOXES' => false,
	'SHOW_ROW_ACTIONS_MENU'     => true,
	'SHOW_GRID_SETTINGS_MENU'   => true,
	'SHOW_NAVIGATION_PANEL'     => true,
	'SHOW_PAGINATION'           => true,
	'SHOW_SELECTED_COUNTER'     => true,
	'SHOW_TOTAL_COUNTER'        => true,
	'SHOW_PAGESIZE'             => true,
	'SHOW_ACTION_PANEL'         => true,
	'ALLOW_COLUMNS_SORT'        => true,
	'ALLOW_COLUMNS_RESIZE'      => true,
	'ALLOW_HORIZONTAL_SCROLL'   => true,
	'ALLOW_SORT'                => true,
	'ALLOW_PIN_HEADER'          => true,
	'AJAX_OPTION_HISTORY'       => 'N'
]);
?>
<?require($_SERVER["DOCUMENT_ROOT"]."/bitrix/footer.php");?>
```
## Фильтрация любых данных
Для того, чтобы это заработало, необходимо «подписаться» на событие применения фильтра:
```js
<script type="text/javascript">
BX.addCustomEvent('BX.Main.Filter:apply', BX.delegate(function (command, params) { 
    var workarea = $('#' + command); // в command будет храниться GRID_ID из фильтра 

    $.post(window.location.href, function(data){ 
        workarea.html($(data).find('#' + command).html()); 
    }) 
}));
</script>
```
Чтобы обновить грид без перезагрузки страницы, воспользуйтесь методом:
```js
<script type="text/javascript">
var reloadParams = { apply_filter: 'Y', clear_nav: 'Y' };
var gridObject = BX.Main.gridManager.getById('report_list'); // Идентификатор грида

if (gridObject.hasOwnProperty('instance')){
  gridObject.instance.reloadTable('POST', reloadParams);
}
</script>
```
## создание столбцов из полей инфоблока
```php
$res = d7IblockGetList(4, 100)->fetchAll();

$resColumn = CIBlock::GetFields(4);
$columns = [];
foreach($res[0] as $key=>$value){
	if(array_key_exists($key, $resColumn)){
		$columns[] = [
			'id' => $key,
			'name' => $resColumn[$key]['NAME'],
			'sort' => $key,
			'default' => true
		];
	}
}

// $res = \CIBlockElement::GetList($sort['sort'], $filterData, false, $nav_params,
// 	["ID", "IBLOCK_ID", "NAME", "CODE", "PROPERTY_*"]
// );

// $nav->setRecordCount($res->selectedRowsCount());
foreach($res as $row){
	foreach($row as $key=>$value){
		$data[$key] = $value;
	}
	$list[] = [
		'data' => $data,
		'actions' => [
			[
				'text'    => 'Просмотр',
				'default' => true,
				'onclick' => 'document.location.href="?op=view&id='.$row['ID'].'"'
			], [
				'text'    => 'Удалить',
				'default' => true,
				'onclick' => 'if(confirm("Точно?")){document.location.href="?op=delete&id='.$row['ID'].'"}'
			]
		]
	];
}
```
## подключение грида в админке
```php
<?

// Файл: /bitrix/admin/user_auth.php

use Bitrix\Main\Loader;
use Bitrix\Main\UI\PageNavigation;
use Bitrix\Main\Grid\Options as GridOptions;
use Bitrix\Main\UI\Filter\Options as FilterOptions;

define('ADMIN_SECTION', true); // Имитируем административный раздел

require($_SERVER["DOCUMENT_ROOT"]."/bitrix/modules/main/include/prolog_admin_before.php");

global $USER, $APPLICATION;

// --- 1. ПРОВЕРКА ПРАВ ДОСТУПА (только операторы) ---
$allowedGroups = [14]; 
if (!array_intersect($allowedGroups, $USER->GetUserGroupArray())) {
    $APPLICATION->AuthForm("У вас недостаточно прав для просмотра этой страницы.");
    die();
}

// --- 2. ОБРАБОТКА АВТОРИЗАЦИИ ПОД ПОКУПАТЕЛЕМ ---
if (isset($_GET['user_id']) && intval($_GET['user_id']) > 0) {
    $userId = intval($_GET['user_id']);
    $targetGroups = CUser::GetUserGroup($userId);
    
    // Запрещаем авторизацию под администраторами (группа 1)
    if (!in_array(1, $targetGroups)) {
        $USER->Authorize($userId, false);
        LocalRedirect('/'); // Перенаправляем на главную после входа
    }
}

// --- 3. НАСТРОЙКА ГРИДА И ФИЛЬТРА ---
$gridId = 'user_auth_grid';
$filterId = 'user_auth_filter';

// --- 4. ОПИСАНИЕ КОЛОНОК ТАБЛИЦЫ (Grid) ---
$columns = [
    ['id' => 'ID', 'name' => 'ID', 'sort' => 'ID', 'default' => true],
    ['id' => 'LOGIN', 'name' => 'Логин', 'sort' => 'LOGIN', 'default' => true],
    ['id' => 'NAME', 'name' => 'Имя', 'sort' => 'NAME', 'default' => true],
    ['id' => 'LAST_NAME', 'name' => 'Фамилия', 'sort' => 'LAST_NAME', 'default' => true],
    ['id' => 'EMAIL', 'name' => 'E-mail', 'sort' => 'EMAIL', 'default' => true],
    ['id' => 'LAST_LOGIN', 'name' => 'Последний вход', 'sort' => 'LAST_LOGIN', 'default' => true],
];

// --- 5. ОПИСАНИЕ ПОЛЕЙ ФИЛЬТРА (Filter) ---
$filterFields = [
    ['id' => 'ID', 'name' => 'ID', 'type' => 'number', 'default' => true],
    ['id' => 'LOGIN', 'name' => 'Логин', 'type' => 'string', 'default' => true],
    ['id' => 'NAME', 'name' => 'Имя', 'type' => 'string', 'default' => true],
    ['id' => 'LAST_NAME', 'name' => 'Фамилия', 'type' => 'string', 'default' => true],
    ['id' => 'EMAIL', 'name' => 'E-mail', 'type' => 'string', 'default' => true],
    ['id' => 'LAST_LOGIN', 'name' => 'Последний вход', 'type' => 'date', 'default' => true],
];

// --- 6. ПОЛУЧАЕМ ПАРАМЕТРЫ СОРТИРОВКИ, ФИЛЬТРАЦИИ И ПАГИНАЦИИ ---
$gridOptions = new GridOptions($gridId);
$sort = $gridOptions->GetSorting(['sort' => ['ID' => 'ASC']]);
$navParams = $gridOptions->GetNavParams();

$filterOptions = new FilterOptions($filterId);
$filterData = $filterOptions->getFilter($filterFields);

// --- 7. ФОРМИРУЕМ ФИЛЬТР ДЛЯ CUser::GetList ---
$arFilter = [
    "GROUPS_ID" => [6,3,4],           // Только покупатели
    "!GROUPS_ID" => [1, 14],       // Исключаем админов (1) и операторов (5)
];

// Применяем фильтры из интерфейса
if (!empty($filterData['ID'])) {
    $arFilter["ID"] = intval($filterData['ID']);
}
if (!empty($filterData['LOGIN'])) {
    $arFilter["LOGIN"] = $filterData['LOGIN'];
}
if (!empty($filterData['NAME'])) {
    $arFilter["NAME"] = $filterData['NAME'];
}
if (!empty($filterData['LAST_NAME'])) {
    $arFilter["LAST_NAME"] = $filterData['LAST_NAME'];
}
if (!empty($filterData['EMAIL'])) {
    $arFilter["EMAIL"] = $filterData['EMAIL'];
}
if (!empty($filterData['LAST_LOGIN_from'])) {
    $arFilter["LAST_LOGIN_1"] = $filterData['LAST_LOGIN_from'];
}
if (!empty($filterData['LAST_LOGIN_to'])) {
    $arFilter["LAST_LOGIN_2"] = $filterData['LAST_LOGIN_to'];
}

// --- 8. ВЫБОРКА ДАННЫХ С ПАГИНАЦИЕЙ ---
$pageNavigation = new PageNavigation($gridId);
$pageNavigation->setPageSize($navParams['nPageSize'] ?? 20);
$pageNavigation->initFromUri();

// Общее количество записей для пагинации
$rsCount = CUser::GetList([], [], $arFilter, ['SELECT' => ['ID']]);
$pageNavigation->setRecordCount($rsCount->SelectedRowsCount());

// Выборка с учётом сортировки, фильтра и пагинации
$sortField = key($sort['sort']);
$sortOrder = current($sort['sort']);
$rsUsers = CUser::GetList(
    $sortField,
    $sortOrder,
    $arFilter,
    [
        'SELECT' => ['ID', 'LOGIN', 'NAME', 'LAST_NAME', 'EMAIL', 'LAST_LOGIN'],
        'NAV_PARAMS' => [
            'nPageSize' => $pageNavigation->getPageSize(),
            'iNumPage' => $pageNavigation->getCurrentPage(),
        ],
    ]
);

// --- 9. ФОРМИРУЕМ МАССИВ ДЛЯ ВЫВОДА В ГРИД ---
$rows = [];
while ($user = $rsUsers->Fetch()) {
    $rows[] = [
        'data' => [
            'ID' => $user['ID'],
            'LOGIN' => $user['LOGIN'],
            'NAME' => $user['NAME'] ?: '—',
            'LAST_NAME' => $user['LAST_NAME'] ?: '—',
            'EMAIL' => $user['EMAIL'],
            'LAST_LOGIN' => $user['LAST_LOGIN'] ? FormatDate('d.m.Y H:i:s', MakeTimeStamp($user['LAST_LOGIN'])) : 'Никогда',
        ],
        'actions' => [
            [
                'text' => 'Авторизоваться под этим пользователем',
                'onclick' => "if(confirm('Войти под пользователем {$user['LOGIN']}?')) window.location.href = '?user_id={$user['ID']}';",
                'default' => true,
            ],
            [
                'text' => 'Перейти в карточку пользователя',
                'href' => "/bitrix/admin/user_edit.php?ID={$user['ID']}",
            ],
        ],
    ];
}

// --- 10. ПОДКЛЮЧЕНИЕ КОМПОНЕНТОВ ГРИДА И ФИЛЬТРА ---

// Устанавливаем заголовок страницы
$APPLICATION->SetTitle('Вход под покупателем');

// Подключаем стили админки для корректного отображения
require($_SERVER["DOCUMENT_ROOT"]."/bitrix/modules/main/include/prolog_admin_after.php");

// Выводим фильтр
$APPLICATION->IncludeComponent(
    'bitrix:main.ui.filter',
    '',
    [
        'FILTER_ID' => $filterId,
        'GRID_ID' => $gridId,
        'FILTER' => $filterFields,
        'ENABLE_LIVE_SEARCH' => true,
        'ENABLE_LABEL' => true,
    ]
);

// Выводим грид (таблицу)
$APPLICATION->IncludeComponent(
    'bitrix:main.ui.grid',
    '',
    [
        'GRID_ID' => $gridId,
        'COLUMNS' => $columns,
        'ROWS' => $rows,
        'NAV_OBJECT' => $pageNavigation,
        'TOTAL_ROWS_COUNT' => $pageNavigation->getRecordCount(),
        'AJAX_MODE' => 'Y',
        'AJAX_OPTION_JUMP' => 'N',
        'AJAX_OPTION_HISTORY' => 'N',
        'SHOW_ROW_CHECKBOXES' => false,
        'SHOW_NAVIGATION_PANEL' => true,
        'SHOW_PAGINATION' => true,
        'SHOW_TOTAL_COUNTER' => true,
        'SHOW_PAGESIZE' => true,
        'ALLOW_SORT' => true,
        'ALLOW_COLUMNS_SORT' => true,
        'ALLOW_COLUMN_RESIZE' => true,
        'DEFAULT_PAGE_SIZE' => 20,
        'PAGE_SIZES' => [[ 'NAME' => '10', 'VALUE' => '10' ], [ 'NAME' => '20', 'VALUE' => '20' ], [ 'NAME' => '50', 'VALUE' => '50' ]],
    ]
);

require($_SERVER["DOCUMENT_ROOT"]."/bitrix/modules/main/include/epilog_admin.php");
?>
``` 