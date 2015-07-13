## Usage
You can use it either in your controller or in a view. Here's an simple example for in your Controller

```php
public function index() {

    $email = Auth::user()->email;
    $size = 100; // Optional, you may set a default in the config file
    $gravatar = Gravatar::getImageWithLinkToProfile($email, $size);

    return view('index', compact('gravatar'));
}

```
And in your *index* view you could use it like this

```php
  {!!$gravatar!!}
```

Other methods that are for your disposal are

- `Gravatar::getProfileUrl($email)`
- `Gravatar::getImageUrl($email, $size)`
- `Gravatar::getHash($email)`