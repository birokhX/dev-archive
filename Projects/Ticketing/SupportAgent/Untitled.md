 امروز میخوام خودم سیستم پشتیان رو پیاده کنم خیلی از بخش هارو مثل ورود و middleware , Gaurd ,....
 چون مدیر با کمک هوش مصنوعی ایجاد کردم

## اول: مدل و جدول

### جدول
`2026_11_08_052618_create_support_agents_table.php`
```php
$table->id();
$table->foreignId('created_by_admin')->nullable()->constrained('admins')->nullOnDelete();
// $table->foreignId('invited_by_admin_id')->nullable()->constrained('admins')->nullOnDelete();
$table->string('first_name', 100);
$table->string('last_name', 100);
$table->string('email')->unique();
$table->string('mobile')->unique()->nullable();
$table->string('password');
$table->boolean('is_active')->default(true);
$table->string('avatar_path')->nullable();
// $table->string('status', 20)->default('invited');
$table->timestamp('email_verified_at')->nullable();
$table->rememberToken();
// $table->timestamp('invitation_accepted_at')->nullable();
$table->timestamp('last_login_at')->nullable();
$table->timestamps();
$table->softDeletes();
$table->index(['status', 'created_at']);
```

### مدل `SupportAgent`

```php
<?php

namespace App\Models;

use Illuminate\Console\Attributes\Hidden;
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\SoftDeletes;
use Override;

#[Fillable(['first_name', 'last_name', 'email', 'password', 'avatar_path'])]
#[Hidden(['password', 'remember_token'])]
class SupportAgent extends Model
{
    use SoftDeletes;

    #[Override]
    protected function casts()
    {
        return [
            'password' => 'hashed',
            'email_verfied_at' => 'datetime',
            'last_login_at' => 'datetime',
            'is_active' => 'boolean'
        ];
    }
    public function admin(): BelongsTo
    {
        return $this->belongsTo(Admin::class);
    }
}
```
## دوم: تنظیم Guard , Provider

