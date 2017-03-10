# Description
We are going to create a simple CREATE, READ, UPDATE, and DELETE - CRUD application. It's used to manage Users account. 
The User table has structure:

![User table](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/UserTable.JPG)

Output application:

![CRUD Application](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/CRUDApp.JPG)

# Assumption
We have Laravel project and development environments. There are authentication feature that was created automatically by command `php artisan make:auth` and the database with User table was migrated by commmand `php artisan migrate`.

# Laravel RESTful API
## Add User model
Create `/app/Model/User.php` file with content

```php
namespace App\Model;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $fillable = array('id', 'name', 'email', 'created_at','updated_at');
    protected $hidden = [
        'password'
    ];
}
```
## Add User controller
Create `/app/Http/Controllers/UserController.php` file with content

```php
namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\Http\Request;
use App\Http\Requests;
use App\Model\User;
use App\Http\Controllers\Controller;

class UserController extends Controller {
    const PASSWORD_DEFAULT = '12345678';

    public function index($id = null) {
        if ($id == null) {
            return User::orderBy('id', 'asc')->get();
        } else {
            return $this->show($id);
        }
//        $users = DB::table('users')->paginate(2);
//        return view('user', ['users' => $users]);
    }

    public function show($id) {
        return User::find($id)->get();
    }

    /**
     * Store a newly created resource in storage.
     *
     * @param  Request  $request
     * @return Response
     */
    public function store(Request $request) {
        $user = new User;

        $user->name = $request->input('name');
        $user->email = $request->input('email');
        $user->password = bcrypt(PASSWORD_DEFAULT);
        $user->save();

        return 'User record successfully created with id ' . $user->id;
    }

    /**
     * Update the specified resource in storage.
     *
     * @param  Request  $request
     * @param  int  $id
     * @return Response
     */
    public function update(Request $request, $id) {
        $user = User::find($id);

        $user->name = $request->input('name');
        $user->email = $request->input('email');
        // updated_at will be edited automatically
        $user->update();

        return "Sucess updating user #" . $user->id;
    }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return Response
     */
    public function destroy($id) {
        $user = User::find($id);
        $user->delete();

        return "User record successfully deleted #" . $id;
    }
}
```
## Define Routes to RESTful API
Update routes in `/routes/web.php`

```php
Route::get('/user', function() { return View::make("user"); });
Route::get('/api/v1/user/{id?}', 'UserController@index');
Route::post('/api/v1/user', 'UserController@store');
Route::post('/api/v1/user/{id}', 'UserController@update');
Route::delete('/api/v1/user/{id}', 'UserController@destroy');
```