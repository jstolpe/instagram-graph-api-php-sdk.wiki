Publish an IG container to Instagram.

[YouTube Tutorial - Publish Image](https://www.youtube.com/watch?v=3uXuKgOXhUA&list=PL0glhsZ01I-D_KdzCFklZLYQxwZ9Pug-t&index=8)

[YouTube Tutorial - Publish Video](https://www.youtube.com/watch?v=gyKhpNnt61E&list=PL0glhsZ01I-D_KdzCFklZLYQxwZ9Pug-t&index=9)
```php
use Instagram\User\MediaPublish;

$config = array( // instantiation config params
    'user_id' => '<USER_ID>',
    'access_token' => '<ACCESS_TOKEN>',
);

// instantiate media publish
$mediaPublish = new MediaPublish( $config );

// post our container with its contents to instagram
$publishedPost = $mediaPublish->create( '<CONTAINER_ID>' );
```