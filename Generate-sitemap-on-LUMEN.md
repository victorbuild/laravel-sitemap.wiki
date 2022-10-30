
Example: How to generate sitemap file on Lumen

Then create a helper with the following code and add it to your composer autoload or alternatively just add it to `bootstrap/app.php`:

```php
<?php

if (!function_exists('config_path'))
{
    /**
     * Get the configuration path.
     *
     * @param  string $path
     * @return string
     */
    function config_path($path = '')
    {
        return app()->basePath() . '/config' . ($path ? '/' . $path : $path);
    }
}

if (!function_exists('public_path'))
{
    /**
     * Get the public path.
     *
     * @param  string $path
     * @return string
     */
    function public_path($path = '')
    {
        return app()->basePath() . '/public' . ($path ? '/' . $path : $path);
    }
}
```

Make sure you have `$app->withFacades();` uncommented in your `bootstrap/app.php`

Add the following code to the Container Bindings section of your `bootstrap/app.php`

```php
$app->singleton(
    Illuminate\Contracts\Routing\ResponseFactory::class,
    Illuminate\Routing\ResponseFactory::class
);
```

Also in the `bootstrap/app.php`, add the following: `$app->register(Roumen\Sitemap\SitemapServiceProvider::class);`

Create a file called `sitemap.php` within your `config` folder containing:

```php
<?php

/* Simple configuration file for Laravel Sitemap package */
return [
	'use_cache'			=> 	false,
	'cache_key'			=> 	'laravel-sitemap.' . config('app.url'),
	'cache_duration'	=> 	3600,
	'escaping'			=> 	true,
	'use_limit_size'	=> 	false,
	'max_size'			=> 	null,
	'use_styles'		=> 	true,
	'styles_location'	=> 	null,
];
```
Finally, add the following to your `routes/web.php`
