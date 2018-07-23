Enable oauth services let you define a way for external applications to interact with Tendoo CMS. The support for this is not provided by default. Most of the time, the CSRF projection will apply on th `oauth` and `api` routes. It's then required to disable the CSRF protection on theses routes since Tendoo already implement a API key and a scope based protection.

## Editing the VerifyCsrfToken middleware
He is how the middleware should look like : 

```php
namespace App\Http\Middleware;

use Illuminate\Foundation\Http\Middleware\VerifyCsrfToken as Middleware;

class VerifyCsrfToken extends Middleware
{
    /**
     * The URIs that should be excluded from CSRF verification.
     *
     * @var array
     */
    protected $except = [
        'oauth/*',
        'api/*',
    ];
}

```