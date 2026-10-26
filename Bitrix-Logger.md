```php
use Bitrix\Main\Diag\FileLogger;
use Psr\Log\LogLevel;

$logPath = $_SERVER['DOCUMENT_ROOT'] . '/local/logger_test.txt';
$maxLogSize = 0;

$logger = new FileLogger($logPath, $maxLogSize);
$logger->setLevel(LogLevel::DEBUG);

$context = [
  "DATE" => date("d.m.Y"), 
  "TIME" => date("H:i:s"), 
  "DIVIDER" => "-------------------"	
];

$message = "текст сообщения {DATE} {TIME}\n {DIVIDER}\n";
// запишет в лог
$logger->error($message, $context);
// не запишет в лог
$logger->debug($message, $context);
```