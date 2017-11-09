To submit form you have to pass request to form using `handleRequest` 

```php
// Get request object
$request = mf_get_request();

// Handle request
$form->handleRequest( $request );
```

`handleRequest` will automatically detect if form was sent. You can check it using `isSubmitted` method.

```php

// Get request object
$request = mf_get_request();

// Handle request
$form->handleRequest( $request );

if( $form->isSubmitted() ) {
    // Get form data
    $data = $form->getData();

    // Perform action with form data
}
```

Do not execute `handleRequest` before `createView`. Otherwise built in Symfony framework events will not be properly applied to the view.

Read Symfony [handling form submissions](https://symfony.com/doc/current/forms.html#handling-form-submissions) documentation to learn more.
