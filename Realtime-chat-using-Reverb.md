# Install Laravel Project -  [Laravel docs Reference Link](https://laravel.com/docs/13.x/reverb)


``` 
composer create-project laravel/laravel live-chat
cd live-chat
```

* Install Authentication (Simple Login)
     ```
        composer require laravel/breeze --dev
        php artisan breeze:install
        npm install && npm run dev
        php artisan migrate 
     ```

* Install Laravel Reverb

       php artisan install:broadcasting
       Then install Reverb:
       composer require laravel/reverb
       php artisan reverb:install

* Configure .env
   ```
    BROADCAST_CONNECTION=reverb
    QUEUE_CONNECTION=sync
    REVERB_APP_ID=129399
    REVERB_APP_KEY=app_key
    REVERB_APP_SECRET=app_secret
    REVERB_HOST=localhost.test
    REVERB_PORT=8080
    REVERB_SCHEME=http
   VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
   VITE_REVERB_HOST="${REVERB_HOST}"
   VITE_REVERB_PORT="${REVERB_PORT}"
   VITE_REVERB_SCHEME="${REVERB_SCHEME}"
   PUSHER_HOST=localhost.test
   PUSHER_PORT=8080
   PUSHER_SCHEME=http   
  ```

 * Run Reverb Server
      
     `php artisan reverb:start ==>  Keep this running.`

      `config/reverb.php  ==> apps' => [
    [
        'app_id' => 'my-app-id',
        'allowed_origins' => ['laravel.com'],
        // ...
    ]
]` 

#  Create Chat Tables

## Messages Table

```bash id="p8"
php artisan make:model Message -m
```

Migration:

```php id="p9"
Schema::create('messages', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id');
    $table->text('message');
    $table->timestamps();
});
```

Run:

```bash id="p10"
php artisan migrate
```

---

#  Create Event (Realtime Message)

```bash id="p11"
php artisan make:event MessageSent
```

Edit event:

```php id="p12"
use Illuminate\Broadcasting\Channel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;

class MessageSent implements ShouldBroadcast
{
    public $message;
    public $user;

    public function __construct($message, $user)
    {
        $this->message = $message;
        $this->user = $user;
    }

    public function broadcastOn()
    {
        return new Channel('chat');
    }
}
```

---

#  Create Controller

```bash id="p13"
php artisan make:controller ChatController
```

---

## ChatController.php

```php id="p14"
use App\Models\Message;
use App\Events\MessageSent;
use Illuminate\Http\Request;

class ChatController extends Controller
{
    public function send(Request $request)
    {
        $msg = Message::create([
            'user_id' => auth()->id(),
            'message' => $request->message
        ]);

        broadcast(new MessageSent($msg, auth()->user()))->toOthers();

        return response()->json($msg);
    }

    public function fetch()
    {
        return Message::with('user')->get();
    }
}
```

---

#  Routes

```php id="p15"
use App\Http\Controllers\ChatController;

Route::middleware('auth')->group(function () {
    Route::get('/chat', function () {
        return view('chat');
    });

    Route::post('/send', [ChatController::class, 'send']);
    Route::get('/messages', [ChatController::class, 'fetch']);
});
```

---

# Message Model Relationship

```php id="p16"
public function user()
{
    return $this->belongsTo(User::class);
}
```

#  Important Notes Need to check  

 `config/reverb.php `
 `config/boradcasting.php`
 ` .env`

**boostrap.js** 

`import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',

    key: import.meta.env.VITE_REVERB_APP_KEY,

    wsHost: import.meta.env.VITE_REVERB_HOST,

    wsPort: Number(import.meta.env.VITE_REVERB_PORT),

    wssPort: Number(import.meta.env.VITE_REVERB_PORT),

    forceTLS:   false,
     enabledTransports: ['ws', 'wss'],
    authEndpoint: '/broadcasting/auth',
    withCredentials: true,
});`

`channels.php`

```
<?php

use App\Models\Conversation;
// use App\Models\Ticket;
use Illuminate\Support\Facades\Broadcast;

Broadcast::channel('App.Models.User.{id}', function ($user, $id) {
    return (int) $user->id === (int) $id;
});

Broadcast::channel('user_message.{conversationId}', function ($user, $conversationId) {
    return \App\Models\Conversation::where('id', $conversationId)
        ->where(function ($q) use ($user) {
            $q->where('student_id', $user->id)
              ->orWhere('trainer_id', $user->id);
        })
        ->exists();
});
```



`Broadcast::channel('user_notification.{userId}', function ($user, $userId) {
    return (int)$user->id === (int)$userId;
});`



 
