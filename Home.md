# Bootstrap 4 forms for Laravel 5/6

This is a package for creating Bootstrap 4 styled form elements in Laravel 5/6.

## Features

-   Labels
-   Error messages
-   Bootstrap 4 markup and classes (including state, colors, and sizes)
-   Error validation messages
-   Form fill (using Model instance, array or after form submission when a validation error occurs)
-   Internationalization
-   Add parameters using php chaining approach
-   Zero dependences (no Laravel Collective dependency)

## Introduction

### Before

```html
<div class="form-group">
    <label for="username">Username</label>
    <input
        type="text"
        class="form-control @if($errors->has('username')) is-invalid @endif "
        id="username"
        value="{{old('username', $username)}}"
    />
    @if($errors->has('username'))
    <div class="invalid-feedback">{{$errors->first('username')}}</div>
    @endif
</div>
```

### After

```php
Form::text('username', 'Username')
```