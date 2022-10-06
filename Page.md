Get the Instagram user connected to a facebook page.

[YouTube Tutorial](https://www.youtube.com/watch?v=Ry9UG_SfUS0&list=PL0glhsZ01I-D_KdzCFklZLYQxwZ9Pug-t&index=4)
```php
use Instagram\Page\Page;

$config = array( // instantiation config params
    'page_id' => '<FACEBOOK_PAGE_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate page        
$page = new Page( $config );

// get info
$pageInfo = $page->getSelf();
```
