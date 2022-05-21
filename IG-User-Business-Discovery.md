Get info on other Instagram business and creator accounts.

### Code
```php
use Instagram\User\BusinessDiscovery;
use Instagram\Request\Params;

$config = array( // instantiation config params
    'user_id' => '<IG_USER_ID>',
    'username' => '<USERNAME>', // string of the Instagram account username to get data on
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate business discovery for a user
$businessDiscovery = new BusinessDiscovery( $config );

// initial business discovery
$userBusinessDiscovery = $businessDiscovery->getSelf();

if ( $businessDiscovery->pagingNextLink ) { // get next page
    $nextPage = $businessDiscovery->getPage( Params::NEXT );
}

if ( $businessDiscovery->pagingPreviousLink ) { // get prev page
    $prevPage = $businessDiscovery->getPage( Params::PREV );
}
```