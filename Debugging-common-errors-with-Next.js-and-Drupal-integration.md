## Content model mismatch

The content model of the basic starter is designed to work with Acquia CMS with its default content model. Installing Acquia CMS with the content model to ensures that the backend has all the content that the Next.js site uses.

If you prefer to install Acquia CMS without the default content model, or you want to modify the content model, you'll have to modify `CONTENT_TYPES` in `[...slug].tsx` to match the content model in the Acquia CMS backend.

## Incompatible web server setup or incorrect environment variables generated
> **_NOTE:_** The PHP built in web server is not supported.

Ensure that you have configured environment variables correctly. Check if you are able to make a GET request to `[NEXT_PUBLIC_DRUPAL_BASE_URL]/jsonapi`. If you are not getting a valid response, the error is on the backend side. This could be either misconfigured Acquia CMS or misconfigured web server.

### Known issues
#### Laravel Valet
If you are using Laravel Valet as your environment, please see https://github.com/laravel/valet/issues/771#issuecomment-485533478 for a known solution.

#### Lando
If you are using Lando as your webserver, check your .env.local file and see if https is used as the protocol for NEXT_PUBLIC_DRUPAL_BASE_URL variable. It is a known issue where it seems on Lando setup, the Drupal URL generates with https even if it should use http as the protocol.