# AI Connect in Laravel (Blade)

Add the AI Connect chat to a Laravel site with the Web Components build. No
npm build step is needed: one script tag in your shared Blade layout and one
element where the chat should appear. The chat answers on each visitor's own
AI account, so your site holds no provider key and pays nothing per answer.

## 1. Get a site key

Create a site key for your domain (see "The site key" in the root README),
then keep it in `.env` instead of hard-coding it in Blade:

```dotenv
TENSORPASS_SITE_KEY=tpk_...
```

Expose it through config so Blade never reads `env()` directly (which breaks
once config is cached):

```php
// config/services.php
'tensorpass' => [
    'site_key' => env('TENSORPASS_SITE_KEY'),
],
```

## 2. Add the chat to your layout

In your shared layout, for example `resources/views/layouts/app.blade.php`,
before `</body>`:

```blade
@if (config('services.tensorpass.site_key'))
    <script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js"
        data-site-key="{{ config('services.tensorpass.site_key') }}" defer></script>
    <aiconnect-chat variant="popup" system="You answer questions about this site."></aiconnect-chat>
@endif
```

The `@if` keeps local and staging environments without a key free of a broken
chat. Add the `mcp` attribute only when your site really serves an MCP
endpoint (next section): an address with no MCP server behind it fails every
question.

## 3. Let the chat read your data (optional MCP endpoint)

To let answers use your own data, expose a small read-only MCP endpoint and
point the element at it:

```blade
<aiconnect-chat variant="popup" mcp="/api/mcp"
    system="You answer questions about this site and its products."></aiconnect-chat>
```

```php
// routes/api.php
use App\Http\Controllers\McpController;

Route::post('/mcp', McpController::class);
```

Keep the tools behind that endpoint read-only and public-safe: a catalog or
docs search is a good first tool. Anything that needs a signed-in user, an
order, or a payment belongs in your normal authenticated pages, not in a tool
the visitor's model can call. The `api` route group is stateless, so no CSRF
token is involved; if you mount the endpoint in `routes/web.php` instead,
exclude that one URI from CSRF verification and treat it as public.

## 4. Publish the domain line for Explore

So the TensorPass app's Explore list can find your site, publish the key line
at `https://<domain>/.well-known/tensorpass-site.txt`. In Laravel that is a
static file at `public/.well-known/tensorpass-site.txt`:

```text
tensorpass-key=tpk_...
```

Check it after deploying:

```bash
curl https://<domain>/.well-known/tensorpass-site.txt
```

## Support checklist

- Chat does not appear: check the key is set in the deployed `.env`, config
  cache was rebuilt (`php artisan config:cache`), and the layout actually
  renders the `@if` block.
- Every question fails: the `mcp` attribute points at an address with no MCP
  server behind it. Remove it, or fix the endpoint.
- Site shows "Waiting for the domain": the `.well-known` file is missing,
  blocked by a redirect, or carries a different key than the page.
