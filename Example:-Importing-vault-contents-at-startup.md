Importing your vault contents might be a good idea when:
- Your tests need to set up a baseline of vault contents every time they run
- You want to avoid using the management API for creating custom named vaults

If one or more of these cases apply to your use-case, you can generate the vault contents once and simply import it at start by following a few simple steps which are outlined on this page.

## 1. Create your empty vault(s)

To achieve this, you can start your Lowkey Vault instance as usual.
1. You can provide the `LOWKEY_VAULT_NAMES` parameter to initialize the vault contents with custom vaults as described [here](https://github.com/nagyesta/lowkey-vault/tree/main/lowkey-vault-app#non-default-vaults); OR
2. You can rely on the default vaults; OR
3. You can turn off auto-registration of vaults by using `--LOWKEY_VAULT_NAMES=-` and rely on the [management API](https://localhost:8443/api/swagger-ui/index.html); OR
4. You can use a combination of the above.

## 2. Initialize your vault contents

Once your vault is up and running, you can use the supported endpoints of the standard [Azure Key Vault REST API](https://docs.microsoft.com/en-us/rest/api/keyvault/) for [Keys](https://github.com/nagyesta/lowkey-vault/wiki/Key-Vault-feature-reference) and [Secrets](https://github.com/nagyesta/lowkey-vault/wiki/Secrets-feature-reference) (or any of the official SDKs supporting them) to populate it with content.

## 3. Export content

Lowkey Vault comes with a [management API](https://localhost:8443/api/swagger-ui/index.html), which lets you export the content of all active vaults by a few clicks.

![Export endpoint](https://github.com/nagyesta/lowkey-vault/raw/wiki_assets/.github/assets/Management-API-export.png)

This endpoint will return the content in a JSON format, which you can save in a file.

## 4. Customize export content (optional)

The exported content can be customized with template variables, which can help in case you need to make your exported data more generic and guarantee that:
- Your vault name will match the actual host name/IP your container uses when you start it
- Your vault URL contains the same port your container uses (or which your container maps to on the host)
- The timestamps of the exported keys/secrets are automatically adjusted relative to the time you import them

If any of these apply to your situation, you can use the `{{host}}`, `{{port}}`, `{{now <offset_seconds>}}` Handlebars placeholders to do so as described [here](https://github.com/nagyesta/lowkey-vault/tree/main/lowkey-vault-app#importing-vault-content-at-startup).

Once finished, you can have something like [this example](https://github.com/nagyesta/lowkey-vault-example-docker/blob/main/docker/keyvault.json.hbs).

## 5. Import your file when the container starts

### Using the jar

If you are using the Jar, you can simply provide the parameters as described [here](https://github.com/nagyesta/lowkey-vault/tree/main/lowkey-vault-app#importing-vault-content-at-startup).

**Note:** It is a good idea to pass `LOWKEY_VAULT_NAMES=-` as well when importing vault contents to avoid collisions between the default vaults registered and the ones which are imported right after the defaults are created. If a collision happens, import will fail.

### Using Docker

When using Docker, you need to consider that the directory containing your import file on the host must be mounted under the `/import` path in your container. Also, you must pass each parameter inside the `LOWKEY_ARGS` environment variable. There are two example projects prepared which are each attaching the folder and importing the import file while using the supported placeholders too. You can find these using the following links:

- Docker commands: https://github.com/nagyesta/lowkey-vault-example-docker/blob/main/docker/example.sh
- Docker Compose: https://github.com/nagyesta/lowkey-vault-example-docker/blob/main/docker-compose/docker-compose.yml  