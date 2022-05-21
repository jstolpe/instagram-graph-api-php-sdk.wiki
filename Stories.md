Get stories for an Instagram user.
```php
use Instagram\User\Stories;

$config = array( // instantiation config params
    'user_id' => '<IG_USER_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate stories
$stories = new Stories( $config );

// get stories for a user
$userStories = $stories->getSelf();
```