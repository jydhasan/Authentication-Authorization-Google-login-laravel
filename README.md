<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/35085e51-0a7a-4199-914e-8a042f28f808" />

[Claude link](https://claude.ai/share/93dcb020-052e-4d42-8ee6-850dd25c0c1d)
# Laravel 12 + Breeze + Google Sign-in

A Laravel 12 project with Breeze authentication scaffolding and Google OAuth (Sign in with Google) integration using Laravel Socialite.

## Requirements

- PHP 8.3+
- Composer
- Node.js & npm
- MySQL
- A Google Cloud project with OAuth 2.0 credentials

## 1. Clone the repository

```bash
git clone <your-repo-url>
cd <project-folder>
```

## 2. Install PHP dependencies

```bash
composer install
```

## 3. Environment setup

```bash
cp .env.example .env
php artisan key:generate
```

Update your `.env` database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=your_password
```

## 4. Install Laravel Breeze

```bash
composer require laravel/breeze --dev
php artisan breeze:install
```

Choose your preferred stack when prompted (Blade, React, Vue, or API).

```bash
npm install && npm run dev
```

## 5. Install Laravel Socialite (Google Sign-in)

```bash
composer require laravel/socialite
```

## 6. Set up Google OAuth credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Create (or select) a project → **Create Credentials → OAuth Client ID**
3. Application type: **Web application**
4. Add these under **Authorized JavaScript origins**:
   ```
   http://localhost:8000
   ```
5. Add this under **Authorized redirect URIs** (no trailing slash):
   ```
   http://localhost:8000/auth/google/callback
   ```
6. Save, and copy your **Client ID** and **Client Secret**

## 7. Add Google credentials to `.env`

```env
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
GOOGLE_REDIRECT_URI=http://localhost:8000/auth/google/callback
```

## 8. Register Google service in `config/services.php`

```php
'google' => [
    'client_id' => env('GOOGLE_CLIENT_ID'),
    'client_secret' => env('GOOGLE_CLIENT_SECRET'),
    'redirect' => env('GOOGLE_REDIRECT_URI'),
],
```

## 9. Add routes (`routes/web.php`)

```php
use App\Http\Controllers\Auth\GoogleController;

Route::get('auth/google', [GoogleController::class, 'redirect'])->name('auth.google');
Route::get('auth/google/callback', [GoogleController::class, 'callback']);
```

## 10. Create the Google controller

```bash
php artisan make:controller Auth/GoogleController
```

`app/Http/Controllers/Auth/GoogleController.php`:

```php
<?php

namespace App\Http\Controllers\Auth;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Str;
use Laravel\Socialite\Facades\Socialite;

class GoogleController extends Controller
{
    public function redirect()
    {
        return Socialite::driver('google')->redirect();
    }

    public function callback()
    {
        $googleUser = Socialite::driver('google')->user();

        $user = User::updateOrCreate(
            ['email' => $googleUser->getEmail()],
            [
                'name' => $googleUser->getName(),
                'google_id' => $googleUser->getId(),
                'password' => bcrypt(Str::random(24)),
            ]
        );

        Auth::login($user);

        return redirect('/dashboard');
    }
}
```

## 11. Add `google_id` column to the users table

```bash
php artisan make:migration add_google_id_to_users_table --table=users
```

Edit the generated migration file:

```php
public function up(): void
{
    if (!Schema::hasColumn('users', 'google_id')) {
        Schema::table('users', function (Blueprint $table) {
            $table->string('google_id')->nullable()->after('email');
        });
    }
}

public function down(): void
{
    Schema::table('users', function (Blueprint $table) {
        $table->dropColumn('google_id');
    });
}
```

## 12. Add `google_id` to fillable in the User model

`app/Models/User.php`:

```php
protected $fillable = [
    'name',
    'email',
    'password',
    'google_id',
];
```

## 13. Run migrations

```bash
php artisan migrate
```

## 14. Add the Google Sign-in button

In `resources/views/auth/login.blade.php` (or your login page):

```blade
<a href="{{ route('auth.google') }}" class="btn btn-outline-danger">
    Sign in with Google
</a>
```

## 15. Fix local SSL certificate issue (Windows/XAMPP only)

If you get a `cURL error 60: SSL certificate ... unable to get local issuer certificate` error:

1. Download [cacert.pem](https://curl.se/ca/cacert.pem) and save it somewhere permanent, e.g. `C:\php\cacert.pem`
2. Find your active `php.ini`:
   ```bash
   php --ini
   ```
3. Add these lines to that `php.ini`:
   ```ini
   curl.cainfo = "C:\php\cacert.pem"
   openssl.cafile = "C:\php\cacert.pem"
   ```
4. Restart the PHP server.

## 16. Run the project

```bash
php artisan serve
```

Visit `http://localhost:8000/auth/google` to test Google Sign-in.

## Notes

- Keep `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` out of version control — make sure `.env` is in `.gitignore`.
- When deploying to production, add your production domain and callback URL to the Google Cloud Console credentials as well.
- If config changes don't seem to apply, run:
  ```bash
  php artisan config:clear
  php artisan cache:clear
  php artisan route:clear
  php artisan view:clear
  ```
