These examples assume you already have your database setup and just need to wire up your Models and Controller. 

## Setting up your Model

To access the data you will need a model.

```php
<?php

namespace App\Models;

use LaravelApiBase\Models\ApiModel;

class Todo extends ApiModel
{

    protected $table = 'todos';

    protected $fillable = ['title', 'description'];
}
```

## Setting up Requests for Input Validations

When creating or updating a record, we often need to validate the inputs. Creating a Request object will enable this to
happen behind the scenes.

```php
<?php

namespace App\Http\Requests;

use LaravelApiBase\Http\Requests\ApiRequest;

class TodoRequest extends ApiRequest
{
    /**
     * Determine if the user is authorized to make this request.
     *
     * @return bool
     */
    public function authorize()
    {
        return true;
    }

    /**
     * Get the validation rules that apply to the request.
     *
     * @return array
     */
    public function rules()
    {
        return [
            'title'=>'required|string',
            'description'=>'required|string'
        ];
    }

}

```

## Setting up a JSONResource to format your responses

You can customize the response that comes back to your users by creating a subclass of `LaravelApiBase\Http\Resources\APIResource`

```php

<?php

namespace App\Http\Resources;

use LaravelApiBase\Http\Resources\ApiResource;

class TodoResource extends ApiResource
{
    /**
     * Transform the resource into an array.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return array
     */
    public function toArray($request)
    {
        $url = 'https://via.placeholder.com/150';

        return array_merge(parent::toArray($request), [
            'url' => $url
        ]);
    }
}
```

## Setting up your Controller

By simply specifying the model to use, the controller will infer any resources or request objects needed and use them for 
all your restful endpoints

```php
<?php 

namespace App\Http\Controllers;

use App\Models\Todo;
use LaravelApiBase\Http\Controllers\ApiController;

class TodoController extends ApiController
{
    public function __construct(Todo $todo) {
        parent::__construct($todo);
    }
}
```

## Adding a Route for your Todo endpoint

Once you have everything setup, you can now add a route that will make your resource available. You should potentially add these to
the `routes/api.php` file.

```php

<?php

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

// adds all the basic endpoints for GET, POST, PUT, DELETE as well as `/search` and `/count` endpoints
Route::apiResource('todos', 'TodoController'); 
```
