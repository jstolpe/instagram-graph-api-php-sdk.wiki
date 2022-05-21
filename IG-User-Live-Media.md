Live media for an Instagram user.

### Code
```php
use Instagram\User\LiveMedia;
use Instagram\Request\Params;

$config = array( // instantiation config params
    'user_id' => '<IG_USER_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate live media
$liveMedia = new LiveMedia( $config );

// initial response
$userLiveMedia = $liveMedia->getSelf();

if ( $liveMedia->pagingNextLink ) { // get next page
    $nextPage = $liveMedia->getPage( Params::NEXT );
}

if ( $liveMedia->pagingPreviousLink ) { // get prev page
    $prevPage = $liveMedia->getPage( Params::PREV );
}
```