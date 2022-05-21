Get social metrics for an Instagram user.

### Code
```php
use Instagram\User\Insights;
use Instagram\Request\Params;

$config = array( // instantiation config params
    'user_id' => '<IG_USER_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate insights for use
$insights = new Insights( $config );

// initial response
$userInsights = $insights->getSelf();
```