Represents an Instagram media post.
## Getting a Media Post
Get data on a specific users media post.
### Code
```php
use Instagram\Media\Media;

$config = array( // instantiation config params
    'user_id' => '<IG_USER_ID>,
    'media_id' => '<MEDIA_ID>', // id of post to get data on
    'access_token' => '<ACCESS_TOKEN>',
);

// instaniate media
$media = new Media( $config );

// get info on media post
$mediaInfo = $media->getSelf();
```

## Enable/Disable Comments on Media Post
Enable or disable comments on a users media post.
### Code
```php
use Instagram\Media\Media;

$config = array( // instantiation config params
    'user_id' => '<IG_USER_ID>,
    'media_id' => '<MEDIA_ID>', // id of post to enable or disable comments
    'access_token' => '<ACCESS_TOKEN>',
);

// instaniate media
$media = new Media( $config );

// set comments enabled to true or false
$media->setCommentsEnabled( '<BOOLEAN>' ); 
```
