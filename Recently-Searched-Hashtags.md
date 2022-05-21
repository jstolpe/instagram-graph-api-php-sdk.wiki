Get hashtags a user has recently searched.

### Code
```php
use Instagram\User\RecentlySearchedHashtags;

$config = array( // instantiation config params
    'user_id' => '<IG_USER_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate recently searched hashtags
$recentlySearchedHashtags = new RecentlySearchedHashtags( $config );

// get the users recently searched hashtags
$usersRecentlySearchedHashtags = $recentlySearchedHashtags->getSelf();
```