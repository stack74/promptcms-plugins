# Contributing a Plugin

## Plugin Manifest (`plugin.json`)

Every plugin must include a `plugin.json` in its root:

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What this plugin does",
  "author": "your-github-username",
  "shortcodes": [
    {
      "tag": "my-shortcode",
      "description": "Description for the AI agent",
      "attributes": {
        "attr_name": "Description of this attribute"
      },
      "handler": "MyShortcodeHandler",
      "example": "[my-shortcode attr_name=\"value\"]"
    }
  ],
  "routes": "routes/web.php",
  "views": "views",
  "migrations": "migrations",
  "requires_php": "^8.3"
}
```

## Shortcode Handler

Handlers must implement `App\Contracts\ShortcodeHandler`:

```php
<?php

use App\Contracts\ShortcodeHandler;

class MyShortcodeHandler implements ShortcodeHandler
{
    public function render(array $attributes, ?string $innerContent = null): string
    {
        return view('plugin-my-plugin::my-view', $attributes)->render();
    }
}
```

## Creating a Release

1. Zip your plugin directory: `cd my-plugin && zip -r ../plugin.zip .`
2. Generate checksum: `shasum -a 256 plugin.zip > checksum.sha256`
3. Create a GitHub release and attach both files
4. Open a PR to add your plugin to `registry.json`

## Review Criteria

- No `eval()`, `exec()`, `system()`, or similar dangerous functions
- No external network calls except to documented APIs
- No modification of core CMS files
- Clean, readable code
- Working shortcode with example
