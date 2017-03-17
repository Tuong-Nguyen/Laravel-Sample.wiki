## Form validation

A class which validates the request:
- Authorize
- Validate

Separating the controller code from its request validation

* Create a form validation class

```php
class CreateNewsArtisan extends FormRequest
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
            'title' => 'required|min:3',
            'content' => ['required|min:10'],
            'published_date' => ['date']
        ];
    }
}
```
* Inject the Request to the method

```php
    public function store(CreateNewsArtisan $request)
    {
        NewsArticle::create($request->all());

        return redirect('newsarticle');
    }
```

* Workflow:
- The request is authorized then validated
- If it passed, the controller method is executed.
- If not, it redirects to previous page.

## Controller Validation

Controller has validate method

```php
    public function store(Request $request)
    {
        $this->validate($request, ['title' => 'required', 'content' => 'required']);
        
        NewsArticle::create($request->all());

        return redirect('newsarticle');
    }
```

## Display errors

View has default variable $errors. It can be used for displaying error

```
    @if ($errors->any())
        <ul class="alert alert-danger">
            @foreach($errors->all() as $error)
                <li> {{ $error }}</li>
            @endforeach
        </ul>
    @endif
```