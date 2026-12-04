Fogalmak:
    - modell: adatbázis rekordjait és kapcsolatait képviseli a php kódban
    - seeder: példaadatokat hoz létre
    - auth és sanctum: regisztráció, bejelentkezés, és tokenhitelesítés
    - middleware: http kérést ellenőrzi, mielőtt az eljutna a controllerhez
    - policy: egy modellhez tartozó jogosultsági szabályokat határoz meg
    - controller: feldolgozza a kérést és választ ad
    - route: az URL és a http metódust a controller-művelethez rendeli

A modell felépítése
    - use-ok
    - fillable: azok a mezők, amiket az adatfelvétel során mi akarunk módosítani
    - hidden: rest API által készített json-ben nem akarunk visszaadni
    - castolások: adott mezőhöz forduláskor mindig végrehajtandó típusmódosítások
    - kapcsolatok: egy a többhöz-nél hasMany és belongsTo

<
User model:
<?php

namespace App\Models;

// use Illuminate\Contracts\Auth\MustVerifyEmail;
use Database\Factories\UserFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    /** @use HasFactory<UserFactory> */
    use HasFactory, Notifiable;

    /**
     * The attributes that are mass assignable.
     *
     * @var list<string>
     */
    protected $fillable = [
        'name',
        'email',
        'password',
    ];

    /**
     * The attributes that should be hidden for serialization.
     *
     * @var list<string>
     */
    protected $hidden = [
        'password',
        'remember_token',
    ];

    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
        ];
    }

    public function todos(): HasMany
    {
        return $this->hasMany(Todo::class);
    }

    public function isAdmin(): bool{
        return $this->role == 'admin';
    }
}


Todo model:
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Todo extends Model
{
    protected $fillable = [
        'user_id',
        'title',
        'description',
        'completed',
    ];

    protected $casts = [
        'completed' => 'boolean',
    ];

    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
>

Seederelés/Seederek:
    - Én állítom elő a mezőértékeket, nem pedig magától
    - Factory: Nem én állítom elő, hanem egy gyár, és ez megy az adatbázisba
    - Seederelés: 2 opció: amikor én töltöm fel, és amikor meghívom a factoryt (xyFactory.php)

    `php artisan make:seeder UserSeeder`
    `php artisan make:seeder TodoSeeder`