## Create a controller CookieConsentController:
```php
php
namespace App\Http\Controllers\Api;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cookie;

class CookieConsentController
{
public function store(Request $request)
{
$preferences = $request->input('preferences'); // e.g. {analytics: true, marketing: false}
Cookie::queue('mamabot_consent', json_encode($preferences), 60*24*365); // 1 year
return response()->json(['status' => 'saved']);
}

    public function get()
    {
        $consent = Cookie::get('mamabot_consent');
        return response()->json(['preferences' => json_decode($consent, true)]);
    }
}
```

Routes in routes/api.php:

```php
php
Route::post('/cookie-consent', [CookieConsentController::class, 'store']);
Route::get('/cookie-consent', [CookieConsentController::class, 'get']);
```
✅ React Side (Frontend)

1. Axios Setup with Cookies
   javascript
   import axios from 'axios';

```javascript

const api = axios.create({
baseURL: 'http://localhost:8000/api',
withCredentials: true, // important for cookies
});

export default api;

```

2. Save Consent
  ```javascript
   function saveConsent(preferences) {
   api.post('/cookie-consent', { preferences })
   .then(res => console.log(res.data))
   .catch(err => console.error(err));
   }
   ```
3. Read Consent
   ```javascript
   function getConsent() {
   api.get('/cookie-consent')
   .then(res => console.log(res.data.preferences))
   .catch(err => console.error(err));
   }
   ```
4. UI Integration
   Show your cookie banner (like the German/English text you drafted).

On “Save Selection,” call saveConsent(preferences).

On page load, call getConsent() to check user’s choices and adjust analytics/marketing scripts accordingly.

