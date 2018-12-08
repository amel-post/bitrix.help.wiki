В init.php добавляем следующий код:
```php
\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    'catalog',
    'OnGetDiscountResult',
    array('#ВАШ_КЛАСС#','OnGetUserDiscount')
);
```

В файл где у вас хранятся хэндлеры (функции вызываемые событиями) добавляем код:
```php
public static function OnGetUserDiscount(&$arFields){
    $arFields=array();
}
```

Первый выберет скидки модуля "каталог", это непосредственно скидки в общем понимании. Второй же выберет скидки модуля "интернет магазин", в админке они называются правилами работы с корзиной.
```php
Bitrix\Catalog\DiscountTable::getList();
Bitrix\Sale\Internals\DiscountTable::getList();
```