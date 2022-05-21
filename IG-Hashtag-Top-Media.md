Get the most popular posts for a hashtag.

### Code
```php
use Instagram\Hashtag\TopMedia;
use Instagram\Request\Params;

$config = array( // instantiation config params
    'user_id' => '<USER_ID>',
    'hashtag_id' => '<HASHTAG_ID>', // id of the hashtag
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate top media for the hashtag
$topMedia = new TopMedia( $config );

// top media for a hashtag
$topMediaForHashtag = $topMedia->getSelf();

if ( $topMedia->pagingNextLink ) { // get next page
    $nextPage = $topMedia->getPage( Params::NEXT );
}

if ( $topMedia->pagingPreviousLink ) { // get prev page
    $prevPage = $topMedia->getPage( Params::PREV );
}
```