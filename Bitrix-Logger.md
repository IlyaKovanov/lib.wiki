```php
use Bitrix\Main\Diag\FileLogger;
use Psr\Log\LogLevel;
use Bitrix\Main\Diag\Helper;

$logPath = $_SERVER['DOCUMENT_ROOT'] . '/local/logger_test.txt';
$maxLogSize = 0;

$logger = new FileLogger($logPath, $maxLogSize);
$logger->setLevel(LogLevel::DEBUG);

$context = [
  "USER_ID" => 17
];

$message = "текст сообщения USER_ID = {USER_ID}\n {delimiter}\n";
$logger->error($message, $context);
$logger->debug(
    "{date} - {host}\n{trace}{delimiter}\n",
    [
        'trace' => Bitrix\Main\Diag\Helper::getBackTrace(6, DEBUG_BACKTRACE_IGNORE_ARGS, 3)
    ]
);
```