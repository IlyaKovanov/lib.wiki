## источник https://docs.1c-bitrix.ru/pages/framework/service-locator.html
## addInstance
```php
use Bitrix\Main\DI\ServiceLocator;
class MyClass
{
	public function sayHello()
	{
		echo 'Hello';
	}
}
class MyService
{
	private MyClass $myClass;
	private MyString $myString;

	public function __construct(MyClass $myClass,  MyString $myString)
	{
		$this->myClass = $myClass;
		$this->myString = $myString;
	}

	public function privetctvie(string $name)
	{
		echo $this->myClass->sayHello() . ' ' . $name;
	}
	public function goodbau(string $name)
		{
			echo $this->myString->sayGoodby() . ' ' . $name;
		}
	}
class MyString
{
	public function sayGoodby()
	{
		echo 'Goodbue';
	}
}
$locator = \Bitrix\Main\DI\ServiceLocator::getInstance();
$locator->addInstance('app.myservice', 
	new MyService(
		new MyClass(),
		new MyString()
	)
);

$service = $locator->get('app.myservice');

$service->privetctvie('Andrey');
echo '<br>';
$service->goodbau('Mikhail');
```

## addInstanceLazy
```php
$locator->addInstanceLazy('app.myservice', [
    'constructor' => static function () {
       return new MyService(
            new MyClass(),
            new MyString()
        );
    }
]);
```