Get posts a user has been tagged in.

### Code
```php
use Instagram\User\Tags;
use Instagram\Request\Params;

$config = array( // instantiation config params
    'user_id' => '<USER_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instatiate tags for use
$tags = new Tags( $config );

// get posts user is tagged in
$userTags = $tags->getSelf();

if ( $tags->pagingNextLink ) { // get next page
    $nextPage = $tags->getPage( Params::NEXT );
}

if ( $tags->pagingPreviousLink ) { // get prev page
    $prevPage = $tags->getPage( Params::PREV );
}
```