# Pro Plugin Architecture

Presto Player Pro (`presto-player-pro`) is a standalone WordPress plugin that extends the free plugin without modifying its code.

---

## Bootstrap Flow

```
presto-player-pro.php
  ├─ define PRESTO_PLAYER_PRO_PLUGIN_FILE
  ├─ define PRESTO_PLAYER_PRO_PLUGIN_URL
  ├─ define PRESTO_PLAYER_PRO_PLUGIN_DIR
  ├─ require vendor/autoload.php
  └─ (new Plugin())->bootstrap()
       ├─ Validate core plugin version >= 1.1.0
       ├─ Check license (if licensing build)
       └─ add_filter('presto_player_pro_components', [$this, 'components'])
            └─ Returns array from inc/config/app.php
```

The core plugin applies the `presto_player_pro_components` filter inside `Controller::run()` before instantiating components. This means Pro classes go through the same DI container and `register()` lifecycle as core classes.

---

## Namespace and Autoloading

- Namespace: `PrestoPlayer\Pro\`
- PSR-4 root: `presto-player-pro/inc/`
- Composer autoload configured in `presto-player-pro/composer.json`

---

## Version Compatibility Check

On `bootstrap()`, the Pro plugin validates:

```php
// Core must be >= 1.1.0
if ( ! class_exists('PrestoPlayer\Plugin') || ! version_compare(Plugin::version(), '1.1.0', '>=') ) {
    // show admin notice, bail
}
```

If the core plugin is too old (or not active), Pro shows an admin notice and does not load its components.

---

## License System

Pro includes a licensing service under `Services/License/` that handles activation, validation, and automatic updates against the Presto Player store. The internal activation protocol, endpoints, and build-time details are not documented publicly. From an extension author's perspective, licensing is transparent — it gates updates only and does not affect the hooks, filters, or REST surface described elsewhere in this wiki.

---

## Directory Structure

```
presto-player-pro/
├─ presto-player-pro.php        # Entry point
├─ inc/
│   ├─ Plugin.php               # Bootstrap class
│   ├─ config/app.php           # Component registry
│   ├─ Blocks/
│   │   ├─ BunnyCDNBlock.php    # Bunny stream block
│   │   └─ PlaylistBlock.php    # Playlist block
│   ├─ Contracts/
│   │   └─ EmailProviderInterface.php
│   ├─ Controllers/             # Bunny stream orchestrators
│   │   ├─ BunnyStreamController.php
│   │   ├─ BunnyVideoLibraryController.php
│   │   ├─ BunnyVideosController.php
│   │   ├─ BunnyCollectionsController.php
│   │   └─ BunnyPullZoneController.php
│   ├─ Libraries/               # API client wrappers
│   │   ├─ BunnyApiRequest.php
│   │   ├─ BunnyVideoApiRequest.php
│   │   └─ [ProviderRequest].php (per email provider)
│   ├─ Models/
│   │   ├─ Bunny/               # Bunny settings models
│   │   │   ├─ Account.php
│   │   │   ├─ PullZone.php
│   │   │   ├─ StorageZone.php
│   │   │   └─ Collection.php
│   │   ├─ LicensedProduct.php
│   │   └─ Visit.php
│   ├─ Services/
│   │   ├─ API/                 # REST controllers
│   │   ├─ Bunny/               # BunnyService + CDN/Storage requests
│   │   ├─ License/             # License management
│   │   ├─ ActiveCampaign/
│   │   ├─ Mailchimp/
│   │   ├─ MailerLite/
│   │   ├─ FluentCRM/
│   │   ├─ Webhooks/
│   │   ├─ EmailCollection/
│   │   ├─ Settings.php
│   │   ├─ Visits.php
│   │   ├─ Translation.php
│   │   ├─ GoogleAnalytics.php
│   │   ├─ EmailExport.php
│   │   └─ CoreInstaller.php
│   └─ Support/                 # Base classes and utilities
├─ composer.json
├─ gulpfile.js
└─ package.json
```

---

## Settings Model Pattern

All Bunny configuration models extend `SettingModel` and implement `ArrayAccess`:

```php
class PullZone extends SettingModel {
    protected $option_name = 'presto_player_bunny_pull_zone';
    protected $fillable    = ['id', 'name', 'url', 'token_auth_key'];
}
```

Methods: `get($key)`, `update($data)`, `delete()`, `getFillableSchema()`

Data is stored in `wp_options`. The `ArrayAccess` interface allows array-style access: `$pullZone['url']`.

---

## Core Integration Filters Used by Pro

| Filter | Pro Usage |
|--------|-----------|
| `presto_player_pro_components` | Registers all pro components |
| `presto_player/block/default_attributes` | BunnyCDN injects signed URL attrs |
| `presto_player/component/attributes` | BunnyCDN injects runtime player config |
| `presto_player_rest_prepared_response_item` | BunnyService signs video URLs in API responses |
| `presto_player_admin_block_script_options` | BunnyService injects Bunny JS vars |
| `presto_player/pro/forms/save` | All email providers listen for email gate submissions |
| `presto_player_videos_created/updated` | BunnyService syncs user video meta |

---

## Related Pages

- [Architecture-Overview](Architecture-Overview)
- [BunnyCDN-Integration](BunnyCDN-Integration)
- [Email-Providers](Email-Providers)
- [Settings-Reference](Settings-Reference)
