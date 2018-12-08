```php
<? 
$settings = array(
    'SITE_ID' => SITE_ID,
    'PROTOCOL' => \Bitrix\Main\Context::getCurrent()->getRequest()->isHttps() ? 'https' : 'http',
    'DOMAIN' => $_SERVER['HTTP_HOST'],
);
$sitemap = new \Bitrix\Seo\SitemapFile('sitemap_iblock_'.$arFields['IBLOCK_ID'].'.xml', $settings);
$sitemap->removeEntry($element['DETAIL_PAGE_URL']);
```