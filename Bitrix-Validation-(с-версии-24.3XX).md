```php
use Bitrix\Main\Engine\Response\Json;
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\Validation\ValidationService;
use Bitrix\Main\Validation\Rule\NotEmpty;
use Bitrix\Main\Validation\Rule\Email;
use Bitrix\Main\Validation\Rule\RegExp;


// 3. Создаём DTO для валидации через атрибуты
class FormDto
{
    #[NotEmpty(errorMessage: 'Имя обязательно')]
    public string $name = '';

    #[NotEmpty(errorMessage: 'Телефон обязателен')]
    #[RegExp('/^\+?[0-9\s\-\(\)]{7,20}$/', errorMessage: 'Неверный формат телефона')]
    public string $phone = '';

    #[NotEmpty(errorMessage: 'Email обязателен')]
    #[Email(errorMessage: 'Неверный email')]
    public string $email = '';
}

$dto = new FormDto();
$dto->name  = 'Ivan';
$dto->phone = '89995557788';
$dto->email = 'ivanov@mail.ru';

// 4. Валидируем
$validationService = ServiceLocator::getInstance()->get('main.validation.service');
$result = $validationService->validate($dto);

// 5. Возвращаем JSON
if ($result->isSuccess()) {
    $response = new Json([
        'success' => true,
	'data'    => $data,
    ]);
} else {
    $errors = [];
    foreach ($result->getErrors() as $error) {
        $errors[] = $error->getMessage();
    }
    $response = new Json([
        'success' => false,
        'errors'  => $errors,
    ]);
}

$response->send();
```