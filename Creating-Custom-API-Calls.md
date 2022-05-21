The Instagram Graph API PHP SDK allows for fully customizable request so you can create any call from scratch. There are a few ways you can go about creating an api call from scratch.

## Custom API Calls
### Structure
```php
// first we have to instantiate the core Instagram class with our access token
$instagram = new Instagram\Instagram( array(
    'access_token' => '<ACCESS_TOKEN>'
) );

/**
 * Here we are making our request to instagram and specify the endpoint along with our custom params.
 * There is a custom function for get, post, and delete.
 *     $instagram->get()
 *     $instagram->post()
 *     $instagram->delete()
 *
 * Here is the skeleton for the customized call.
 */
$response = $instagram->method( array(
    'endpoint' => '/<ENDPOINT>',
    'params' => array( // query params key/values must match what Instagram Graph API is expecting for the endpoint
        '<KEY>' => '<VALUE>',
        '<KEY>' => '<VALUE>',
        // ...
    )
) );
```

### Example Business Discovery
```php
// first we have to instantiate the core Instagram class
$instagram = new Instagram\Instagram( array(
    'access_token' => '<ACCESS_TOKEN>'
) );

// here we are making our get request and specify the endpoint along with our custom params
$businessDiscovery = $instagram->get( array(
    'endpoint' => '/<IG_USER_ID>', // endpoint must match what the 
    'params' => array(
        'fields' => 'business_discovery.username(<USERNAME>){username,website}'
    )
) );
```