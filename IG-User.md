Represents as Instagram business or creator account.

### Code
```php
use Instagram\User\User;

$config = array( // instantiation config params
    'user_id' => '<USER_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate user for use
$user = new User( $config );

// get user info
$userInfo = $user->getSelf();
```