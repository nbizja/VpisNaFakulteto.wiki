Template za flash sporočilo je v datoteki resources/views/flash_message.blade.php


V vaš template nekam vključite @include('flash_message').
V kontrolerju vrnite:

`
return ...   ->with(['status' => (danger, success, info ali warning, 'message' => 'Sporočilo, ki se bo izpisalo']);
`

Delujič primer se nahaja v AuthController in login.blade.php.