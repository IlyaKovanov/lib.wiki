# MyClassTest.php
```php
<?php

use PHPUnit\Framework\TestCase;

require_once 'MyClass.php';



class MyClassTest extends TestCase {

    public function testPower()

    {

        $my = new MyClass();

        $this->assertEquals(8, $my->power(2, 3)); 

 }

}
```
# MyClass.php
```php
<?php

class MyClass {



    public function power($x, $y)

    {

        return pow($x, $y);

    }

}
```
# Вызов
vendor/bin/phpunit Test/Unit/MyClassTest.php
# Некоторые методы PHPUnit:
* assertEquals($expected, $actual). Проверяет, что два значения равны. Это один из самых часто используемых методов для проверки результатов.
* assertTrue($condition). Проверяет, что условие истинно. Используется для проверки булевых значений.
* assertFalse($condition). Проверяет, что условие ложно. Также используется для проверки булевых значений.
* assertNull($value). Проверяет, что значение равно null. Полезно для проверки, что объект или переменная не инициализированы.
* assertContains($needle, $haystack). Проверяет, содержится ли элемент в массиве или строке.
* assertInstanceOf($expected, $actual). Проверяет, является ли объект экземпляром определённого класса.
