## Installation
First you'll need to pull in the package via composer

```js
"require": {
    "jejje/gravatar": "dev-master"
}
```
And in your `app/config/app.php` you'll need to add the Service Provider.

```php
'providers' => [
    'Jejje\Gravatar\GravatarServiceProvider::class'
];
```