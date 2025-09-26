```php

$namespace = "CatalogImport";
$libDir = __DIR__ . '/../CatalogImport';
\Bitrix\Main\Loader::registerAutoLoadClasses(
    null, 
    getClassesMap($libDir, $namespace)
);

function getClassesMap($dir, $namespace) 
{
    $map = [];
    $iterator = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($dir));
    
    foreach ($iterator as $file) {
        if ($file->isFile() && $file->getExtension() === 'php') {
            $relativePath = str_replace($dir, '', $file->getPathname());
            $className = $namespace . str_replace('/', '\\', substr($relativePath, 0, -4));
            $map[$className] = '/local/CatalogImport' . $relativePath;
        }
    }
    
    return $map;
}
```