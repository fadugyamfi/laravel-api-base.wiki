Most laravel applications have a `User` model that is used both for configuring Authentication and handling general user data management. To configure your `User` model to take advantage of the base `ApiModel` functionality, you must implement the `CommonModel` interface and use the `CommonFunctions` trait to get the full functionality directly.

```php
<?php

namespace App\Models;

use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;
use LaravelApiBase\Models\CommonFunctions;
use LaravelApiBase\Models\CommonModel;

class User extends Authenticatable implements CommonModel, JWTSubject
{

    use Notifiable, CommonFunctions;

}
```

Once implemented, your model will work for both authentication and user data queries seamlessly.
