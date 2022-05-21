# Page
Get the Instagram user connected to a facebook page.

### Usage
```php
use Instagram\Page\Page;

$config = array( // instantiation config params
    'page_id' => '<FACEBOOK_PAGE_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// get page info            
$page = ( new Page( $config ) )->getSelf();
```
