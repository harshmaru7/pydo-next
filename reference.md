# Reference
## Account
<details><summary><code>client.account.<a href="src/pydo/account/client.py">get</a>() -> AccountGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about the current user account, send a GET request to `/v2/account`.
The response includes the user's UUID, email, team membership, droplet/ volume/floating-IP quotas, and verification status. Authentication is required — a 401 response means the supplied bearer token is invalid or has been revoked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.account.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SSH Keys
<details><summary><code>client.ssh_keys.<a href="src/pydo/ssh_keys/client.py">ssh_keys_list</a>(...) -> SshKeysListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the keys in your account, send a GET request to `/v2/account/keys`. The response will be a JSON object with a key set to `ssh_keys`. The value of this will be an array of ssh_key objects, each of which contains the standard ssh_key attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.ssh_keys.ssh_keys_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ssh_keys.<a href="src/pydo/ssh_keys/client.py">ssh_keys_create</a>(...) -> SshKeysCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add a new SSH public key to your DigitalOcean account, send a POST request to `/v2/account/keys`. Set the `name` attribute to the name you wish to use and the `public_key` attribute to the full public key you are adding.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.ssh_keys.ssh_keys_create(
    public_key="ssh-rsa AEXAMPLEaC1yc2EAAAADAQABAAAAQQDDHr/jh2Jy4yALcK4JyWbVkPRaWmhck3IgCoeOO3z1e2dBowLh64QAM+Qb72pxekALga2oi4GvT+TlWNhzPH4V example",
    name="My SSH Public Key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `SshKeys` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ssh_keys.<a href="src/pydo/ssh_keys/client.py">ssh_keys_get</a>(...) -> SshKeysGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get information about a key, send a GET request to `/v2/account/keys/$KEY_ID` or `/v2/account/keys/$KEY_FINGERPRINT`.
The response will be a JSON object with the key `ssh_key` and value an ssh_key object which contains the standard ssh_key attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.ssh_keys.ssh_keys_get(
    ssh_key_identifier=512189,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ssh_key_identifier:** `SshKeysGetRequestSshKeyIdentifier` — Either the ID or the fingerprint of an existing SSH key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ssh_keys.<a href="src/pydo/ssh_keys/client.py">ssh_keys_update</a>(...) -> SshKeysUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the name of an SSH key, send a PUT request to either `/v2/account/keys/$SSH_KEY_ID` or `/v2/account/keys/$SSH_KEY_FINGERPRINT`. Set the `name` attribute to the new name you want to use.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.ssh_keys.ssh_keys_update(
    ssh_key_identifier=512189,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ssh_key_identifier:** `SshKeysUpdateRequestSshKeyIdentifier` — Either the ID or the fingerprint of an existing SSH key.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[SshKeyName]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.ssh_keys.<a href="src/pydo/ssh_keys/client.py">ssh_keys_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy a public SSH key that you have in your account, send a DELETE request to `/v2/account/keys/$KEY_ID` or `/v2/account/keys/$KEY_FINGERPRINT`.
A 204 status will be returned, indicating that the action was successful and that the response body is empty.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.ssh_keys.ssh_keys_delete(
    ssh_key_identifier=512189,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ssh_key_identifier:** `SshKeysDeleteRequestSshKeyIdentifier` — Either the ID or the fingerprint of an existing SSH key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Actions
<details><summary><code>client.actions.<a href="src/pydo/actions/client.py">list</a>(...) -> ActionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This will be the entire list of actions taken on your account, so it will be quite large. As with any large collection returned by the API, the results will be paginated with only 20 on each page by default.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.actions.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.actions.<a href="src/pydo/actions/client.py">get</a>(...) -> ActionsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a specific action object, send a GET request to `/v2/actions/$ACTION_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.actions.get(
    action_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**action_id:** `int` — A unique numeric ID that can be used to identify and reference an action.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Add-Ons
<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_get_app</a>() -> AddonsGetAppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To fetch details of all available Add-On Applications, send a GET request to `/v2/add-ons/apps`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_get_app()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_get_app_metadata</a>(...) -> AddonsGetAppMetadataResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To find out what metadata is required for a specific add-on, send a GET request to `/v2/add-ons/apps/{app_slug}/metadata`.
Metadata varies by application.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_get_app_metadata(
    app_slug="example_app",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_slug:** `str` — The slug identifier for the application whose metadata is being requested.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_list</a>() -> AddonsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To fetch all Add-On Resources under your team, send a GET request to `/v2/add-ons/saas`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_create</a>(...) -> AddonsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an add-on resource, send a POST request to `/v2/add-ons/saas` with required parameters.
Some add-ons require additional metadata to be provided in the request body. To find out
what metadata is required for a specific add-on, send a GET request to `/v2/add-ons/apps/{app_slug}/metadata`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, AddonsResourceMetadata
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_create(
    app_slug="example-app",
    plan_slug="basic_plan",
    name="my-resource-01",
    metadata=[
        AddonsResourceMetadata(
            name="property_name",
            value="example_value",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_slug:** `str` — The slug identifier for the application associated with the resource.
    
</dd>
</dl>

<dl>
<dd>

**plan_slug:** `str` — The slug identifier for the plan associated with the resource.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the addon resource.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.List[AddonsResourceMetadata]` — Metadata associated with the resource, set by the user. Metadata expected varies per app, and can be verified with a GET request to "/v2/add-ons/apps/{app_slug}/metadata"
    
</dd>
</dl>

<dl>
<dd>

**linked_droplet_id:** `typing.Optional[int]` — ID of the droplet to be linked to this resource, if applicable.
    
</dd>
</dl>

<dl>
<dd>

**fleet_uuid:** `typing.Optional[str]` — UUID of the fleet/project to which this resource will belong.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_get</a>(...) -> AddonsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To fetch details of a specific Add-On Resource, send a GET request to `/v2/add-ons/saas/{resource_uuid}`.
Replace `{resource_uuid}` with the UUID of the resource you want to retrieve.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_get(
    resource_uuid="123e4567-e89b-12d3-a456-426614174000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resource_uuid:** `str` — The UUID of the add-on resource to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an add-on resource, send a DELETE request to `/v2/add-ons/saas/{resource_uuid}` with the UUID of the resource to delete. 
You cannot retrieve the resource after it has been deleted. The response indicates a request was sent to the 3rd party add-on provider to delete the resource.
You will no longer be billed for this resource.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_delete(
    resource_uuid="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resource_uuid:** `str` — A unique identifier for the add-on resource.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_patch</a>(...) -> AddonsPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To change the name of an Add-On Resource, send a PATCH request to `/v2/add-ons/saas/{resource_uuid}`.
Replace `{resource_uuid}` with the UUID of the resource for which you want to change the name.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_patch(
    resource_uuid="123e4567-e89b-12d3-a456-426614174000",
    name="new-name",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resource_uuid:** `str` — The UUID of the add-on resource to rename.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The new name for the add-on resource.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.add_ons.<a href="src/pydo/add_ons/client.py">addons_patch_plan</a>(...) -> AddonsPatchPlanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To change the plan associated with an Add-On Resource, send a PATCH request to `/v2/add-ons/saas/{resource_uuid}/plan`.
Replace `{resource_uuid}` with the UUID of the resource for which you want to change the plan.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.add_ons.addons_patch_plan(
    resource_uuid="123e4567-e89b-12d3-a456-426614174000",
    plan_slug="basic_plan",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resource_uuid:** `str` — The UUID of the add-on resource to update.
    
</dd>
</dl>

<dl>
<dd>

**plan_slug:** `str` — The slug identifier for the new plan to apply to the add-on resource.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Apps
<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list</a>(...) -> AppsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all apps on your account. Information about the current active deployment as well as any in progress ones will also be included for each app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**with_projects:** `typing.Optional[bool]` — Whether the project_id of listed apps should be fetched and included.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">create</a>(...) -> AppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new app by submitting an app specification. For documentation on app specifications (`AppSpec` objects), please refer to [the product documentation](https://docs.digitalocean.com/products/app-platform/reference/app-spec/).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, AppSpec, AppServiceSpec, AppsGithubSourceSpec, AppEgressSpec, AppsVpc
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.create(
    spec=AppSpec(
        name="web-app",
        region="nyc",
        disable_edge_cache=True,
        disable_email_obfuscation=False,
        enhanced_threat_control_enabled=True,
        services=[
            AppServiceSpec(
                name="api",
                github=AppsGithubSourceSpec(
                    branch="main",
                    deploy_on_push=True,
                    repo="digitalocean/sample-golang",
                ),
                run_command="bin/api",
                environment_slug="node-js",
                instance_count=2,
                instance_size_slug="apps-s-1vcpu-0.5gb",
            )
        ],
        egress=AppEgressSpec(
            type="DEDICATED_IP",
        ),
        vpc=AppsVpc(
            id="c22d8f48-4bc4-49f5-8ca0-58e7164427ac",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**spec:** `AppSpec` 
    
</dd>
</dl>

<dl>
<dd>

**accept:** `typing.Optional[AppsCreateRequestAccept]` — The content-type that should be used by the response. By default, the response will be `application/json`. `application/yaml` is also supported.
    
</dd>
</dl>

<dl>
<dd>

**project_id:** `typing.Optional[str]` 

The ID of the project the app should be assigned to. If omitted, it will be assigned to your default project.
<br><br>Requires `project:update` scope.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get</a>(...) -> AppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details about an existing app by either its ID or name. To retrieve an app by its name, do not include an ID in the request path. Information about the current active deployment as well as any in progress ones will also be included in the response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get(
    id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    name="myApp",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the app
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the app to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">update</a>(...) -> AppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an existing app by submitting a new app specification. For documentation on app specifications (`AppSpec` objects), please refer to [the product documentation](https://docs.digitalocean.com/products/app-platform/reference/app-spec/).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, AppSpec
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.update(
    id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    spec=AppSpec(
        name="web-app-01",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the app
    
</dd>
</dl>

<dl>
<dd>

**spec:** `AppSpec` 
    
</dd>
</dl>

<dl>
<dd>

**update_all_source_versions:** `typing.Optional[bool]` — Whether or not to update the source versions (for example fetching a new commit or image digest) of all components. By default (when this is false) only newly added sources will be updated to avoid changes like updating the scale of a component from also updating the respective code.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">delete</a>(...) -> AppsDeleteAppResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an existing app. Once deleted, all active deployments will be permanently shut down and the app deleted. If needed, be sure to back up your app specification so that you may re-create it at a later time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.delete(
    id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The ID of the app
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">restart</a>(...) -> AppsDeploymentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Perform a rolling restart of all or specific components in an app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.restart(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**components:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_logs_active_deployment</a>(...) -> AppsGetLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the logs of the active deployment if one exists. The response will include links to either real-time logs of an in-progress or active deployment or archived logs of a past deployment. Note log_type=BUILD logs will return logs associated with the current active deployment (being served). To view build logs associated with in-progress build, the query must explicitly reference the deployment id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_logs_active_deployment(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    component_name="component",
    type="UNSPECIFIED",
    pod_connection_timeout="3m",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**component_name:** `str` — An optional component name. If set, logs will be limited to this component only.
    
</dd>
</dl>

<dl>
<dd>

**type:** `AppsGetLogsActiveDeploymentRequestType` 

The type of logs to retrieve
- BUILD: Build-time logs
- DEPLOY: Deploy-time logs
- RUN: Live run-time logs
- RUN_RESTARTED: Logs of crashed/restarted instances during runtime
- AUTOSCALE_EVENT: Logs of an autoscaling event (requires event_id)
    
</dd>
</dl>

<dl>
<dd>

**follow:** `typing.Optional[bool]` — Whether the logs should follow live updates.
    
</dd>
</dl>

<dl>
<dd>

**pod_connection_timeout:** `typing.Optional[str]` — An optional time duration to wait if the underlying component instance is not immediately available. Default: `3m`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_exec_active_deployment</a>(...) -> AppsGetExecResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a websocket URL that allows sending/receiving console input and output to a component of the active deployment if one exists.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_exec_active_deployment(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    component_name="component",
    instance_name="go-app-d768568df-zz77d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**component_name:** `str` — An optional component name. If set, logs will be limited to this component only.
    
</dd>
</dl>

<dl>
<dd>

**instance_name:** `typing.Optional[str]` — The name of the actively running ephemeral compute instance
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_instances</a>(...) -> AppInstances</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the list of running instances for a given application, including instance names and component types. Please note that these instances are ephemeral and may change over time. It is recommended not to make persistent changes or develop scripts that rely on their persistence.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_instances(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list_deployments</a>(...) -> AppsDeploymentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all deployments of an app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list_deployments(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**deployment_types:** `typing.Optional[typing.Union[AppsListDeploymentsRequestDeploymentTypesItem, typing.Sequence[AppsListDeploymentsRequestDeploymentTypesItem]]]` 

Optional. Filter deployments by deployment_type
  - MANUAL: manual deployment
  - DEPLOY_ON_PUSH: deployment triggered by a push to the app's repository
  - MAINTENANCE: deployment for maintenance purposes
  - MANUAL_ROLLBACK: manual revert to a previous deployment
  - AUTO_ROLLBACK: automatic revert to a previous deployment
  - UPDATE_DATABASE_TRUSTED_SOURCES: update database trusted sources
  - AUTOSCALED: deployment that has been autoscaled
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">create_deployment</a>(...) -> AppsDeploymentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creating an app deployment will pull the latest changes from your repository and schedule a new deployment for your app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.create_deployment(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**force_build:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_deployment</a>(...) -> AppsDeploymentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve information about an app deployment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_deployment(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    deployment_id="3aa4d20e-5527-4c00-b496-601fbd22520a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**deployment_id:** `str` — The deployment ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">cancel_deployment</a>(...) -> AppsDeploymentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Immediately cancel an in-progress deployment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.cancel_deployment(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    deployment_id="3aa4d20e-5527-4c00-b496-601fbd22520a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**deployment_id:** `str` — The deployment ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_logs</a>(...) -> AppsGetLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the logs of a past, in-progress, or active deployment. The response will include links to either real-time logs of an in-progress or active deployment or archived logs of a past deployment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_logs(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    deployment_id="3aa4d20e-5527-4c00-b496-601fbd22520a",
    component_name="component",
    type="UNSPECIFIED",
    pod_connection_timeout="3m",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**deployment_id:** `str` — The deployment ID
    
</dd>
</dl>

<dl>
<dd>

**component_name:** `str` — An optional component name. If set, logs will be limited to this component only.
    
</dd>
</dl>

<dl>
<dd>

**type:** `AppsGetLogsRequestType` 

The type of logs to retrieve
- BUILD: Build-time logs
- DEPLOY: Deploy-time logs
- RUN: Live run-time logs
- RUN_RESTARTED: Logs of crashed/restarted instances during runtime
- AUTOSCALE_EVENT: Logs of an autoscaling event (requires event_id)
    
</dd>
</dl>

<dl>
<dd>

**follow:** `typing.Optional[bool]` — Whether the logs should follow live updates.
    
</dd>
</dl>

<dl>
<dd>

**pod_connection_timeout:** `typing.Optional[str]` — An optional time duration to wait if the underlying component instance is not immediately available. Default: `3m`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_logs_aggregate</a>(...) -> AppsGetLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the logs of a past, in-progress, or active deployment. If a component name is specified, the logs will be limited to only that component. The response will include links to either real-time logs of an in-progress or active deployment or archived logs of a past deployment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_logs_aggregate(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    deployment_id="3aa4d20e-5527-4c00-b496-601fbd22520a",
    type="UNSPECIFIED",
    pod_connection_timeout="3m",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**deployment_id:** `str` — The deployment ID
    
</dd>
</dl>

<dl>
<dd>

**type:** `AppsGetLogsAggregateRequestType` 

The type of logs to retrieve
- BUILD: Build-time logs
- DEPLOY: Deploy-time logs
- RUN: Live run-time logs
- RUN_RESTARTED: Logs of crashed/restarted instances during runtime
- AUTOSCALE_EVENT: Logs of an autoscaling event (requires event_id)
    
</dd>
</dl>

<dl>
<dd>

**follow:** `typing.Optional[bool]` — Whether the logs should follow live updates.
    
</dd>
</dl>

<dl>
<dd>

**pod_connection_timeout:** `typing.Optional[str]` — An optional time duration to wait if the underlying component instance is not immediately available. Default: `3m`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_exec</a>(...) -> AppsGetExecResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a websocket URL that allows sending/receiving console input and output to a component of the specified deployment if one exists. Optionally, the instance_name parameter can be provided to retrieve the exec URL for a specific instance. Note that instances are ephemeral; therefore, we recommended to avoid making persistent changes or such scripting around them.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_exec(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    deployment_id="3aa4d20e-5527-4c00-b496-601fbd22520a",
    component_name="component",
    instance_name="go-app-d768568df-zz77d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**deployment_id:** `str` — The deployment ID
    
</dd>
</dl>

<dl>
<dd>

**component_name:** `str` — An optional component name. If set, logs will be limited to this component only.
    
</dd>
</dl>

<dl>
<dd>

**instance_name:** `typing.Optional[str]` — The name of the actively running ephemeral compute instance
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_logs_active_deployment_aggregate</a>(...) -> AppsGetLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the logs of the active deployment if one exists. The response will include links to either real-time logs of an in-progress or active deployment or archived logs of a past deployment. Note log_type=BUILD logs will return logs associated with the current active deployment (being served). To view build logs associated with in-progress build, the query must explicitly reference the deployment id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_logs_active_deployment_aggregate(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    type="UNSPECIFIED",
    pod_connection_timeout="3m",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**type:** `AppsGetLogsActiveDeploymentAggregateRequestType` 

The type of logs to retrieve
- BUILD: Build-time logs
- DEPLOY: Deploy-time logs
- RUN: Live run-time logs
- RUN_RESTARTED: Logs of crashed/restarted instances during runtime
- AUTOSCALE_EVENT: Logs of an autoscaling event (requires event_id)
    
</dd>
</dl>

<dl>
<dd>

**follow:** `typing.Optional[bool]` — Whether the logs should follow live updates.
    
</dd>
</dl>

<dl>
<dd>

**pod_connection_timeout:** `typing.Optional[str]` — An optional time duration to wait if the underlying component instance is not immediately available. Default: `3m`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list_job_invocations</a>(...) -> AppJobInvocations</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all job invocations for an app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list_job_invocations(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    deployment_id="3aa4d20e-5527-4c00-b496-601fbd22520a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**job_names:** `typing.Optional[typing.Union[Schema, typing.Sequence[Schema]]]` — The job names to list job invocations for.
    
</dd>
</dl>

<dl>
<dd>

**deployment_id:** `typing.Optional[str]` — The deployment ID
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_job_invocation</a>(...) -> AppJobInvocation</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a specific job invocation for an app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_job_invocation(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    job_invocation_id="123e4567-e89b-12d3-a456-426",
    job_name="component",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**job_invocation_id:** `str` — The ID of the job invocation to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**job_name:** `typing.Optional[str]` — The job name to list job invocations for.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">cancel_job_invocation</a>(...) -> AppJobInvocation</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a specific job invocation for an app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.cancel_job_invocation(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    job_invocation_id="123e4567-e89b-12d3-a456-426",
    job_name="component",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**job_invocation_id:** `str` — The ID of the job invocation to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**job_name:** `typing.Optional[str]` — The job name to list job invocations for.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_job_invocation_logs</a>(...) -> AppsGetLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the logs of a past, in-progress, or active deployment. If a component name is specified, the logs will be limited to only that component. If deployment is omitted the active deployment will be selected (if available). The response will include links to either real-time logs of an in-progress or active deployment or archived logs of a past deployment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_job_invocation_logs(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    job_name="component",
    job_invocation_id="123e4567-e89b-12d3-a456-426",
    deployment_id="3aa4d20e-5527-4c00-b496-601fbd22520a",
    type="JOB_INVOCATION",
    pod_connection_timeout="3m",
    tail_lines="100",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**job_name:** `str` — The job name to list job invocations for.
    
</dd>
</dl>

<dl>
<dd>

**job_invocation_id:** `str` — The ID of the job invocation to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**type:** `AppsGetJobInvocationLogsRequestType` — The type of logs to retrieve
    
</dd>
</dl>

<dl>
<dd>

**deployment_id:** `typing.Optional[str]` — The deployment ID
    
</dd>
</dl>

<dl>
<dd>

**follow:** `typing.Optional[bool]` — Whether the logs should follow live updates.
    
</dd>
</dl>

<dl>
<dd>

**pod_connection_timeout:** `typing.Optional[str]` — An optional time duration to wait if the underlying component instance is not immediately available. Default: `3m`.
    
</dd>
</dl>

<dl>
<dd>

**tail_lines:** `typing.Optional[str]` — The number of lines from the end of the logs to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list_events</a>(...) -> AppEvents</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all events for an app, including deployments and autoscaling events.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list_events(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**event_types:** `typing.Optional[typing.Union[AppsListEventsRequestEventTypesItem, typing.Sequence[AppsListEventsRequestEventTypesItem]]]` — Filter events by event type.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_event</a>(...) -> AppsGetEventResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a single event for an app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_event(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    event_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**event_id:** `str` — The event ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">cancel_event</a>(...) -> AppsCancelEventResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel an in-progress autoscaling event.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.cancel_event(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    event_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**event_id:** `str` — The event ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_event_logs</a>(...) -> AppsGetLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the logs of an autoscaling event for an app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_event_logs(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    event_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    type="UNSPECIFIED",
    pod_connection_timeout="3m",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**event_id:** `str` — The event ID
    
</dd>
</dl>

<dl>
<dd>

**type:** `AppsGetEventLogsRequestType` 

The type of logs to retrieve
- BUILD: Build-time logs
- DEPLOY: Deploy-time logs
- RUN: Live run-time logs
- RUN_RESTARTED: Logs of crashed/restarted instances during runtime
- AUTOSCALE_EVENT: Logs of an autoscaling event (requires event_id)
    
</dd>
</dl>

<dl>
<dd>

**follow:** `typing.Optional[bool]` — Whether the logs should follow live updates.
    
</dd>
</dl>

<dl>
<dd>

**pod_connection_timeout:** `typing.Optional[str]` — An optional time duration to wait if the underlying component instance is not immediately available. Default: `3m`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list_instancesizes</a>() -> AppsListInstanceSizesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all instance sizes for `service`, `worker`, and `job` components.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list_instancesizes()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_instancesize</a>(...) -> AppsGetInstanceSizeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve information about a specific instance size for `service`, `worker`, and `job` components.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_instancesize(
    slug="apps-s-1vcpu-0.5gb",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**slug:** `str` — The slug of the instance size
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list_regions</a>() -> AppsListRegionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all regions supported by App Platform.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list_regions()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">validate_appspec</a>(...) -> AppProposeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To propose and validate a spec for a new or existing app, send a POST request to the `/v2/apps/propose` endpoint. The request returns some information about the proposed app, including app cost and upgrade cost. If an existing app ID is specified, the app spec is treated as a proposed update to the existing app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, AppSpec, AppServiceSpec, AppsGithubSourceSpec
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.validate_appspec(
    spec=AppSpec(
        name="web-app",
        region="nyc",
        services=[
            AppServiceSpec(
                name="api",
                github=AppsGithubSourceSpec(
                    branch="main",
                    deploy_on_push=True,
                    repo="digitalocean/sample-golang",
                ),
                run_command="bin/api",
                environment_slug="node-js",
                instance_count=2,
                instance_size_slug="apps-s-1vcpu-0.5gb",
            )
        ],
    ),
    app_id="b6bdf840-2854-4f87-a36c-5f231c617c84",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**spec:** `AppSpec` 
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — An optional ID of an existing app. If set, the spec will be treated as a proposed update to the specified app. The existing app is not modified using this method.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list_alerts</a>(...) -> AppsListAlertsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List alerts associated to the app and any components. This includes configuration information about the alerts including emails, slack webhooks, and triggering events or conditions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list_alerts(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">assign_alertdestinations</a>(...) -> AppsAlertResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the emails and slack webhook destinations for app alerts. Emails must be associated to a user with access to the app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.assign_alertdestinations(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    alert_id="5a624ab5-dd58-4b39-b7dd-8b7c36e8a91d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**alert_id:** `str` — The alert ID
    
</dd>
</dl>

<dl>
<dd>

**emails:** `typing.Optional[typing.List[AppAlertEmail]]` 
    
</dd>
</dl>

<dl>
<dd>

**slack_webhooks:** `typing.Optional[typing.List[AppAlertSlackWebhook]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">create_rollback</a>(...) -> AppsDeploymentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rollback an app to a previous deployment. A new deployment will be created to perform the rollback.
The app will be pinned to the rollback deployment preventing any new deployments from being created,
either manually or through Auto Deploy on Push webhooks. To resume deployments, the rollback must be
either committed or reverted.

It is recommended to use the Validate App Rollback endpoint to double check if the rollback is
valid and if there are any warnings.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.create_rollback(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppsRollbackAppRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">validate_rollback</a>(...) -> AppsValidateRollbackResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Check whether an app can be rolled back to a specific deployment. This endpoint can also be used
to check if there are any warnings or validation conditions that will cause the rollback to proceed
under unideal circumstances. For example, if a component must be rebuilt as part of the rollback
causing it to take longer than usual.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.validate_rollback(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**request:** `AppsRollbackAppRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">commit_rollback</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Commit an app rollback. This action permanently applies the rollback and unpins the app to resume new deployments.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.commit_rollback(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">revert_rollback</a>(...) -> AppsDeploymentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revert an app rollback. This action reverts the active rollback by creating a new deployment from the
latest app spec prior to the rollback and unpins the app to resume new deployments.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.revert_rollback(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_metrics_bandwidth_daily</a>(...) -> AppMetricsBandwidthUsage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve daily bandwidth usage metrics for a single app.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment
import datetime

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_metrics_bandwidth_daily(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
    date=datetime.datetime.fromisoformat("2023-01-17T00:00:00+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**date:** `typing.Optional[datetime.datetime]` — Optional day to query. Only the date component of the timestamp will be considered. Default: yesterday.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">list_metrics_bandwidth_daily</a>(...) -> AppMetricsBandwidthUsage</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve daily bandwidth usage metrics for multiple apps.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment
import datetime

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.list_metrics_bandwidth_daily(
    app_ids=[
        "4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
        "c2a93513-8d9b-4223-9d61-5e7272c81cf5"
    ],
    date=datetime.datetime.fromisoformat("2023-01-17T00:00:00+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_ids:** `typing.List[str]` — A list of app IDs to query bandwidth metrics for.
    
</dd>
</dl>

<dl>
<dd>

**date:** `typing.Optional[datetime.datetime]` — Optional day to query. Only the date component of the timestamp will be considered. Default: yesterday.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/pydo/apps/client.py">get_health</a>(...) -> AppHealthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve information like health status, cpu and memory utilization of app components.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.apps.get_health(
    app_id="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## CDN Endpoints
<details><summary><code>client.cdn_endpoints.<a href="src/pydo/cdn_endpoints/client.py">cdn_list_endpoints</a>(...) -> CdnListEndpointsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the CDN endpoints available on your account, send a GET request to `/v2/cdn/endpoints`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.cdn_endpoints.cdn_list_endpoints()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cdn_endpoints.<a href="src/pydo/cdn_endpoints/client.py">cdn_create_endpoint</a>(...) -> CdnCreateEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new CDN endpoint, send a POST request to `/v2/cdn/endpoints`. The
origin attribute must be set to the fully qualified domain name (FQDN) of a
DigitalOcean Space. Optionally, the TTL may be configured by setting the `ttl`
attribute.

A custom subdomain may be configured by specifying the `custom_domain` and
`certificate_id` attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.cdn_endpoints.cdn_create_endpoint(
    origin="static-images.nyc3.digitaloceanspaces.com",
    ttl=3600,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CdnEndpoint` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cdn_endpoints.<a href="src/pydo/cdn_endpoints/client.py">cdn_get_endpoint</a>(...) -> CdnGetEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing CDN endpoint, send a GET request to `/v2/cdn/endpoints/$ENDPOINT_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.cdn_endpoints.cdn_get_endpoint(
    cdn_id="19f06b6a-3ace-4315-b086-499a0e521b76",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cdn_id:** `str` — A unique identifier for a CDN endpoint.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cdn_endpoints.<a href="src/pydo/cdn_endpoints/client.py">cdn_update_endpoints</a>(...) -> CdnUpdateEndpointsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the TTL, certificate ID, or the FQDN of the custom subdomain for
an existing CDN endpoint, send a PUT request to
`/v2/cdn/endpoints/$ENDPOINT_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.cdn_endpoints.cdn_update_endpoints(
    cdn_id="19f06b6a-3ace-4315-b086-499a0e521b76",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cdn_id:** `str` — A unique identifier for a CDN endpoint.
    
</dd>
</dl>

<dl>
<dd>

**ttl:** `typing.Optional[int]` — The amount of time the content is cached by the CDN's edge servers in seconds. TTL must be one of 60, 600, 3600, 86400, or 604800. Defaults to 3600 (one hour) when excluded.
    
</dd>
</dl>

<dl>
<dd>

**certificate_id:** `typing.Optional[str]` — The ID of a DigitalOcean managed TLS certificate used for SSL when a custom subdomain is provided.
    
</dd>
</dl>

<dl>
<dd>

**custom_domain:** `typing.Optional[str]` — The fully qualified domain name (FQDN) of the custom subdomain used with the CDN endpoint.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cdn_endpoints.<a href="src/pydo/cdn_endpoints/client.py">cdn_delete_endpoint</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a specific CDN endpoint, send a DELETE request to
`/v2/cdn/endpoints/$ENDPOINT_ID`.

A status of 204 will be given. This indicates that the request was processed
successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.cdn_endpoints.cdn_delete_endpoint(
    cdn_id="19f06b6a-3ace-4315-b086-499a0e521b76",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cdn_id:** `str` — A unique identifier for a CDN endpoint.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.cdn_endpoints.<a href="src/pydo/cdn_endpoints/client.py">cdn_purge_cache</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To purge cached content from a CDN endpoint, send a DELETE request to
`/v2/cdn/endpoints/$ENDPOINT_ID/cache`. The body of the request should include
a `files` attribute containing a list of cached file paths to be purged. A
path may be for a single file or may contain a wildcard (`*`) to recursively
purge all files under a directory. When only a wildcard is provided, all cached 
files will be purged. There is a rate limit of 50 files per 20 seconds that can 
be purged. CDN endpoints have a rate limit of 5 requests per 10 seconds. 
Purging files using a wildcard path counts as a single request against the API's 
rate limit. Two identical purge requests cannot be sent at the same time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.cdn_endpoints.cdn_purge_cache(
    cdn_id="19f06b6a-3ace-4315-b086-499a0e521b76",
    files=[
        "path/to/image.png",
        "path/to/css/*"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cdn_id:** `str` — A unique identifier for a CDN endpoint.
    
</dd>
</dl>

<dl>
<dd>

**files:** `typing.List[str]` — An array of strings containing the path to the content to be purged from the CDN cache.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Certificates
<details><summary><code>client.certificates.<a href="src/pydo/certificates/client.py">list</a>(...) -> CertificatesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the certificates available on your account, send a GET request to `/v2/certificates`.
Each entry includes the certificate's name, type (custom or Let's Encrypt), SHA-1 fingerprint, and expiration. Results are paginated — use `per_page` and `page`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.certificates.list(
    name="certificate-name",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of expected certificate
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.certificates.<a href="src/pydo/certificates/client.py">create</a>(...) -> CertificatesCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To upload new SSL certificate which you have previously generated, send a POST
request to `/v2/certificates`.

When uploading a user-generated certificate, the `private_key`,
`leaf_certificate`, and optionally the `certificate_chain` attributes should
be provided. The type must be set to `custom`.

When using Let's Encrypt to create a certificate, the `dns_names` attribute
must be provided, and the type must be set to `lets_encrypt`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, CertificateRequestLetsEncrypt
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.certificates.create(
    request=CertificateRequestLetsEncrypt(
        name="web-cert-01",
        dns_names=[
            "www.example.com",
            "example.com"
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CertificatesCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.certificates.<a href="src/pydo/certificates/client.py">get</a>(...) -> CertificatesGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing certificate, send a GET request to `/v2/certificates/$CERTIFICATE_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.certificates.get(
    certificate_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**certificate_id:** `str` — A unique identifier for a certificate.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.certificates.<a href="src/pydo/certificates/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a specific certificate, send a DELETE request to
`/v2/certificates/$CERTIFICATE_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.certificates.delete(
    certificate_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**certificate_id:** `str` — A unique identifier for a certificate.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Billing
<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">balance_get</a>() -> Balance</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the balances on a customer's account, send a GET request to `/v2/customers/my/balance`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.balance_get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">billing_history_list</a>() -> BillingHistoryListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all billing history entries, send a GET request to `/v2/customers/my/billing_history`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.billing_history_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">invoices_list</a>(...) -> InvoicesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all invoices, send a GET request to `/v2/customers/my/invoices`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.invoices_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">invoices_get_by_uuid</a>(...) -> InvoicesGetByUuidResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the invoice items for an invoice, send a GET request to `/v2/customers/my/invoices/$INVOICE_UUID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.invoices_get_by_uuid(
    invoice_uuid="22737513-0ea7-4206-8ceb-98a575af7681",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invoice_uuid:** `str` — UUID of the invoice
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">invoices_get_csv_by_uuid</a>(...) -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a CSV for an invoice, send a GET request to `/v2/customers/my/invoices/$INVOICE_UUID/csv`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.invoices_get_csv_by_uuid()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invoice_uuid:** `str` — UUID of the invoice
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">invoices_get_pdf_by_uuid</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a PDF for an invoice, send a GET request to `/v2/customers/my/invoices/$INVOICE_UUID/pdf`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.invoices_get_pdf_by_uuid()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invoice_uuid:** `str` — UUID of the invoice
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">invoices_get_summary_by_uuid</a>(...) -> InvoiceSummary</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a summary for an invoice, send a GET request to `/v2/customers/my/invoices/$INVOICE_UUID/summary`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.invoices_get_summary_by_uuid(
    invoice_uuid="22737513-0ea7-4206-8ceb-98a575af7681",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invoice_uuid:** `str` — UUID of the invoice
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/pydo/billing/client.py">billing_insights_list</a>(...) -> BillingInsightsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>


This endpoint returns day-over-day changes in billing resource usage based on nightly invoice items, including total amount, region, SKU, and description for a specified date range. It is important to note that the daily resource usage may not reflect month-end billing totals when totaled for a given month as nightly invoice item estimates do not necessarily encompass all invoicing factors for the entire month.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment
import datetime

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.billing.billing_insights_list(
    account_urn="do:team:12345678-1234-1234-1234-123456789012",
    start_date=datetime.date.fromisoformat("2025-01-01"),
    end_date=datetime.date.fromisoformat("2025-01-31"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**account_urn:** `str` — URN of the customer account, can be a team (do:team:uuid) or an organization (do:teamgroup:uuid)
    
</dd>
</dl>

<dl>
<dd>

**start_date:** `datetime.date` — Start date for billing insights in YYYY-MM-DD format
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `datetime.date` — End date for billing insights in YYYY-MM-DD format. Must be within 31 days of start_date
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Databases
<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_options</a>() -> Options</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the options available for the offered database engines, send a GET request to `/v2/databases/options`.
The result will be a JSON object with an `options` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_options()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_clusters</a>(...) -> DatabasesListClustersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the database clusters available on your account, send a GET request to `/v2/databases`. To limit the results to database clusters with a specific tag, include the `tag_name` query parameter set to the name of the tag. For example, `/v2/databases?tag_name=$TAG_NAME`.

The result will be a JSON object with a `databases` key. This will be set to an array of database objects, each of which will contain the standard database attributes.

The embedded `connection` and `private_connection` objects will contain the information needed to access the database cluster. For multi-node clusters, the `standby_connection` and `standby_private_connection` objects will contain the information needed to connect to the cluster's standby node(s).

The embedded `maintenance_window` object will contain information about any scheduled maintenance for the database cluster.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_clusters(
    tag_name="production",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tag_name:** `typing.Optional[str]` — Limits the results to database clusters with a specific tag.<br><br>Requires `tag:read` scope.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">create_cluster</a>(...) -> DatabasesCreateClusterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a database cluster, send a POST request to `/v2/databases`. To see a list  of options for each engine, such as available regions, size slugs, and versions, send a GET request to the `/v2/databases/options` endpoint. The available sizes for  the `storage_size_mib` field depends on the cluster's size. To see a list of available sizes, see [Managed Database Pricing](https://www.digitalocean.com/pricing/managed-databases).

The create response returns a JSON object with a key called `database`. The value of this is an object that contains the standard attributes associated with a database cluster. The initial value of the database cluster's `status` attribute is `creating`. When the cluster is ready to receive traffic, this changes to `online`.

The embedded `connection` and `private_connection` objects contains the information needed to access the database cluster. For multi-node clusters, the `standby_connection` and `standby_private_connection` objects contain the information needed to connect to the cluster's standby node(s).

DigitalOcean managed PostgreSQL and MySQL database clusters take automated daily backups. To create a new database cluster based on a backup of an existing cluster, send a POST request to `/v2/databases`. In addition to the standard database cluster attributes, the JSON body must include a key named `backup_restore` with the name of the original database cluster and the timestamp of the backup to be restored. Creating a database from a backup is the same as forking a database in the control panel.

PostgreSQL and MySQL Advanced Edition clusters can be provisioned by setting `engine` to `advanced_pg` or `advanced_mysql`. Advanced Edition clusters are currently in public preview and target highly available workloads. `advanced_pg` supports 1-, 2-, and 3-node deployments; `advanced_mysql` only supports 1- and 3-node deployments. See the [PostgreSQL Advanced Edition](https://docs.digitalocean.com/products/databases/postgresql/how-to/use-advanced-edition-clusters/) and [MySQL Advanced Edition](https://docs.digitalocean.com/products/databases/mysql/how-to/use-advanced-edition-clusters/) documentation for the feature differences vs. Standard Edition and current preview limitations.

Note: Caching cluster creates are no longer supported as of 2025-04-30T00:00:00Z. Backups are also not supported for Caching or Valkey clusters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.create_cluster(
    name="backend",
    engine="pg",
    version="14",
    num_nodes=2,
    size="db-s-2vcpu-4gb",
    region="nyc3",
    tags=[
        "production"
    ],
    storage_size_mib=61440,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — A unique, human-readable name referring to a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**engine:** `DatabaseClusterEngine` — A slug representing the database engine used for the cluster. The possible values are: "pg" for PostgreSQL, "mysql" for MySQL, "redis" for Caching, "mongodb" for MongoDB, "kafka" for Kafka, "opensearch" for OpenSearch, "valkey" for Valkey, "advanced_pg" for PostgreSQL Advanced Edition, and "advanced_mysql" for MySQL Advanced Edition. Advanced Edition engines are currently in public preview.
    
</dd>
</dl>

<dl>
<dd>

**num_nodes:** `int` — The number of nodes in the database cluster.
    
</dd>
</dl>

<dl>
<dd>

**size:** `str` — The slug identifier representing the size of the nodes in the database cluster.
    
</dd>
</dl>

<dl>
<dd>

**region:** `str` — The slug identifier for the region where the database cluster is located.
    
</dd>
</dl>

<dl>
<dd>

**id:** `typing.Optional[str]` — A unique ID that can be used to identify and reference a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[str]` — A string representing the version of the database engine in use for the cluster.
    
</dd>
</dl>

<dl>
<dd>

**semantic_version:** `typing.Optional[str]` — A string representing the semantic version of the database engine in use for the cluster.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[DatabaseClusterStatus]` — A string representing the current status of the database cluster.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[datetime.datetime]` — A time value given in ISO8601 combined date and time format that represents when the database cluster was created.
    
</dd>
</dl>

<dl>
<dd>

**private_network_uuid:** `typing.Optional[str]` — A string specifying the UUID of the VPC to which the database cluster will be assigned. If excluded, the cluster when creating a new database cluster, it will be assigned to your account's default VPC for the region. <br><br>Requires `vpc:read` scope.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — An array of tags (as strings) to apply to the database cluster. <br><br>Requires `tag:create` scope.
    
</dd>
</dl>

<dl>
<dd>

**db_names:** `typing.Optional[typing.List[str]]` — An array of strings containing the names of databases created in the database cluster.
    
</dd>
</dl>

<dl>
<dd>

**ui_connection:** `typing.Optional[DatabaseClusterUiConnection]` — The connection details for OpenSearch dashboard. 
    
</dd>
</dl>

<dl>
<dd>

**schema_registry_connection:** `typing.Optional[DatabaseClusterSchemaRegistryConnection]` — The connection details for Schema Registry.
    
</dd>
</dl>

<dl>
<dd>

**connection:** `typing.Optional[DatabaseClusterConnection]` 
    
</dd>
</dl>

<dl>
<dd>

**private_connection:** `typing.Optional[DatabaseClusterPrivateConnection]` 
    
</dd>
</dl>

<dl>
<dd>

**standby_connection:** `typing.Optional[DatabaseClusterStandbyConnection]` 
    
</dd>
</dl>

<dl>
<dd>

**standby_private_connection:** `typing.Optional[DatabaseClusterStandbyPrivateConnection]` 
    
</dd>
</dl>

<dl>
<dd>

**users:** `typing.Optional[typing.List[DatabaseUser]]` 
    
</dd>
</dl>

<dl>
<dd>

**maintenance_window:** `typing.Optional[DatabaseClusterMaintenanceWindow]` 
    
</dd>
</dl>

<dl>
<dd>

**project_id:** `typing.Optional[str]` — The ID of the project that the database cluster is assigned to. If excluded when creating a new database cluster, it will be assigned to your default project.<br><br>Requires `project:update` scope.
    
</dd>
</dl>

<dl>
<dd>

**rules:** `typing.Optional[typing.List[FirewallRule]]` 
    
</dd>
</dl>

<dl>
<dd>

**version_end_of_life:** `typing.Optional[str]` — A timestamp referring to the date when the particular version will no longer be supported. If null, the version does not have an end of life timeline.
    
</dd>
</dl>

<dl>
<dd>

**version_end_of_availability:** `typing.Optional[str]` — A timestamp referring to the date when the particular version will no longer be available for creating new clusters. If null, the version does not have an end of availability timeline.
    
</dd>
</dl>

<dl>
<dd>

**storage_size_mib:** `typing.Optional[int]` — Additional storage added to the cluster, in MiB. If null, no additional storage is added to the cluster, beyond what is provided as a base amount from the 'size' and any previously added additional storage.
    
</dd>
</dl>

<dl>
<dd>

**metrics_endpoints:** `typing.Optional[typing.List[DatabaseServiceEndpoint]]` — Public hostname and port of the cluster's metrics endpoint(s). Includes one record for the cluster's primary node and a second entry for the cluster's standby node(s).
    
</dd>
</dl>

<dl>
<dd>

**autoscale:** `typing.Optional[DatabaseAutoscaleParams]` — Autoscaling configuration for the database cluster. Currently only supports storage autoscaling. If null, autoscaling is not configured for the cluster.
    
</dd>
</dl>

<dl>
<dd>

**do_settings:** `typing.Optional[DatabaseClusterDoSettings]` — DigitalOcean-specific settings for the database cluster, including custom service CNAMEs.
    
</dd>
</dl>

<dl>
<dd>

**backup_restore:** `typing.Optional[DatabaseBackup]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_cluster</a>(...) -> DatabasesGetClusterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing database cluster, send a GET request to `/v2/databases/$DATABASE_ID`.

The response will be a JSON object with a database key. This will be set to an object containing the standard database cluster attributes.

The embedded `connection` and `private_connection` objects will contain the information needed to access the database cluster. For multi-node clusters, the `standby_connection` and `standby_private_connection` objects contain the information needed to connect to the cluster's standby node(s).

The embedded maintenance_window object will contain information about any scheduled maintenance for the database cluster.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_cluster(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">destroy_cluster</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy a specific database, send a DELETE request to `/v2/databases/$DATABASE_ID`.
A status of 204 will be given. This indicates that the request was processed successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.destroy_cluster(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_config</a>(...) -> DatabasesGetConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Shows configuration parameters for an existing database cluster by sending a GET request to
`/v2/databases/$DATABASE_ID/config`.
The response is a JSON object with a `config` key, which is set to an object
containing any database configuration parameters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_config(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">patch_config</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the configuration for an existing database cluster, send a PATCH request to
`/v2/databases/$DATABASE_ID/config`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.patch_config(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**config:** `typing.Optional[DatabaseConfigConfig]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_ca</a>(...) -> DatabasesGetCaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the public certificate used to secure the connection to the database cluster send a GET request to
`/v2/databases/$DATABASE_ID/ca`.

The response will be a JSON object with a `ca` key. This will be set to an object
containing the base64 encoding of the public key certificate.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_ca(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_migrationstatus</a>(...) -> OnlineMigration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the status of the most recent online migration, send a GET request to `/v2/databases/$DATABASE_ID/online-migration`. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_migrationstatus(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_onlinemigration</a>(...) -> OnlineMigration</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To start an online migration, send a PUT request to `/v2/databases/$DATABASE_ID/online-migration` endpoint. Migrating a cluster establishes a connection with an existing cluster and replicates its contents to the target cluster. Online migration is only available for MySQL, PostgreSQL, Caching, and Valkey clusters.
If the existing database is continuously being written to,  the migration process will continue for up to two weeks unless it is manually stopped. Online migration is only available for [MySQL](https://docs.digitalocean.com/products/databases/mysql/how-to/migrate/#:~:text=To%20migrate%20a%20MySQL%20database,then%20select%20Set%20Up%20Migration),  [PostgreSQL](https://docs.digitalocean.com/products/databases/postgresql/how-to/migrate/),  [Caching](https://docs.digitalocean.com/products/databases/redis/how-to/migrate/), and [Valkey](https://docs.digitalocean.com/products/databases/valkey/how-to/migrate/) clusters. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment
from pydo.databases import SourceDatabaseSource

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_onlinemigration(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    source=SourceDatabaseSource(
        host="source-do-user-6607903-0.b.db.ondigitalocean.com",
        port=25060,
        dbname="defaultdb",
        username="doadmin",
        password="paakjnfe10rsrsmf",
    ),
    disable_ssl=False,
    ignore_dbs=[
        "db0",
        "db1"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**source:** `SourceDatabaseSource` 
    
</dd>
</dl>

<dl>
<dd>

**disable_ssl:** `typing.Optional[bool]` — Enables SSL encryption when connecting to the source database.
    
</dd>
</dl>

<dl>
<dd>

**ignore_dbs:** `typing.Optional[typing.List[str]]` — List of databases that should be ignored during migration.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete_onlinemigration</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To stop an online migration, send a DELETE request to `/v2/databases/$DATABASE_ID/online-migration/$MIGRATION_ID`.

A status of 204 will be given. This indicates that the request was processed successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete_onlinemigration(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    migration_id="77b28fc8-19ff-11eb-8c9c-c68e24557488",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**migration_id:** `str` — A unique identifier assigned to the online migration.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_region</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To migrate a database cluster to a new region, send a `PUT` request to
`/v2/databases/$DATABASE_ID/migrate`. The body of the request must specify a
`region` attribute.

A successful request will receive a 202 Accepted status code with no body in
response. Querying the database cluster will show that its `status` attribute
will now be set to `migrating`. This will transition back to `online` when the
migration has completed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_region(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    region="lon1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**region:** `str` — A slug identifier for the region to which the database cluster will be migrated.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_clustersize</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To resize a database cluster, send a PUT request to `/v2/databases/$DATABASE_ID/resize`. The body of the request must specify both the size and num_nodes attributes.
A successful request will receive a 202 Accepted status code with no body in response. Querying the database cluster will show that its status attribute will now be set to resizing. This will transition back to online when the resize operation has completed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_clustersize(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    size="db-s-4vcpu-8gb",
    num_nodes=3,
    storage_size_mib=163840,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**size:** `str` — A slug identifier representing desired the size of the nodes in the database cluster.
    
</dd>
</dl>

<dl>
<dd>

**num_nodes:** `int` — The number of nodes in the database cluster. Valid values are are 1-3. In addition to the primary node, up to two standby nodes may be added for highly available configurations.
    
</dd>
</dl>

<dl>
<dd>

**storage_size_mib:** `typing.Optional[int]` — Additional storage added to the cluster, in MiB. If null, no additional storage is added to the cluster, beyond what is provided as a base amount from the 'size' and any previously added additional storage.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_firewall_rules</a>(...) -> DatabasesListFirewallRulesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of a database cluster's firewall rules (known as "trusted sources" in the control panel), send a GET request to `/v2/databases/$DATABASE_ID/firewall`.
The result will be a JSON object with a `rules` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_firewall_rules(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_firewall_rules</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a database cluster's firewall rules (known as "trusted sources" in the control panel), send a PUT request to `/v2/databases/$DATABASE_ID/firewall` specifying which resources should be able to open connections to the database. You may limit connections to specific Droplets, Kubernetes clusters, or IP addresses. When a tag is provided, any Droplet or Kubernetes node with that tag applied to it will have access. The firewall is limited to 100 rules (or trusted sources). When possible, we recommend [placing your databases into a VPC network](https://docs.digitalocean.com/products/networking/vpc/) to limit access to them instead of using a firewall.
A successful
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, FirewallRule
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_firewall_rules(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    rules=[
        FirewallRule(
            type="ip_addr",
            value="192.168.1.1",
        ),
        FirewallRule(
            type="k8s",
            value="ff2a6c52-5a44-4b63-b99c-0e98e7a63d61",
        ),
        FirewallRule(
            type="droplet",
            value="163973392",
        ),
        FirewallRule(
            type="tag",
            value="backend",
            description="a backend tag",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**rules:** `typing.Optional[typing.List[FirewallRule]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_maintenancewindow</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To configure the window when automatic maintenance should be performed for a database cluster, send a PUT request to `/v2/databases/$DATABASE_ID/maintenance`.
A successful request will receive a 204 No Content status code with no body in response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, DatabaseMaintenanceWindow
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_maintenancewindow(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    request=DatabaseMaintenanceWindow(
        day="tuesday",
        hour="14:00",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Optional[DatabaseMaintenanceWindow]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">install_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To start the installation of updates for a database cluster, send a PUT request to `/v2/databases/$DATABASE_ID/install_update`.
A successful request will receive a 204 No Content status code with no body in response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.install_update(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_backups</a>(...) -> DatabasesListBackupsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the available backups of a PostgreSQL or MySQL database cluster, send a GET request to `/v2/databases/$DATABASE_ID/backups`.
**Note**: Backups are not supported for Caching or Valkey clusters.
The result will be a JSON object with a `backups key`. This will be set to an array of backup objects, each of which will contain the size of the backup and the timestamp at which it was created.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_backups(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_replicas</a>(...) -> DatabasesListReplicasResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the read-only replicas associated with a database cluster, send a GET request to `/v2/databases/$DATABASE_ID/replicas`.

**Note**: Read-only replicas are not supported for Caching or Valkey clusters.

The result will be a JSON object with a `replicas` key. This will be set to an array of database replica objects, each of which will contain the standard database replica attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_replicas(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">create_replica</a>(...) -> DatabasesCreateReplicaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a read-only replica for a PostgreSQL or MySQL database cluster, send a POST request to `/v2/databases/$DATABASE_ID/replicas` specifying the name it should be given, the size of the node to be used, and the region where it will be located.

**Note**: Read-only replicas are not supported for Caching or Valkey clusters.

The response will be a JSON object with a key called `replica`. The value of this will be an object that contains the standard attributes associated with a database replica. The initial value of the read-only replica's `status` attribute will be `forking`. When the replica is ready to receive traffic, this will transition to `active`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.create_replica(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    name="read-nyc3-01",
    region="nyc3",
    size="db-s-2vcpu-4gb",
    storage_size_mib=61440,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name to give the read-only replicating
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — A slug identifier for the region where the read-only replica will be located. If excluded, the replica will be placed in the same region as the cluster.
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[str]` — A slug identifier representing the size of the node for the read-only replica. The size of the replica must be at least as large as the node size for the database cluster from which it is replicating.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — A flat array of tag names as strings to apply to the read-only replica after it is created. Tag names can either be existing or new tags. <br><br>Requires `tag:create` scope.
    
</dd>
</dl>

<dl>
<dd>

**private_network_uuid:** `typing.Optional[str]` — A string specifying the UUID of the VPC to which the read-only replica will be assigned. If excluded, the replica will be assigned to your account's default VPC for the region. <br><br>Requires `vpc:read` scope.
    
</dd>
</dl>

<dl>
<dd>

**connection:** `typing.Optional[DatabaseReplicaConnection]` 
    
</dd>
</dl>

<dl>
<dd>

**private_connection:** `typing.Optional[DatabaseReplicaPrivateConnection]` 
    
</dd>
</dl>

<dl>
<dd>

**storage_size_mib:** `typing.Optional[int]` — Additional storage added to the cluster, in MiB. If null, no additional storage is added to the cluster, beyond what is provided as a base amount from the 'size' and any previously added additional storage.
    
</dd>
</dl>

<dl>
<dd>

**do_settings:** `typing.Optional[DatabaseReplicaDoSettings]` — DigitalOcean-specific settings for the read-only replica, including custom service CNAMEs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_events_logs</a>(...) -> DatabasesListEventsLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the cluster events, send a GET request to
`/v2/databases/$DATABASE_ID/events`.

The result will be a JSON object with a `events` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_events_logs(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_replica</a>(...) -> DatabasesGetReplicaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing database replica, send a GET request to `/v2/databases/$DATABASE_ID/replicas/$REPLICA_NAME`.

**Note**: Read-only replicas are not supported for Caching or Valkey clusters.

The response will be a JSON object with a `replica key`. This will be set to an object containing the standard database replica attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_replica(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    replica_name="read-nyc3-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**replica_name:** `str` — The name of the database replica.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">destroy_replica</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy a specific read-only replica, send a DELETE request to `/v2/databases/$DATABASE_ID/replicas/$REPLICA_NAME`.

**Note**: Read-only replicas are not supported for Caching or Valkey clusters.

A status of 204 will be given. This indicates that the request was processed successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.destroy_replica(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    replica_name="read-nyc3-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**replica_name:** `str` — The name of the database replica.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">promote_replica</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To promote a specific read-only replica, send a PUT request to `/v2/databases/$DATABASE_ID/replicas/$REPLICA_NAME/promote`.

**Note**: Read-only replicas are not supported for Caching or Valkey clusters.

A status of 204 will be given. This indicates that the request was processed successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.promote_replica(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    replica_name="read-nyc3-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**replica_name:** `str` — The name of the database replica.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_users</a>(...) -> DatabasesListUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the users for your database cluster, send a GET request to
`/v2/databases/$DATABASE_ID/users`.

Note: User management is not supported for Caching or Valkey clusters.

The result will be a JSON object with a `users` key. This will be set to an array
of database user objects, each of which will contain the standard database user attributes.
User passwords will not show without the `database:view_credentials` scope.

For MySQL clusters, additional options will be contained in the mysql_settings object.

For MongoDB clusters, additional information will be contained in the mongo_user_settings object
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_users(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">add_user</a>(...) -> DatabasesAddUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add a new database user, send a POST request to `/v2/databases/$DATABASE_ID/users`
with the desired username.

Note: User management is not supported for Caching or Valkey clusters.

When adding a user to a MySQL cluster, additional options can be configured in the
`mysql_settings` object.

When adding a user to a Kafka cluster, additional options can be configured in
the `settings` object.

 When adding a user to a MongoDB cluster, additional options can be configured in
the `settings.mongo_user_settings` object.

The response will be a JSON object with a key called `user`. The value of this will be an
object that contains the standard attributes associated with a database user including
its randomly generated password.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.add_user(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    name="app-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of a database user.
    
</dd>
</dl>

<dl>
<dd>

**role:** `typing.Optional[DatabaseUserRole]` 

A string representing the database user's role. The value will be either
"primary" or "normal".
    
</dd>
</dl>

<dl>
<dd>

**password:** `typing.Optional[str]` — A randomly generated password for the database user.<br>Requires `database:view_credentials` scope.
    
</dd>
</dl>

<dl>
<dd>

**access_cert:** `typing.Optional[str]` — Access certificate for TLS client authentication. (Kafka only)
    
</dd>
</dl>

<dl>
<dd>

**access_key:** `typing.Optional[str]` — Access key for TLS client authentication. (Kafka only)
    
</dd>
</dl>

<dl>
<dd>

**mysql_settings:** `typing.Optional[MysqlSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**settings:** `typing.Optional[UserSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**readonly:** `typing.Optional[bool]` 

(To be deprecated: use settings.mongo_user_settings.role instead for access controls to MongoDB databases). 
For MongoDB clusters, set to `true` to create a read-only user.
This option is not currently supported for other database engines.
           
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_user</a>(...) -> DatabasesGetUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing database user, send a GET request to
`/v2/databases/$DATABASE_ID/users/$USERNAME`.

Note: User management is not supported for Caching or Valkey clusters.

The response will be a JSON object with a `user` key. This will be set to an object
containing the standard database user attributes. The user's password will not show
up unless the `database:view_credentials` scope is present.

For MySQL clusters, additional options will be contained in the `mysql_settings`
object.

For Kafka clusters, additional options will be contained in the `settings` object.

For MongoDB clusters, additional information will be contained in the mongo_user_settings object
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_user(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    username="app-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**username:** `str` — The name of the database user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_user</a>(...) -> DatabasesUpdateUserResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an existing database user, send a PUT request to `/v2/databases/$DATABASE_ID/users/$USERNAME`
with the desired settings.

**Note**: only `settings` can be updated via this type of request. If you wish to change the name of a user,
you must recreate a new user.

The response will be a JSON object with a key called `user`. The value of this will be an
object that contains the name of the update database user, along with the `settings` object that
has been updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, UserSettings, UserSettingsAclItem
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_user(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    username="app-01",
    settings=UserSettings(
        acl=[
            UserSettingsAclItem(
                id="acl128aaaa99239",
                topic="customer-events",
                permission="produceconsume",
            ),
            UserSettingsAclItem(
                id="acl293098flskdf",
                topic="customer-events.*",
                permission="produce",
            ),
            UserSettingsAclItem(
                id="acl128ajei20123",
                topic="customer-events",
                permission="consume",
            )
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**username:** `str` — The name of the database user.
    
</dd>
</dl>

<dl>
<dd>

**settings:** `typing.Optional[UserSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete_user</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove a specific database user, send a DELETE request to
`/v2/databases/$DATABASE_ID/users/$USERNAME`.

A status of 204 will be given. This indicates that the request was processed
successfully, but that no response body is needed.

Note: User management is not supported for Caching or Valkey clusters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete_user(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    username="app-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**username:** `str` — The name of the database user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">reset_auth</a>(...) -> DatabasesResetAuthResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To reset the password for a database user, send a POST request to
`/v2/databases/$DATABASE_ID/users/$USERNAME/reset_auth`.

For `mysql` databases, the authentication method can be specifying by
including a key in the JSON body called `mysql_settings` with the `auth_plugin`
value specified.

The response will be a JSON object with a `user` key. This will be set to an
object containing the standard database user attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, MysqlSettings
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.reset_auth(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    username="app-01",
    mysql_settings=MysqlSettings(
        auth_plugin="caching_sha2_password",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**username:** `str` — The name of the database user.
    
</dd>
</dl>

<dl>
<dd>

**mysql_settings:** `typing.Optional[MysqlSettings]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list</a>(...) -> DatabasesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the databases in a clusters, send a GET request to
`/v2/databases/$DATABASE_ID/dbs`.

The result will be a JSON object with a `dbs` key. This will be set to an array
of database objects, each of which will contain the standard database attributes.

Note: Database management is not supported for Caching or Valkey clusters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">add</a>(...) -> DatabasesAddResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add a new database to an existing cluster, send a POST request to
`/v2/databases/$DATABASE_ID/dbs`.

Note: Database management is not supported for Caching or Valkey clusters.

The response will be a JSON object with a key called `db`. The value of this will be
an object that contains the standard attributes associated with a database.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.add(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    name="alpha",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request:** `Database` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get</a>(...) -> DatabasesGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing database cluster, send a GET request to
`/v2/databases/$DATABASE_ID/dbs/$DB_NAME`.

Note: Database management is not supported for Caching or Valkey clusters.

The response will be a JSON object with a `db` key. This will be set to an object
containing the standard database attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    database_name="alpha",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**database_name:** `str` — The name of the database.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a specific database, send a DELETE request to
`/v2/databases/$DATABASE_ID/dbs/$DB_NAME`.

A status of 204 will be given. This indicates that the request was processed
successfully, but that no response body is needed.

Note: Database management is not supported for Caching or Valkey clusters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    database_name="alpha",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**database_name:** `str` — The name of the database.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_connectionpools</a>(...) -> ConnectionPools</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the connection pools available to a PostgreSQL database cluster, send a GET request to `/v2/databases/$DATABASE_ID/pools`.
The result will be a JSON object with a `pools` key. This will be set to an array of connection pool objects.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_connectionpools(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">add_connectionpool</a>(...) -> DatabasesAddConnectionPoolResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

For PostgreSQL database clusters, connection pools can be used to allow a
database to share its idle connections. The popular PostgreSQL connection
pooling utility PgBouncer is used to provide this service. [See here for more information](https://docs.digitalocean.com/products/databases/postgresql/how-to/manage-connection-pools/)
about how and why to use PgBouncer connection pooling including
details about the available transaction modes.

To add a new connection pool to a PostgreSQL database cluster, send a POST
request to `/v2/databases/$DATABASE_ID/pools` specifying a name for the pool,
the user to connect with, the database to connect to, as well as its desired
size and transaction mode.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.add_connectionpool(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    name="backend-pool",
    mode="transaction",
    size=10,
    db="defaultdb",
    user="doadmin",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request:** `ConnectionPool` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_connectionpool</a>(...) -> DatabasesGetConnectionPoolResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing connection pool for a PostgreSQL database cluster, send a GET request to `/v2/databases/$DATABASE_ID/pools/$POOL_NAME`.
The response will be a JSON object with a `pool` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_connectionpool(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    pool_name="backend-pool",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**pool_name:** `str` — The name used to identify the connection pool.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_connectionpool</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a connection pool for a PostgreSQL database cluster, send a PUT request to  `/v2/databases/$DATABASE_ID/pools/$POOL_NAME`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_connectionpool(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    pool_name="backend-pool",
    mode="transaction",
    size=10,
    db="defaultdb",
    user="doadmin",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**pool_name:** `str` — The name used to identify the connection pool.
    
</dd>
</dl>

<dl>
<dd>

**mode:** `str` — The PGBouncer transaction mode for the connection pool. The allowed values are session, transaction, and statement.
    
</dd>
</dl>

<dl>
<dd>

**size:** `int` — The desired size of the PGBouncer connection pool. The maximum allowed size is determined by the size of the cluster's primary node. 25 backend server connections are allowed for every 1GB of RAM. Three are reserved for maintenance. For example, a primary node with 1 GB of RAM allows for a maximum of 22 backend server connections while one with 4 GB would allow for 97. Note that these are shared across all connection pools in a cluster.
    
</dd>
</dl>

<dl>
<dd>

**db:** `str` — The database for use with the connection pool.
    
</dd>
</dl>

<dl>
<dd>

**user:** `typing.Optional[str]` — The name of the user for use with the connection pool. When excluded, all sessions connect to the database as the inbound user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete_connectionpool</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a specific connection pool for a PostgreSQL database cluster, send
a DELETE request to `/v2/databases/$DATABASE_ID/pools/$POOL_NAME`.

A status of 204 will be given. This indicates that the request was processed
successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete_connectionpool(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    pool_name="backend-pool",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**pool_name:** `str` — The name used to identify the connection pool.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_evictionpolicy</a>(...) -> DatabasesGetEvictionPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the configured eviction policy for an existing Caching or Valkey cluster, send a GET request to `/v2/databases/$DATABASE_ID/eviction_policy`.
The response will be a JSON object with an `eviction_policy` key. This will be set to a string representing the eviction policy.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_evictionpolicy(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_evictionpolicy</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To configure an eviction policy for an existing Caching or Valkey cluster, send a PUT request to `/v2/databases/$DATABASE_ID/eviction_policy` specifying the desired policy.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_evictionpolicy(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    eviction_policy="allkeys_lru",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**eviction_policy:** `EvictionPolicyModel` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_sql_mode</a>(...) -> SqlMode</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the configured SQL modes for an existing MySQL cluster, send a GET request to `/v2/databases/$DATABASE_ID/sql_mode`.
The response will be a JSON object with a `sql_mode` key. This will be set to a string representing the configured SQL modes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_sql_mode(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_sql_mode</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To configure the SQL modes for an existing MySQL cluster, send a PUT request to `/v2/databases/$DATABASE_ID/sql_mode` specifying the desired modes. See the official MySQL 8 documentation for a [full list of supported SQL modes](https://dev.mysql.com/doc/refman/8.0/en/sql-mode.html#sql-mode-full).
A successful request will receive a 204 No Content status code with no body in response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_sql_mode(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    sql_mode="ANSI,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION,NO_ZERO_DATE,NO_ZERO_IN_DATE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request:** `SqlMode` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_major_version</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To upgrade the major version of a database, send a PUT request to `/v2/databases/$DATABASE_ID/upgrade`, specifying the target version.
A successful request will receive a 204 No Content status code with no body in response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_major_version(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    version="14",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[Version]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_autoscale</a>(...) -> DatabasesGetAutoscaleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the autoscale configuration for an existing database cluster, send a GET request to `/v2/databases/$DATABASE_ID/autoscale`.
The response will be a JSON object with autoscaling configuration details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_autoscale(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_autoscale</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To configure autoscale settings for an existing database cluster, send a PUT request to `/v2/databases/$DATABASE_ID/autoscale`, specifying the autoscale configuration.
A successful request will receive a 204 No Content status code with no body in response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, DatabaseAutoscaleParamsStorage
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_autoscale(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    storage=DatabaseAutoscaleParamsStorage(
        enabled=True,
        threshold_percent=80,
        increment_gib=10,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request:** `DatabaseAutoscaleParams` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_kafka_topics</a>(...) -> DatabasesListKafkaTopicsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of a Kafka cluster's topics, send a GET request to
`/v2/databases/$DATABASE_ID/topics`.

The result will be a JSON object with a `topics` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_kafka_topics(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">create_kafka_topic</a>(...) -> DatabasesCreateKafkaTopicResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a topic attached to a Kafka cluster, send a POST request to
`/v2/databases/$DATABASE_ID/topics`.

The result will be a JSON object with a `topic` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, KafkaTopicConfig
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.create_kafka_topic(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    name="customer-events",
    config=KafkaTopicConfig(
        retention_bytes=-1,
        retention_ms=100000,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the Kafka topic.
    
</dd>
</dl>

<dl>
<dd>

**replication_factor:** `typing.Optional[int]` — The number of nodes to replicate data across the cluster.
    
</dd>
</dl>

<dl>
<dd>

**partition_count:** `typing.Optional[int]` — The number of partitions available for the topic. On update, this value can only be increased.
    
</dd>
</dl>

<dl>
<dd>

**config:** `typing.Optional[KafkaTopicConfig]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_kafka_topic</a>(...) -> DatabasesGetKafkaTopicResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a given topic by name from the set of a Kafka cluster's topics,
send a GET request to `/v2/databases/$DATABASE_ID/topics/$TOPIC_NAME`.

The result will be a JSON object with a `topic` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_kafka_topic(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    topic_name="customer-events",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**topic_name:** `str` — The name used to identify the Kafka topic.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_kafka_topic</a>(...) -> DatabasesUpdateKafkaTopicResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a topic attached to a Kafka cluster, send a PUT request to
`/v2/databases/$DATABASE_ID/topics/$TOPIC_NAME`.

The result will be a JSON object with a `topic` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, KafkaTopicConfig
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_kafka_topic(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    topic_name="customer-events",
    config=KafkaTopicConfig(
        retention_bytes=-1,
        retention_ms=100000,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**topic_name:** `str` — The name used to identify the Kafka topic.
    
</dd>
</dl>

<dl>
<dd>

**replication_factor:** `typing.Optional[int]` — The number of nodes to replicate data across the cluster.
    
</dd>
</dl>

<dl>
<dd>

**partition_count:** `typing.Optional[int]` — The number of partitions available for the topic. On update, this value can only be increased.
    
</dd>
</dl>

<dl>
<dd>

**config:** `typing.Optional[KafkaTopicConfig]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete_kafka_topic</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a single topic within a Kafka cluster, send a DELETE request
to `/v2/databases/$DATABASE_ID/topics/$TOPIC_NAME`.

A status of 204 will be given. This indicates that the request was
processed successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete_kafka_topic(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    topic_name="customer-events",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**topic_name:** `str` — The name used to identify the Kafka topic.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_logsink</a>(...) -> DatabasesListLogsinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list logsinks for a database cluster, send a GET request to
`/v2/databases/$DATABASE_ID/logsink`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_logsink(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">create_logsink</a>(...) -> DatabasesCreateLogsinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create logsink for a database cluster, send a POST request to
`/v2/databases/$DATABASE_ID/logsink`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ElasticsearchLogsink
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.create_logsink(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    sink_name="logs-sink",
    sink_type="opensearch",
    config=ElasticsearchLogsink(
        url="https://user:passwd@192.168.0.1:25060",
        index_prefix="opensearch-logs",
        index_days_max=5,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**sink_name:** `typing.Optional[str]` — The name of the Logsink
    
</dd>
</dl>

<dl>
<dd>

**sink_type:** `typing.Optional[LogsinkBaseSinkType]` 

Type of logsink integration.

- Use `datadog` for Datadog integration **only with MongoDB clusters**.
- For non-MongoDB clusters, use `rsyslog` for general syslog forwarding.
- Other supported types include `elasticsearch` and `opensearch`.

More details about the configuration can be found in the `config` property.
    
</dd>
</dl>

<dl>
<dd>

**config:** `typing.Optional[LogsinkCreateConfig]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_logsink</a>(...) -> LogsinkSchema</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a logsink for a database cluster, send a GET request to
`/v2/databases/$DATABASE_ID/logsink/$LOGSINK_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_logsink(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    logsink_id="50484ec3-19d6-4cd3-b56f-3b0381c289a6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**logsink_id:** `str` — A unique identifier for a logsink of a database cluster
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_logsink</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a logsink for a database cluster, send a PUT request to
`/v2/databases/$DATABASE_ID/logsink/$LOGSINK_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, RsyslogLogsink
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_logsink(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    logsink_id="50484ec3-19d6-4cd3-b56f-3b0381c289a6",
    config=RsyslogLogsink(
        server="192.168.0.1",
        port=514,
        tls=False,
        format="rfc3164",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**logsink_id:** `str` — A unique identifier for a logsink of a database cluster
    
</dd>
</dl>

<dl>
<dd>

**config:** `LogsinkUpdateConfig` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete_logsink</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a logsink for a database cluster, send a DELETE request to
`/v2/databases/$DATABASE_ID/logsink/$LOGSINK_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete_logsink(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    logsink_id="50484ec3-19d6-4cd3-b56f-3b0381c289a6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**logsink_id:** `str` — A unique identifier for a logsink of a database cluster
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_kafka_schemas</a>(...) -> DatabasesListKafkaSchemasResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all schemas for a Kafka cluster, send a GET request to
`/v2/databases/$DATABASE_ID/schema-registry`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_kafka_schemas(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">create_kafka_schema</a>(...) -> KafkaSchemaVerbose</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a Kafka schema for a database cluster, send a POST request to
`/v2/databases/$DATABASE_ID/schema-registry`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.create_kafka_schema(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    subject_name="customer-schema",
    schema_type="AVRO",
    schema="{\n  \"type\": \"record\",\n  \"name\": \"Customer\",\n  \"fields\": [\n    {\"name\": \"id\", \"type\": \"string\"},\n    {\"name\": \"name\", \"type\": \"string\"},\n    {\"name\": \"email\", \"type\": \"string\"},\n    {\"name\": \"created_at\", \"type\": \"long\"}\n  ]\n}\n",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**subject_name:** `typing.Optional[str]` — The name of the schema subject.
    
</dd>
</dl>

<dl>
<dd>

**schema_type:** `typing.Optional[DatabaseKafkaSchemaCreateSchemaType]` — The type of the schema.
    
</dd>
</dl>

<dl>
<dd>

**schema:** `typing.Optional[str]` — The schema definition in the specified format.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_kafka_schema</a>(...) -> KafkaSchemaVersionVerbose</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a specific schema by subject name for a Kafka cluster, send a GET request to
`/v2/databases/$DATABASE_ID/schema-registry/$SUBJECT_NAME`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_kafka_schema(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    subject_name="customer-schema",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**subject_name:** `str` — The name of the Kafka schema subject.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete_kafka_schema</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a specific schema by subject name for a Kafka cluster, send a DELETE request to
`/v2/databases/$DATABASE_ID/schema-registry/$SUBJECT_NAME`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete_kafka_schema(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    subject_name="customer-schema",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**subject_name:** `str` — The name of the Kafka schema subject.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_kafka_schema_version</a>(...) -> KafkaSchemaVersionVerbose</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a specific schema by subject name for a Kafka cluster, send a GET request to
`/v2/databases/$DATABASE_ID/schema-registry/$SUBJECT_NAME/versions/$VERSION`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_kafka_schema_version(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    subject_name="customer-schema",
    version="1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**subject_name:** `str` — The name of the Kafka schema subject.
    
</dd>
</dl>

<dl>
<dd>

**version:** `str` — The version of the Kafka schema subject.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_kafka_schema_config</a>(...) -> DatabasesGetKafkaSchemaConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the Schema Registry configuration for a Kafka cluster, send a GET request to
`/v2/databases/$DATABASE_ID/schema-registry/config`.
The response is a JSON object with a `compatibility_level` key, which is set to an object
containing any database configuration parameters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_kafka_schema_config(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_kafka_schema_config</a>(...) -> DatabasesUpdateKafkaSchemaConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the Schema Registry configuration for a Kafka cluster, send a PUT request to
`/v2/databases/$DATABASE_ID/schema-registry/config`.
The response is a JSON object with a `compatibility_level` key, which is set to an object
containing any database configuration parameters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_kafka_schema_config(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    compatibility_level="BACKWARD",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**compatibility_level:** `DatabasesUpdateKafkaSchemaConfigRequestCompatibilityLevel` — The compatibility level of the schema registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_kafka_schema_subject_config</a>(...) -> DatabasesGetKafkaSchemaSubjectConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the Schema Registry configuration for a Subject of a Kafka cluster, send a GET request to
`/v2/databases/$DATABASE_ID/schema-registry/config/$SUBJECT_NAME`.
The response is a JSON object with a `compatibility_level` key, which is set to an object
containing any database configuration parameters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_kafka_schema_subject_config(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    subject_name="customer-schema",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**subject_name:** `str` — The name of the Kafka schema subject.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_kafka_schema_subject_config</a>(...) -> DatabasesUpdateKafkaSchemaSubjectConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the Schema Registry configuration for a Subject of a Kafka cluster, send a PUT request to
`/v2/databases/$DATABASE_ID/schema-registry/config/$SUBJECT_NAME`.
The response is a JSON object with a `compatibility_level` key, which is set to an object
containing any database configuration parameters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_kafka_schema_subject_config(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    subject_name="customer-schema",
    compatibility_level="BACKWARD",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**subject_name:** `str` — The name of the Kafka schema subject.
    
</dd>
</dl>

<dl>
<dd>

**compatibility_level:** `DatabasesUpdateKafkaSchemaSubjectConfigRequestCompatibilityLevel` — The compatibility level of the schema registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">get_cluster_metrics_credentials</a>() -> DatabasesGetClusterMetricsCredentialsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show the credentials for all database clusters' metrics endpoints, send a GET request to `/v2/databases/metrics/credentials`. The result will be a JSON object with a `credentials` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.get_cluster_metrics_credentials()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">update_cluster_metrics_credentials</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the credentials for all database clusters' metrics endpoints, send a PUT request to `/v2/databases/metrics/credentials`. A successful request will receive a 204 No Content status code  with no body in response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, DatabasesBasicAuthCredentials
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.update_cluster_metrics_credentials(
    credentials=DatabasesBasicAuthCredentials(
        basic_auth_username="new_username",
        basic_auth_password="new_password",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `DatabaseMetricsCredentials` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">list_opeasearch_indexes</a>(...) -> DatabasesListOpeasearchIndexesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of a OpenSearch cluster's indexes, send a GET request to
`/v2/databases/$DATABASE_ID/indexes`.

The result will be a JSON object with a `indexes` key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.list_opeasearch_indexes(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.databases.<a href="src/pydo/databases/client.py">delete_opensearch_index</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a single index within OpenSearch cluster, send a DELETE request
to `/v2/databases/$DATABASE_ID/indexes/$INDEX_NAME`.

A status of 204 will be given. This indicates that the request was
processed successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.databases.delete_opensearch_index(
    database_cluster_uuid="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    index_name="logs-*",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_cluster_uuid:** `str` — A unique identifier for a database cluster.
    
</dd>
</dl>

<dl>
<dd>

**index_name:** `str` — The name of the OpenSearch index.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Dedicated Inference
<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_get</a>(...) -> DedicatedInferencesGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve an existing Dedicated Inference by ID. Send a GET request to
`/v2/dedicated-inferences/{dedicated_inference_id}`. The status in the response
is one of active, new, provisioning, updating, deleting, or error.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_get(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an existing Dedicated Inference. Send a DELETE request to
`/v2/dedicated-inferences/{dedicated_inference_id}`. The response 202 Accepted
indicates the request was accepted for processing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_delete(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_patch</a>(...) -> DedicatedInferencesPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an existing Dedicated Inference. Send a PATCH request to
`/v2/dedicated-inferences/{dedicated_inference_id}` with updated `spec` and/or
`access_tokens`. Status will move to updating and return to active when done.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_patch(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**spec:** `typing.Optional[DedicatedInferenceSpec]` 
    
</dd>
</dl>

<dl>
<dd>

**access_tokens:** `typing.Optional[DedicatedInferenceUpdateRequestAccessTokens]` — Provider tokens for model access (e.g. gated Hugging Face models).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_list</a>(...) -> DedicatedInferencesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all Dedicated Inference instances for your team. Send a GET request to
`/v2/dedicated-inferences`. You may filter by region and use page and per_page
for pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[DedicatedInferencesListRequestRegion]` — Filter by region. Dedicated Inference is only available in nyc2, tor1, and atl1.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_create</a>(...) -> DedicatedInferencesCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new Dedicated Inference for your team. Send a POST request to
`/v2/dedicated-inferences` with a `spec` object (version, name, region, vpc,
enable_public_endpoint, model_deployments) and optional `access_tokens` (e.g.
hugging_face_token for gated models). The response code 202 Accepted indicates
the request was accepted for processing; it does not indicate success or failure.
The token value is returned only on create; store it securely.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, DedicatedInferenceSpec, DedicatedInferenceSpecVpc, ModelDeploymentSpec
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_create(
    spec=DedicatedInferenceSpec(
        version=1,
        name="new-dedicated-inference",
        region="atl1",
        vpc=DedicatedInferenceSpecVpc(
            uuid_="997615ce-132d-4bae-9270-9ee21b395e5d",
        ),
        enable_public_endpoint=True,
        model_deployments=[
            ModelDeploymentSpec()
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**spec:** `DedicatedInferenceSpec` 
    
</dd>
</dl>

<dl>
<dd>

**access_tokens:** `typing.Optional[typing.Dict[str, str]]` — Key-value pairs for provider tokens (e.g. Hugging Face).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_list_accelerators</a>(...) -> DedicatedInferencesListAcceleratorsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all accelerators (GPUs) in use by a Dedicated Inference instance. Send a
GET request to `/v2/dedicated-inferences/{dedicated_inference_id}/accelerators`.
Optionally filter by slug and use page/per_page for pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_list_accelerators(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
    slug="gpu-mi300x1-192gb",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**slug:** `typing.Optional[str]` — Filter accelerators by GPU slug.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_get_accelerator</a>(...) -> DedicatedInferenceAccelerator</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a single accelerator by ID for a Dedicated Inference instance. Send a
GET request to `/v2/dedicated-inferences/{dedicated_inference_id}/accelerators/{accelerator_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_get_accelerator(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
    accelerator_id="5b5c619c-359c-44ca-87e2-47e98170c02f",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**accelerator_id:** `str` — A unique identifier for a Dedicated Inference accelerator.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_get_ca</a>(...) -> DedicatedInferencesGetCaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the CA certificate for a Dedicated Inference instance (base64-encoded).
Required for private endpoint connectivity. Send a GET request to
`/v2/dedicated-inferences/{dedicated_inference_id}/ca`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_get_ca(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_list_tokens</a>(...) -> DedicatedInferencesListTokensResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all access tokens for a Dedicated Inference instance. Token values are
not returned; only id, name, created_at, and is_managed. Send a GET request to
`/v2/dedicated-inferences/{dedicated_inference_id}/tokens`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_list_tokens(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_create_tokens</a>(...) -> DedicatedInferencesCreateTokensResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new access token for a Dedicated Inference instance. Send a POST
request to `/v2/dedicated-inferences/{dedicated_inference_id}/tokens` with a
`name`. The token value is returned only once in the response; store it securely.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_create_tokens(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
    name="new-inference-token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Name for the new token.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_delete_tokens</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Revoke (delete) an access token for a Dedicated Inference instance. Send a
DELETE request to `/v2/dedicated-inferences/{dedicated_inference_id}/tokens/{token_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_delete_tokens(
    dedicated_inference_id="6b5c619c-359c-44ca-87e2-47e98170c01d",
    token_id="f11d4795-c1db-4ac3-9aa6-a0ea3c58877e",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dedicated_inference_id:** `str` — A unique identifier for a Dedicated Inference instance.
    
</dd>
</dl>

<dl>
<dd>

**token_id:** `str` — A unique identifier for a Dedicated Inference access token.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_list_sizes</a>() -> DedicatedInferenceSizesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get available Dedicated Inference sizes and pricing for supported GPUs. Send a
GET request to `/v2/dedicated-inferences/sizes`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_list_sizes()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dedicated_inference.<a href="src/pydo/dedicated_inference/client.py">dedicated_inferences_get_gpu_model_config</a>() -> DedicatedInferenceGpuModelConfigsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get supported GPU and model configurations for Dedicated Inference. Use this to
discover supported GPU slugs and model slugs (e.g. Hugging Face). Send a GET
request to `/v2/dedicated-inferences/gpu-model-config`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.dedicated_inference.dedicated_inferences_get_gpu_model_config()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Domains
<details><summary><code>client.domains.<a href="src/pydo/domains/client.py">list</a>(...) -> DomainsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all of the domains in your account, send a GET request to `/v2/domains`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domains.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domains.<a href="src/pydo/domains/client.py">create</a>(...) -> DomainsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new domain, send a POST request to `/v2/domains`. Set the "name"
attribute to the domain name you are adding. Optionally, you may set the
"ip_address" attribute, and an A record will be automatically created pointing
to the apex domain.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domains.create(
    name="example.com",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Domain` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domains.<a href="src/pydo/domains/client.py">get</a>(...) -> DomainsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get details about a specific domain, send a GET request to `/v2/domains/$DOMAIN_NAME`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domains.get(
    domain_name="example.com",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domains.<a href="src/pydo/domains/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a domain, send a DELETE request to `/v2/domains/$DOMAIN_NAME`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domains.delete(
    domain_name="example.com",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Domain Records
<details><summary><code>client.domain_records.<a href="src/pydo/domain_records/client.py">domains_list_records</a>(...) -> DomainsListRecordsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a listing of all records configured for a domain, send a GET request to `/v2/domains/$DOMAIN_NAME/records`.
The list of records returned can be filtered by using the `name` and `type` query parameters. For example, to only include A records for a domain, send a GET request to `/v2/domains/$DOMAIN_NAME/records?type=A`. `name` must be a fully qualified record name. For example, to only include records matching `sub.example.com`, send a GET request to `/v2/domains/$DOMAIN_NAME/records?name=sub.example.com`. Both name and type may be used together.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domain_records.domains_list_records(
    domain_name="example.com",
    name="sub.example.com",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — A fully qualified record name. For example, to only include records matching sub.example.com, send a GET request to `/v2/domains/$DOMAIN_NAME/records?name=sub.example.com`.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[DomainsListRecordsRequestType]` — The type of the DNS record. For example: A, CNAME, TXT, ...
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domain_records.<a href="src/pydo/domain_records/client.py">domains_create_record</a>(...) -> DomainsCreateRecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new record to a domain, send a POST request to
`/v2/domains/$DOMAIN_NAME/records`.

The request must include all of the required fields for the domain record type
being added.

See the [attribute table](#tag/Domain-Records) for details regarding record
types and their respective required attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, DomainRecordA
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domain_records.domains_create_record(
    domain_name="example.com",
    request=DomainRecordA(
        type="A",
        name="www",
        data="162.10.66.0",
        ttl=1800,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**request:** `DomainsCreateRecordRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domain_records.<a href="src/pydo/domain_records/client.py">domains_get_record</a>(...) -> DomainsGetRecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a specific domain record, send a GET request to `/v2/domains/$DOMAIN_NAME/records/$RECORD_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domain_records.domains_get_record(
    domain_name="example.com",
    domain_record_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**domain_record_id:** `int` — The unique identifier of the domain record.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domain_records.<a href="src/pydo/domain_records/client.py">domains_update_record</a>(...) -> DomainsUpdateRecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an existing record, send a PUT request to
`/v2/domains/$DOMAIN_NAME/records/$DOMAIN_RECORD_ID`. Any attribute valid for
the record type can be set to a new value for the record.

See the [attribute table](#tag/Domain-Records) for details regarding record
types and their respective attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domain_records.domains_update_record(
    domain_name="example.com",
    domain_record_id=1,
    type="CNAME",
    name="blog",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**domain_record_id:** `int` — The unique identifier of the domain record.
    
</dd>
</dl>

<dl>
<dd>

**request:** `DomainRecord` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domain_records.<a href="src/pydo/domain_records/client.py">domains_delete_record</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a record for a domain, send a DELETE request to
`/v2/domains/$DOMAIN_NAME/records/$DOMAIN_RECORD_ID`.

The record will be deleted and the response status will be a 204. This
indicates a successful request with no body returned.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domain_records.domains_delete_record(
    domain_name="example.com",
    domain_record_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**domain_record_id:** `int` — The unique identifier of the domain record.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.domain_records.<a href="src/pydo/domain_records/client.py">domains_patch_record</a>(...) -> DomainsPatchRecordResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an existing record, send a PATCH request to
`/v2/domains/$DOMAIN_NAME/records/$DOMAIN_RECORD_ID`. Any attribute valid for
the record type can be set to a new value for the record.

See the [attribute table](#tag/Domain-Records) for details regarding record
types and their respective attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.domain_records.domains_patch_record(
    domain_name="example.com",
    domain_record_id=1,
    type="A",
    name="blog",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**domain_name:** `str` — The name of the domain itself.
    
</dd>
</dl>

<dl>
<dd>

**domain_record_id:** `int` — The unique identifier of the domain record.
    
</dd>
</dl>

<dl>
<dd>

**request:** `DomainRecord` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Droplets
<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list</a>(...) -> DropletsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all Droplets in your account, send a GET request to `/v2/droplets`.

The response body will be a JSON object with a key of `droplets`. This will be
set to an array containing objects each representing a Droplet. These will
contain the standard Droplet attributes.

Note: results are paginated. Use `per_page` and `page` to walk through large
fleets, and check `meta.total` for the full count across all pages.

### Filtering Results by Tag

It's possible to request filtered results by including certain query parameters.
To only list Droplets assigned to a specific tag, include the `tag_name` query
parameter set to the name of the tag in your GET request. For example,
`/v2/droplets?tag_name=$TAG_NAME`.

### GPU Droplets

By default, only non-GPU Droplets are returned. To list only GPU Droplets, set
the `type` query parameter to `gpus`. For example, `/v2/droplets?type=gpus`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list(
    tag_name="env:prod",
    name="web-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**tag_name:** `typing.Optional[str]` — Used to filter Droplets by a specific tag. Can not be combined with `name` or `type`.<br>Requires `tag:read` scope.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Used to filter list response by Droplet name returning only exact matches. It is case-insensitive and can not be combined with `tag_name`.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[DropletsListRequestType]` — When `type` is set to `gpus`, only GPU Droplets will be returned. By default, only non-GPU Droplets are returned. Can not be combined with `tag_name`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">create</a>(...) -> DropletsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new Droplet, send a POST request to `/v2/droplets` setting the
required attributes.

A Droplet will be created using the provided information. The response body
will contain a JSON object with a key called `droplet`. The value will be an
object containing the standard attributes for your new Droplet. The response
code, 202 Accepted, does not indicate the success or failure of the operation,
just that the request has been accepted for processing. The `actions` returned
as part of the response's `links` object can be used to check the status
of the Droplet create event.

### Create Multiple Droplets

Creating multiple Droplets is very similar to creating a single Droplet.
Instead of sending `name` as a string, send `names` as an array of strings. A
Droplet will be created for each name you send using the associated
information. Up to ten Droplets may be created this way at a time.

Rather than returning a single Droplet, the response body will contain a JSON
array with a key called `droplets`. This will be set to an array of JSON
objects, each of which will contain the standard Droplet attributes. The
response code, 202 Accepted, does not indicate the success or failure of any
operation, just that the request has been accepted for processing. The array
of `actions` returned as part of the response's `links` object can be used to
check the status of each individual Droplet create event.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, DropletSingleCreate
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.create(
    request=DropletSingleCreate(
        region="nyc3",
        size="s-1vcpu-1gb",
        image="ubuntu-20-04-x64",
        ssh_keys=[
            289794,
            "3b:16:e4:bf:8b:00:8b:b8:59:8c:a9:d3:f0:19:fa:45"
        ],
        backups=True,
        ipv6=True,
        monitoring=True,
        tags=[
            "env:prod",
            "web"
        ],
        user_data="#cloud-config\nruncmd:\n  - touch /test.txt\n",
        vpc_uuid="760e09ef-dc84-11e8-981e-3cfdfeaae000",
        name="example.com",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `DropletsCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">destroy_bytag</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete **all** Droplets assigned to a specific tag, include the `tag_name`
query parameter set to the name of the tag in your DELETE request. For
example, `/v2/droplets?tag_name=$TAG_NAME`.

This endpoint requires `tag:read` scope.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.destroy_bytag(
    tag_name="env:test",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tag_name:** `str` — Specifies Droplets to be deleted by tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">get</a>(...) -> DropletsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an individual Droplet, send a GET request to
`/v2/droplets/$DROPLET_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.get(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">destroy</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a Droplet, send a DELETE request to `/v2/droplets/$DROPLET_ID`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.destroy(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_backups</a>(...) -> DropletsListBackupsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve any backups associated with a Droplet, send a GET request to
`/v2/droplets/$DROPLET_ID/backups`.

You will get back a JSON object that has a `backups` key. This will be set to
an array of backup objects, each of which contain the standard
Droplet backup attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_backups(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">get_backup_policy</a>(...) -> DropletsGetBackupPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an individual Droplet's backup policy, send a GET
request to `/v2/droplets/$DROPLET_ID/backups/policy`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.get_backup_policy(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_backup_policies</a>(...) -> DropletsListBackupPoliciesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list information about the backup policies for all Droplets in the account,
send a GET request to `/v2/droplets/backups/policies`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_backup_policies()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_supported_backup_policies</a>() -> DropletsListSupportedBackupPoliciesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all supported Droplet backup policies, send a GET
request to `/v2/droplets/backups/supported_policies`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_supported_backup_policies()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_snapshots</a>(...) -> DropletsListSnapshotsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the snapshots that have been created from a Droplet, send a GET
request to `/v2/droplets/$DROPLET_ID/snapshots`.

You will get back a JSON object that has a `snapshots` key. This will be set
to an array of snapshot objects, each of which contain the standard Droplet
snapshot attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_snapshots(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_kernels</a>(...) -> DropletsListKernelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all kernels available to a Droplet, send a GET request
to `/v2/droplets/$DROPLET_ID/kernels`

The response will be a JSON object that has a key called `kernels`. This will
be set to an array of `kernel` objects, each of which contain the standard
`kernel` attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_kernels(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_firewalls</a>(...) -> DropletsListFirewallsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all firewalls available to a Droplet, send a GET request
to `/v2/droplets/$DROPLET_ID/firewalls`

The response will be a JSON object that has a key called `firewalls`. This will
be set to an array of `firewall` objects, each of which contain the standard
`firewall` attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_firewalls(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_neighbors</a>(...) -> DropletsListNeighborsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of any "neighbors" (i.e. Droplets that are co-located on
the same physical hardware) for a specific Droplet, send a GET request to
`/v2/droplets/$DROPLET_ID/neighbors`.

The results will be returned as a JSON object with a key of `droplets`. This
will be set to an array containing objects representing any other Droplets
that share the same physical hardware. An empty array indicates that the
Droplet is not co-located any other Droplets associated with your account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_neighbors(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_associatedresources</a>(...) -> DropletsListAssociatedResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list the associated billable resources that can be destroyed along with a
Droplet, send a GET request to the
`/v2/droplets/$DROPLET_ID/destroy_with_associated_resources` endpoint.

This endpoint will only return resources that you are authorized to see. For
example, to see associated Reserved IPs, include the `reserved_ip:read` scope.

The response will be a JSON object containing `snapshots`, `volumes`, and
`volume_snapshots` keys. Each will be set to an array of objects containing
information about the associated resources.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_associatedresources(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">destroy_withassociatedresourcesselective</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy a Droplet along with a sub-set of its associated resources, send a
DELETE request to the `/v2/droplets/$DROPLET_ID/destroy_with_associated_resources/selective`
endpoint. The JSON body of the request should include `reserved_ips`, `snapshots`, `volumes`,
or `volume_snapshots` keys each set to an array of IDs for the associated
resources to be destroyed. The IDs can be found by querying the Droplet's
associated resources. Any associated resource not included in the request
will remain and continue to accrue changes on your account.

A successful response will include a 202 response code and no content. Use
the status endpoint to check on the success or failure of the destruction of
the individual resources.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.destroy_withassociatedresourcesselective(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**floating_ips:** `typing.Optional[typing.List[str]]` — An array of unique identifiers for the floating IPs to be scheduled for deletion.
    
</dd>
</dl>

<dl>
<dd>

**reserved_ips:** `typing.Optional[typing.List[str]]` — An array of unique identifiers for the reserved IPs to be scheduled for deletion.
    
</dd>
</dl>

<dl>
<dd>

**snapshots:** `typing.Optional[typing.List[str]]` — An array of unique identifiers for the snapshots to be scheduled for deletion.
    
</dd>
</dl>

<dl>
<dd>

**volumes:** `typing.Optional[typing.List[str]]` — An array of unique identifiers for the volumes to be scheduled for deletion.
    
</dd>
</dl>

<dl>
<dd>

**volume_snapshots:** `typing.Optional[typing.List[str]]` — An array of unique identifiers for the volume snapshots to be scheduled for deletion.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">destroy_withassociatedresourcesdangerous</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy a Droplet along with all of its associated resources, send a DELETE
request to the `/v2/droplets/$DROPLET_ID/destroy_with_associated_resources/dangerous`
endpoint. The headers of this request must include an `X-Dangerous` key set to
`true`. To preview which resources will be destroyed, first query the
Droplet's associated resources. This operation _can not_ be reverse and should
be used with caution.

A successful response will include a 202 response code and no content. Use the
status endpoint to check on the success or failure of the destruction of the
individual resources.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.destroy_withassociatedresourcesdangerous(
    droplet_id=1,
    dangerous=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**dangerous:** `bool` — Acknowledge this action will destroy the Droplet and all associated resources and _can not_ be reversed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">get_destroyassociatedresourcesstatus</a>(...) -> AssociatedResourceStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To check on the status of a request to destroy a Droplet with its associated
resources, send a GET request to the
`/v2/droplets/$DROPLET_ID/destroy_with_associated_resources/status` endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.get_destroyassociatedresourcesstatus(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">destroy_retrywithassociatedresources</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

If the status of a request to destroy a Droplet with its associated resources
reported any errors, it can be retried by sending a POST request to the
`/v2/droplets/$DROPLET_ID/destroy_with_associated_resources/retry` endpoint.

Only one destroy can be active at a time per Droplet. If a retry is issued
while another destroy is in progress for the Droplet a 409 status code will
be returned. A successful response will include a 202 response code and no
content.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.destroy_retrywithassociatedresources(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplets.<a href="src/pydo/droplets/client.py">list_neighborsids</a>() -> NeighborIds</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all Droplets that are co-located on the same physical
hardware, send a GET request to `/v2/reports/droplet_neighbors_ids`.

The results will be returned as a JSON object with a key of `neighbor_ids`.
This will be set to an array of arrays. Each array will contain a set of
Droplet IDs for Droplets that share a physical server. An empty array
indicates that all Droplets associated with your account are located on
separate physical hardware.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplets.list_neighborsids()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Droplet Actions
<details><summary><code>client.droplet_actions.<a href="src/pydo/droplet_actions/client.py">droplet_actions_list</a>(...) -> DropletActionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a list of all actions that have been executed for a Droplet, send
a GET request to `/v2/droplets/$DROPLET_ID/actions`.

The results will be returned as a JSON object with an `actions` key. This will
be set to an array filled with `action` objects containing the standard
`action` attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_actions.droplet_actions_list(
    droplet_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_actions.<a href="src/pydo/droplet_actions/client.py">droplet_actions_post</a>(...) -> DropletActionsPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To initiate an action on a Droplet send a POST request to
`/v2/droplets/$DROPLET_ID/actions`. In the JSON body to the request,
set the `type` attribute to one of the supported action types:

| Action                                   | Details | Required Permissions |
| ---------------------------------------- | ----------- | ----------- |
| <nobr>`enable_backups`</nobr>            | Enables backups for a Droplet | <nobr>`droplet:update`</nobr> |
| <nobr>`disable_backups`</nobr>           | Disables backups for a Droplet | <nobr>`droplet:update`</nobr> |
| <nobr>`change_backup_policy`</nobr>      | Update the backup policy for a Droplet | <nobr>`droplet:update`</nobr> |
| <nobr>`reboot`</nobr>                    | Reboots a Droplet. A `reboot` action is an attempt to reboot the Droplet in a graceful way, similar to using the `reboot` command from the console. | <nobr>`droplet:update`</nobr> |
| <nobr>`power_cycle`</nobr>               | Power cycles a Droplet. A `powercycle` action is similar to pushing the reset button on a physical machine, it's similar to booting from scratch. | <nobr>`droplet:update`</nobr> |
| <nobr>`shutdown`</nobr>                  | Shuts down a Droplet. A shutdown action is an attempt to shutdown the Droplet in a graceful way, similar to using the `shutdown` command from the console. Since a `shutdown` command can fail, this action guarantees that the command is issued, not that it succeeds. The preferred way to turn off a Droplet is to attempt a shutdown, with a reasonable timeout, followed by a `power_off` action to ensure the Droplet is off. | <nobr>`droplet:update`</nobr> |
| <nobr>`power_off`</nobr>                 | Powers off a Droplet. A `power_off` event is a hard shutdown and should only be used if the `shutdown` action is not successful. It is similar to cutting the power on a server and could lead to complications. | <nobr>`droplet:update`</nobr> |
| <nobr>`power_on`</nobr>                  | Powers on a Droplet. | <nobr>`droplet:update`</nobr> |
| <nobr>`restore`</nobr>                   | Restore a Droplet using a backup image. The image ID that is passed in must be a backup of the current Droplet instance. The operation will leave any embedded SSH keys intact. | <nobr>`droplet:update`</nobr><br><nobr>`droplet:admin`</nobr> |
| <nobr>`password_reset`</nobr>            | Resets the root password for a Droplet. A new password will be provided via email. It must be changed after first use. | <nobr>`droplet:update`</nobr><br><nobr>`droplet:admin`</nobr> |
| <nobr>`resize`</nobr>                    | Resizes a Droplet. Set the `size` attribute to a size slug. If a permanent resize with disk changes included is desired, set the `disk` attribute to `true`. | <nobr>`droplet:update`</nobr><br><nobr>`droplet:create`</nobr> |
| <nobr>`rebuild`</nobr>                   | Rebuilds a Droplet from a new base image. Set the `image` attribute to an image ID or slug. | <nobr>`droplet:update`</nobr><br><nobr>`droplet:admin`</nobr> |
| <nobr>`rename`</nobr>                    | Renames a Droplet. | <nobr>`droplet:update`</nobr> |
| <nobr>`change_kernel`</nobr>             | Changes a Droplet's kernel. Only applies to Droplets with externally managed kernels. All Droplets created after March 2017 use internal kernels by default. | <nobr>`droplet:update`</nobr> |
| <nobr>`enable_ipv6`</nobr>               | Enables IPv6 for a Droplet. Once enabled for a Droplet, IPv6 can not be disabled. When enabling IPv6 on an existing Droplet, [additional OS-level configuration](https://docs.digitalocean.com/products/networking/ipv6/how-to/enable/#on-existing-droplets) is required. | <nobr>`droplet:update`</nobr> |
| <nobr>`snapshot`</nobr>                  | Takes a snapshot of a Droplet. | <nobr>`droplet:update`</nobr><br><nobr>`image:create`</nobr> |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, DropletActionEnableBackups, DropletActionEnableBackupsBackupPolicy
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_actions.droplet_actions_post(
    droplet_id=1,
    request=DropletActionEnableBackups(
        type="enable_backups",
        backup_policy=DropletActionEnableBackupsBackupPolicy(
            plan="daily",
            hour=20,
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**request:** `DropletActionsPostRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_actions.<a href="src/pydo/droplet_actions/client.py">droplet_actions_post_by_tag</a>(...) -> DropletActionsPostByTagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Some actions can be performed in bulk on tagged Droplets. The actions can be
initiated by sending a POST to `/v2/droplets/actions?tag_name=$TAG_NAME` with
the action arguments.

Only a sub-set of action types are supported:

- `power_cycle`
- `power_on`
- `power_off`
- `shutdown`
- `enable_ipv6`
- `enable_backups`
- `disable_backups`
- `snapshot` (also requires `image:create` permission)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment
from pydo.droplet_actions import DropletActionsPostByTagRequestBody_EnableBackups

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_actions.droplet_actions_post_by_tag(
    tag_name="env:prod",
    request=DropletActionsPostByTagRequestBody_EnableBackups(
        type="enable_backups",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `DropletActionsPostByTagRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**tag_name:** `typing.Optional[str]` — Used to filter Droplets by a specific tag. Can not be combined with `name` or `type`.<br>Requires `tag:read` scope.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_actions.<a href="src/pydo/droplet_actions/client.py">droplet_actions_get</a>(...) -> DropletActionsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a Droplet action, send a GET request to
`/v2/droplets/$DROPLET_ID/actions/$ACTION_ID`.

The response will be a JSON object with a key called `action`. The value will
be a Droplet action object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_actions.droplet_actions_get(
    droplet_id=1,
    action_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**droplet_id:** `int` — A unique identifier for a Droplet instance.
    
</dd>
</dl>

<dl>
<dd>

**action_id:** `int` — A unique numeric ID that can be used to identify and reference an action.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Droplet Autoscale Pools
<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_list</a>(...) -> AutoscalepoolsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all autoscale pools in your team, send a GET request to `/v2/droplets/autoscale`.
The response body will be a JSON object with a key of `autoscale_pools` containing an array of autoscale pool objects.
These each contain the standard autoscale pool attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_list(
    name="my-autoscale-pool",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the autoscale pool
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_create</a>(...) -> AutoscalepoolsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new autoscale pool, send a POST request to `/v2/droplets/autoscale` setting the required attributes.

The response body will contain a JSON object with a key called `autoscale_pool` containing the standard attributes for the new autoscale pool.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, AutoscalePoolDynamicConfig, AutoscalePoolDropletTemplate
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_create(
    name="my-autoscale-pool",
    config=AutoscalePoolDynamicConfig(
        min_instances=1,
        max_instances=5,
        target_cpu_utilization=0.5,
        cooldown_minutes=10,
    ),
    droplet_template=AutoscalePoolDropletTemplate(
        name="example.com",
        region="nyc3",
        size="c-2",
        image="ubuntu-20-04-x64",
        ssh_keys=[
            "3b:16:e4:bf:8b:00:8b:b8:59:8c:a9:d3:f0:19:fa:45"
        ],
        tags=[
            "env:prod",
            "web"
        ],
        vpc_uuid="760e09ef-dc84-11e8-981e-3cfdfeaae000",
        ipv6=True,
        user_data="#cloud-config\nruncmd:\n  - touch /test.txt\n",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AutoscalePoolCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_get</a>(...) -> AutoscalepoolsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an individual autoscale pool, send a GET request to
`/v2/droplets/autoscale/$AUTOSCALE_POOL_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_get(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_update</a>(...) -> AutoscalepoolsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the configuration of an existing autoscale pool, send a PUT request to
`/v2/droplets/autoscale/$AUTOSCALE_POOL_ID`. The request must contain a full representation
of the autoscale pool including existing attributes. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, AutoscalePoolStaticConfig, AutoscalePoolDropletTemplate
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_update(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    name="my-autoscale-pool",
    config=AutoscalePoolStaticConfig(
        target_number_instances=2,
    ),
    droplet_template=AutoscalePoolDropletTemplate(
        name="example.com",
        region="nyc3",
        size="c-2",
        image="ubuntu-20-04-x64",
        ssh_keys=[
            "3b:16:e4:bf:8b:00:8b:b8:59:8c:a9:d3:f0:19:fa:45"
        ],
        tags=[
            "env:prod",
            "web"
        ],
        vpc_uuid="760e09ef-dc84-11e8-981e-3cfdfeaae000",
        ipv6=True,
        user_data="#cloud-config\nruncmd:\n  - touch /test.txt\n",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AutoscalePoolCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy an autoscale pool, send a DELETE request to the `/v2/droplets/autoscale/$AUTOSCALE_POOL_ID` endpoint.

A successful response will include a 202 response code and no content. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_delete(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_delete_dangerous</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy an autoscale pool and its associated resources (Droplets),
send a DELETE request to the `/v2/droplets/autoscale/$AUTOSCALE_POOL_ID/dangerous` endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_delete_dangerous(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    dangerous=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**dangerous:** `bool` — Acknowledge this action will destroy the autoscale pool and its associated resources and _can not_ be reversed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_list_members</a>(...) -> AutoscalepoolsListMembersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list the Droplets in an autoscale pool, send a GET request to `/v2/droplets/autoscale/$AUTOSCALE_POOL_ID/members`.

The response body will be a JSON object with a key of `droplets`. This will be
set to an array containing information about each of the Droplets in the autoscale pool.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_list_members(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.droplet_autoscale_pools.<a href="src/pydo/droplet_autoscale_pools/client.py">autoscalepools_list_history</a>(...) -> AutoscalepoolsListHistoryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the scaling history events of an autoscale pool, send a GET request to `/v2/droplets/autoscale/$AUTOSCALE_POOL_ID/history`.

The response body will be a JSON object with a key of `history`. This will be
set to an array containing objects each representing a history event. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.droplet_autoscale_pools.autoscalepools_list_history(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Firewalls
<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">list</a>(...) -> FirewallsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the firewalls available on your account, send a GET request to `/v2/firewalls`.
Each entry includes the firewall's inbound/outbound rules, the Droplets and tags it's applied to, and pending state changes. Results are paginated — use `per_page` and `page`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">create</a>(...) -> FirewallsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new firewall, send a POST request to `/v2/firewalls`. The request
must contain at least one inbound or outbound access rule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.create(
    request={"name": "firewall", "inbound_rules": [{"protocol": "tcp", "ports": "80", "sources": {"load_balancer_uids": ["4de7ac8b-495b-4884-9a69-1050c6793cd6"]}}, {"protocol": "tcp", "ports": "22", "sources": {"tags": ["gateway"], "addresses": ["18.0.0.0/8"]}}], "outbound_rules": [{"protocol": "tcp", "ports": "80", "destinations": {"addresses": ["0.0.0.0/0", "::/0"]}}], "droplet_ids": [8043964]},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.Any` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">get</a>(...) -> FirewallsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing firewall, send a GET request to `/v2/firewalls/$FIREWALL_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.get(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">update</a>(...) -> FirewallsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the configuration of an existing firewall, send a PUT request to
`/v2/firewalls/$FIREWALL_ID`. The request should contain a full representation
of the firewall including existing attributes. **Note that any attributes that
are not provided will be reset to their default values.**
<br><br>You must have read access (e.g. `droplet:read`) to all resources attached
to the firewall to successfully update the firewall.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.update(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
    request={"name": "frontend-firewall", "inbound_rules": [{"protocol": "tcp", "ports": "8080", "sources": {"load_balancer_uids": ["4de7ac8b-495b-4884-9a69-1050c6793cd6"]}}, {"protocol": "tcp", "ports": "22", "sources": {"tags": ["gateway"], "addresses": ["18.0.0.0/8"]}}], "outbound_rules": [{"protocol": "tcp", "ports": "8080", "destinations": {"addresses": ["0.0.0.0/0", "::/0"]}}], "droplet_ids": [8043964], "tags": ["frontend"]},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Any` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a firewall send a DELETE request to `/v2/firewalls/$FIREWALL_ID`.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.delete(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">assign_droplets</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To assign a Droplet to a firewall, send a POST request to
`/v2/firewalls/$FIREWALL_ID/droplets`. In the body of the request, there
should be a `droplet_ids` attribute containing a list of Droplet IDs.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.assign_droplets(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
    droplet_ids=[
        49696269
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**droplet_ids:** `typing.List[int]` — An array containing the IDs of the Droplets to be assigned to the firewall.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">delete_droplets</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove a Droplet from a firewall, send a DELETE request to
`/v2/firewalls/$FIREWALL_ID/droplets`. In the body of the request, there should
be a `droplet_ids` attribute containing a list of Droplet IDs.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.delete_droplets(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
    droplet_ids=[
        49696269
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**droplet_ids:** `typing.List[int]` — An array containing the IDs of the Droplets to be removed from the firewall.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">add_tags</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To assign a tag representing a group of Droplets to a firewall, send a POST
request to `/v2/firewalls/$FIREWALL_ID/tags`. In the body of the request,
there should be a `tags` attribute containing a list of tag names.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.add_tags(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
    tags=[
        "frontend"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — An array containing the names of the Tags to be assigned to the firewall.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">delete_tags</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove a tag representing a group of Droplets from a firewall, send a
DELETE request to `/v2/firewalls/$FIREWALL_ID/tags`. In the body of the
request, there should be a `tags` attribute containing a list of tag names.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.delete_tags(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
    tags=[
        "frontend"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — An array containing the names of the Tags to be removed from the firewall.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">add_rules</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add additional access rules to a firewall, send a POST request to
`/v2/firewalls/$FIREWALL_ID/rules`. The body of the request may include an
inbound_rules and/or outbound_rules attribute containing an array of rules to
be added.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.add_rules(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
    request={"inbound_rules": [{"protocol": "tcp", "ports": "3306", "sources": {"droplet_ids": [49696269]}}], "outbound_rules": [{"protocol": "tcp", "ports": "3306", "destinations": {"droplet_ids": [49696269]}}]},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**request:** `FirewallsAddRulesRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.firewalls.<a href="src/pydo/firewalls/client.py">delete_rules</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove access rules from a firewall, send a DELETE request to
`/v2/firewalls/$FIREWALL_ID/rules`. The body of the request may include an
`inbound_rules` and/or `outbound_rules` attribute containing an array of rules
to be removed.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.firewalls.delete_rules(
    firewall_id="bb4b2611-3d72-467b-8602-280330ecd65c",
    request={"inbound_rules": [{"protocol": "tcp", "ports": "3306", "sources": {"droplet_ids": [49696269]}}], "outbound_rules": [{"protocol": "tcp", "ports": "3306", "destinations": {"droplet_ids": [49696269]}}]},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**firewall_id:** `str` — A unique ID that can be used to identify and reference a firewall.
    
</dd>
</dl>

<dl>
<dd>

**request:** `FirewallsDeleteRulesRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Floating IPs
<details><summary><code>client.floating_i_ps.<a href="src/pydo/floating_i_ps/client.py">floating_i_ps_list</a>(...) -> FloatingIPsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the floating IPs available on your account, send a GET request to `/v2/floating_ips`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.floating_i_ps.floating_i_ps_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.floating_i_ps.<a href="src/pydo/floating_i_ps/client.py">floating_i_ps_create</a>(...) -> FloatingIPsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

On creation, a floating IP must be either assigned to a Droplet or reserved to a region.
* To create a new floating IP assigned to a Droplet, send a POST
  request to `/v2/floating_ips` with the `droplet_id` attribute.

* To create a new floating IP reserved to a region, send a POST request to
  `/v2/floating_ips` with the `region` attribute.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, FloatingIpCreateDropletId
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.floating_i_ps.floating_i_ps_create(
    request=FloatingIpCreateDropletId(
        droplet_id=2457247,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `FloatingIpCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.floating_i_ps.<a href="src/pydo/floating_i_ps/client.py">floating_i_ps_get</a>(...) -> FloatingIPsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about a floating IP, send a GET request to `/v2/floating_ips/$FLOATING_IP_ADDR`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.floating_i_ps.floating_i_ps_get(
    floating_ip="45.55.96.47",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**floating_ip:** `str` — A floating IP address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.floating_i_ps.<a href="src/pydo/floating_i_ps/client.py">floating_i_ps_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a floating IP and remove it from your account, send a DELETE request
to `/v2/floating_ips/$FLOATING_IP_ADDR`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.floating_i_ps.floating_i_ps_delete(
    floating_ip="45.55.96.47",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**floating_ip:** `str` — A floating IP address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Floating IP Actions
<details><summary><code>client.floating_ip_actions.<a href="src/pydo/floating_ip_actions/client.py">floating_i_ps_action_list</a>(...) -> FloatingIPsActionListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve all actions that have been executed on a floating IP, send a GET request to `/v2/floating_ips/$FLOATING_IP/actions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.floating_ip_actions.floating_i_ps_action_list(
    floating_ip="45.55.96.47",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**floating_ip:** `str` — A floating IP address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.floating_ip_actions.<a href="src/pydo/floating_ip_actions/client.py">floating_i_ps_action_post</a>(...) -> FloatingIPsActionPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To initiate an action on a floating IP send a POST request to
`/v2/floating_ips/$FLOATING_IP/actions`. In the JSON body to the request,
set the `type` attribute to on of the supported action types:

| Action     | Details
|------------|--------
| `assign`   | Assigns a floating IP to a Droplet
| `unassign` | Unassign a floating IP from a Droplet
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, FloatingIpActionUnassign
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.floating_ip_actions.floating_i_ps_action_post(
    floating_ip="45.55.96.47",
    request=FloatingIpActionUnassign(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**floating_ip:** `str` — A floating IP address.
    
</dd>
</dl>

<dl>
<dd>

**request:** `FloatingIPsActionPostRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.floating_ip_actions.<a href="src/pydo/floating_ip_actions/client.py">floating_i_ps_action_get</a>(...) -> FloatingIPsActionGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the status of a floating IP action, send a GET request to `/v2/floating_ips/$FLOATING_IP/actions/$ACTION_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.floating_ip_actions.floating_i_ps_action_get(
    floating_ip="45.55.96.47",
    action_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**floating_ip:** `str` — A floating IP address.
    
</dd>
</dl>

<dl>
<dd>

**action_id:** `int` — A unique numeric ID that can be used to identify and reference an action.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Functions
<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">list_namespaces</a>() -> FunctionsListNamespacesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of namespaces associated with the current user. To get all namespaces, send a GET request to `/v2/functions/namespaces`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.list_namespaces()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">create_namespace</a>(...) -> FunctionsCreateNamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new serverless functions namespace in the desired region and associates it with the provided label. A namespace is a collection of functions and their associated packages, triggers, and project specifications. To create a namespace, send a POST request to `/v2/functions/namespaces` with the `region` and `label` properties.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.create_namespace(
    region="nyc1",
    label="my namespace",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**region:** `str` — The [datacenter region](https://docs.digitalocean.com/products/platform/availability-matrix/#available-datacenters) in which to create the namespace.
    
</dd>
</dl>

<dl>
<dd>

**label:** `str` — The namespace's unique name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">get_namespace</a>(...) -> FunctionsGetNamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets the namespace details for the given namespace UUID. To get namespace details, send a GET request to `/v2/functions/namespaces/$NAMESPACE_ID` with no parameters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.get_namespace(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">delete_namespace</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the given namespace.  When a namespace is deleted all assets, in the namespace are deleted, this includes packages, functions and triggers. Deleting a namespace is a destructive operation and assets in the namespace are not recoverable after deletion. Some metadata is retained, such as activations, or soft deleted for reporting purposes.
To delete namespace, send a DELETE request to `/v2/functions/namespaces/$NAMESPACE_ID`.
A successful deletion returns a 204 response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.delete_namespace(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">list_triggers</a>(...) -> FunctionsListTriggersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of triggers associated with the current user and namespace. To get all triggers, send a GET request to `/v2/functions/namespaces/$NAMESPACE_ID/triggers`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.list_triggers(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">create_trigger</a>(...) -> FunctionsCreateTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new trigger for a given function in a namespace. To create a trigger, send a POST request to `/v2/functions/namespaces/$NAMESPACE_ID/triggers` with the `name`, `function`, `type`, `is_enabled` and `scheduled_details` properties.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ScheduledDetails
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.create_trigger(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    name="my trigger",
    function="hello",
    type="SCHEDULED",
    is_enabled=True,
    scheduled_details=ScheduledDetails(
        cron="* * * * *",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The trigger's unique name within the namespace.
    
</dd>
</dl>

<dl>
<dd>

**function:** `str` — Name of function(action) that exists in the given namespace.
    
</dd>
</dl>

<dl>
<dd>

**type:** `str` — One of different type of triggers. Currently only SCHEDULED is supported.
    
</dd>
</dl>

<dl>
<dd>

**is_enabled:** `bool` — Indicates weather the trigger is paused or unpaused.
    
</dd>
</dl>

<dl>
<dd>

**scheduled_details:** `ScheduledDetails` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">get_trigger</a>(...) -> FunctionsGetTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets the trigger details. To get the trigger details, send a GET request to `/v2/functions/namespaces/$NAMESPACE_ID/triggers/$TRIGGER_NAME`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.get_trigger(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    trigger_name="my trigger",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**trigger_name:** `str` — The name of the trigger to be managed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">update_trigger</a>(...) -> FunctionsUpdateTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the details of the given trigger. To update a trigger, send a PUT request to `/v2/functions/namespaces/$NAMESPACE_ID/triggers/$TRIGGER_NAME` with new values for the `is_enabled ` or `scheduled_details` properties.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.update_trigger(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    trigger_name="my trigger",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**trigger_name:** `str` — The name of the trigger to be managed.
    
</dd>
</dl>

<dl>
<dd>

**is_enabled:** `typing.Optional[bool]` — Indicates weather the trigger is paused or unpaused.
    
</dd>
</dl>

<dl>
<dd>

**scheduled_details:** `typing.Optional[ScheduledDetails]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">delete_trigger</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the given trigger.
To delete trigger, send a DELETE request to `/v2/functions/namespaces/$NAMESPACE_ID/triggers/$TRIGGER_NAME`.
A successful deletion returns a 204 response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.delete_trigger(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    trigger_name="my trigger",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**trigger_name:** `str` — The name of the trigger to be managed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">functions_access_key_list</a>(...) -> FunctionsAccessKeyListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists all access keys for a serverless functions namespace.

To list access keys, send a GET request to `/v2/functions/namespaces/{namespace_id}/keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.functions_access_key_list(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">functions_access_key_create</a>(...) -> FunctionsAccessKeyCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new access key for a serverless functions namespace. 
The access key can be used to authenticate requests to the namespace's functions.
The secret key is only returned once upon creation.

To create an access key, send a POST request to `/v2/functions/namespaces/{namespace_id}/keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.functions_access_key_create(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    name="my-function-access-key",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The access key's name.
    
</dd>
</dl>

<dl>
<dd>

**expires_in:** `typing.Optional[str]` — The duration after which the access key expires, specified as a human-readable duration string in the format `<int>h` (hours) or `<int>d` (days). Minimum value is `1h`. If omitted, the key will never expire.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">functions_access_key_update</a>(...) -> FunctionsAccessKeyUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the name of an access key for a serverless functions namespace.

To update an access key, send a PUT request to `/v2/functions/namespaces/{namespace_id}/keys/{key_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.functions_access_key_update(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    key_id="dof-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    name="updated-key-name",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**key_id:** `str` — The ID of the access key to be managed.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The new name for the access key.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/pydo/functions/client.py">functions_access_key_delete</a>(...) -> typing.Dict[str, typing.Any]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an access key for a serverless functions namespace.

To delete an access key, send a DELETE request to `/v2/functions/namespaces/{namespace_id}/keys/{key_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.functions.functions_access_key_delete(
    namespace_id="fn-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    key_id="dof-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `str` — The ID of the namespace to be managed.
    
</dd>
</dl>

<dl>
<dd>

**key_id:** `str` — The ID of the access key to be managed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Images
<details><summary><code>client.images.<a href="src/pydo/images/client.py">list</a>(...) -> ImagesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the images available on your account, send a GET request to /v2/images.

## Filtering Results
-----

It's possible to request filtered results by including certain query parameters.

**Image Type**

Either 1-Click Application or OS Distribution images can be filtered by using the `type` query parameter.

> Important: The `type` query parameter does not directly relate to the `type` attribute.

To retrieve only ***distribution*** images, include the `type` query parameter set to distribution, `/v2/images?type=distribution`.

To retrieve only ***application*** images, include the `type` query parameter set to application, `/v2/images?type=application`.

**User Images**

To retrieve only the private images of a user, include the `private` query parameter set to true, `/v2/images?private=true`.

**Tags**

To list all images assigned to a specific tag, include the `tag_name` query parameter set to the name of the tag in your GET request. For example, `/v2/images?tag_name=$TAG_NAME`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.list(
    tag_name="base-image",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `typing.Optional[ImagesListRequestType]` — Filters results based on image type which can be either `application` or `distribution`.
    
</dd>
</dl>

<dl>
<dd>

**private:** `typing.Optional[bool]` — Used to filter only user images.
    
</dd>
</dl>

<dl>
<dd>

**tag_name:** `typing.Optional[str]` — Used to filter images by a specific tag.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">create_custom</a>(...) -> ImagesCreateCustomResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new custom image, send a POST request to /v2/images.
The body must contain a url attribute pointing to a Linux virtual machine
image to be imported into DigitalOcean.
The image must be in the raw, qcow2, vhdx, vdi, or vmdk format.
It may be compressed using gzip or bzip2 and must be smaller than 100 GB after
 being decompressed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.create_custom(
    name="ubuntu-18.04-minimal",
    distribution="Ubuntu",
    description="Cloud-optimized image w/ small footprint",
    url="http://cloud-images.ubuntu.com/minimal/releases/bionic/release/ubuntu-18.04-minimal-cloudimg-amd64.img",
    region="nyc3",
    tags=[
        "base-image",
        "prod"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — A URL from which the custom Linux virtual machine image may be retrieved.  The image it points to must be in the raw, qcow2, vhdx, vdi, or vmdk format.  It may be compressed using gzip or bzip2 and must be smaller than 100 GB after being decompressed.
    
</dd>
</dl>

<dl>
<dd>

**region:** `RegionSlug` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[ImageName]` 
    
</dd>
</dl>

<dl>
<dd>

**distribution:** `typing.Optional[Distribution]` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[ImageDescription]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[TagsArray]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">get</a>(...) -> ImagesGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve information about an image, send a `GET` request to
`/v2/images/$IDENTIFIER`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.get(
    image_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `ImagesGetRequestImageId` 

A unique number (id) or string (slug) used to identify and reference a
specific image.

**Public** images can be identified by image `id` or `slug`.

**Private** images *must* be identified by image `id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">update</a>(...) -> ImagesUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an image, send a `PUT` request to `/v2/images/$IMAGE_ID`.
Set the `name` attribute to the new value you would like to use.
For custom images, the `description` and `distribution` attributes may also be updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.update(
    image_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**request:** `ImageUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a snapshot or custom image, send a `DELETE` request to `/v2/images/$IMAGE_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.delete(
    image_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">post_account_transfer_create</a>(...) -> ImagesPostAccountTransferCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To initiate an account transfer for an image, send a POST request to
`/v2/images/$IMAGE_ID/account_transfer`.

Only snapshot images may be transferred by this endpoint to another account.

An image account transfer always has exactly one recipient, specified in the request body.
The recipient can be one of the following:

* A DigitalOcean account, denoted by `recipient_email` in the request body.
The recipient will receive an email with instructions to accept the transfer.
Once the recipient accepts the transfer, the image will be moved to their
account.

* A DigitalOcean team, denoted by `recipient_uuid` in the request body. If the
user has sufficient permissions in the recipient team, the transfer will be
automatically accepted and the image will be moved to the recipient team's
account. Otherwise, the transfer will be pending until a user with sufficient
permissions in the recipient team accepts the transfer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ImagesPostAccountTransferCreateRecipientEmail
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.post_account_transfer_create(
    image_id=1,
    request=ImagesPostAccountTransferCreateRecipientEmail(
        recipient_email="alice@example.com",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**request:** `ImagesPostAccountTransferCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">post_account_transfer_accept</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To accept an account transfer for an image, send a POST request to
`/v2/images/$IMAGE_ID/account_transfer/accept`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.post_account_transfer_accept(
    image_id=1,
    transfer_id=3164444,
    recipient_uuid="4f6c71e2-1e90-4762-9fee-6cc4a0a9f2cf",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**transfer_id:** `int` — A unique number that used to identify and reference an image account transfer.
    
</dd>
</dl>

<dl>
<dd>

**recipient_uuid:** `str` — The UUID of the team that the image will be transferred to.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">post_account_transfer_cancel</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To cancel an account transfer for an image, send a POST request to
`/v2/images/$IMAGE_ID/account_transfer/cancel`.

Only the sender of an image account transfer can cancel the transfer.
If the transfer is canceled, the image will remain in the sender's account
and will not be transferred to the recipient.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.post_account_transfer_cancel(
    image_id=1,
    transfer_id=3164444,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**transfer_id:** `int` — A unique number that used to identify and reference an image account transfer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.images.<a href="src/pydo/images/client.py">post_account_transfer_decline</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To decline an account transfer for an image, send a POST request to
`/v2/images/$IMAGE_ID/account_transfer/decline`.

Only the recipient of an image account transfer can decline the transfer.
If the transfer is declined, the image will remain in the sender's account
and will not be transferred to the recipient.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.images.post_account_transfer_decline(
    image_id=1,
    transfer_id=3164444,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**transfer_id:** `int` — A unique number that used to identify and reference an image account transfer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Image Actions
<details><summary><code>client.image_actions.<a href="src/pydo/image_actions/client.py">image_actions_list</a>(...) -> ImageActionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve all actions that have been executed on an image, send a GET request to `/v2/images/$IMAGE_ID/actions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.image_actions.image_actions_list(
    image_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.image_actions.<a href="src/pydo/image_actions/client.py">image_actions_post</a>(...) -> Action</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The following actions are available on an Image.

## Convert an Image to a Snapshot

To convert an image, for example, a backup to a snapshot, send a POST request
to `/v2/images/$IMAGE_ID/actions`. Set the `type` attribute to `convert`.

## Transfer an Image

To transfer an image to another region, send a POST request to
`/v2/images/$IMAGE_ID/actions`. Set the `type` attribute to `transfer` and set
`region` attribute to the slug identifier of the region you wish to transfer
to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ImageActionBase
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.image_actions.image_actions_post(
    image_id=1,
    request=ImageActionBase(
        type="convert",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**request:** `ImageActionsPostRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.image_actions.<a href="src/pydo/image_actions/client.py">image_actions_get</a>(...) -> Action</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the status of an image action, send a GET request to `/v2/images/$IMAGE_ID/actions/$IMAGE_ACTION_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.image_actions.image_actions_get(
    image_id=1,
    action_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**image_id:** `int` — A unique number that can be used to identify and reference a specific image.
    
</dd>
</dl>

<dl>
<dd>

**action_id:** `int` — A unique numeric ID that can be used to identify and reference an action.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Kubernetes
<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">list_clusters</a>(...) -> KubernetesListClustersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the Kubernetes clusters on your account, send a GET request
to `/v2/kubernetes/clusters`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.list_clusters()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">create_cluster</a>(...) -> KubernetesCreateClusterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new Kubernetes cluster, send a POST request to
`/v2/kubernetes/clusters`. The request must contain at least one node pool
with at least one worker.

The request may contain a maintenance window policy describing a time period
when disruptive maintenance tasks may be carried out. Omitting the policy
implies that a window will be chosen automatically. See
[here](https://docs.digitalocean.com/products/kubernetes/how-to/upgrade-cluster/)
for details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, KubernetesNodePool
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.create_cluster(
    name="prod-cluster-01",
    region="nyc1",
    version="1.18.6-do.0",
    node_pools=[
        KubernetesNodePool(
            size="s-1vcpu-2gb",
            name="worker-pool",
            count=3,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Cluster` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_cluster</a>(...) -> KubernetesGetClusterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing Kubernetes cluster, send a GET request
to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_cluster(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">update_cluster</a>(...) -> KubernetesUpdateClusterResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a Kubernetes cluster, send a PUT request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID` and specify one or more of the
attributes below.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.update_cluster(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    name="prod-cluster-01",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — A human-readable name for a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — An array of tags applied to the Kubernetes cluster. All clusters are automatically tagged `k8s` and `k8s:$K8S_CLUSTER_ID`.
    
</dd>
</dl>

<dl>
<dd>

**maintenance_policy:** `typing.Optional[MaintenancePolicy]` 
    
</dd>
</dl>

<dl>
<dd>

**auto_upgrade:** `typing.Optional[bool]` — A boolean value indicating whether the cluster will be automatically upgraded to new patch releases during its maintenance window.
    
</dd>
</dl>

<dl>
<dd>

**surge_upgrade:** `typing.Optional[bool]` — A boolean value indicating whether surge upgrade is enabled/disabled for the cluster. Surge upgrade makes cluster upgrades fast and reliable by bringing up new nodes before destroying the outdated nodes.
    
</dd>
</dl>

<dl>
<dd>

**ha:** `typing.Optional[bool]` — A boolean value indicating whether the control plane is run in a highly available configuration in the cluster. Highly available control planes incur less downtime. The property cannot be disabled. When omitted on create, the default is version-dependent; for DOKS 1.36.0 and later, the default is true; for earlier versions, the default is false.
    
</dd>
</dl>

<dl>
<dd>

**control_plane_firewall:** `typing.Optional[ControlPlaneFirewall]` 
    
</dd>
</dl>

<dl>
<dd>

**cluster_autoscaler_configuration:** `typing.Optional[ClusterAutoscalerConfiguration]` 
    
</dd>
</dl>

<dl>
<dd>

**sso:** `typing.Optional[Sso]` 
    
</dd>
</dl>

<dl>
<dd>

**routing_agent:** `typing.Optional[RoutingAgent]` 
    
</dd>
</dl>

<dl>
<dd>

**amd_gpu_device_plugin:** `typing.Optional[AmdGpuDevicePlugin]` 
    
</dd>
</dl>

<dl>
<dd>

**amd_gpu_device_metrics_exporter_plugin:** `typing.Optional[AmdGpuDeviceMetricsExporterPlugin]` 
    
</dd>
</dl>

<dl>
<dd>

**nvidia_gpu_device_plugin:** `typing.Optional[NvidiaGpuDevicePlugin]` 
    
</dd>
</dl>

<dl>
<dd>

**rdma_shared_dev_plugin:** `typing.Optional[RdmaSharedDevPlugin]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">delete_cluster</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a Kubernetes cluster and all services deployed to it, send a DELETE
request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID`.

A 204 status code with no body will be returned in response to a successful
request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.delete_cluster(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">list_associatedresources</a>(...) -> AssociatedKubernetesResources</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list the associated billable resources that can be destroyed along with a cluster, send a GET request to the `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/destroy_with_associated_resources` endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.list_associatedresources(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">destroy_associatedresourcesselective</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a Kubernetes cluster along with a subset of its associated resources,
send a DELETE request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/destroy_with_associated_resources/selective`.

The JSON body of the request should include `load_balancers`, `volumes`, or
`volume_snapshots` keys each set to an array of IDs for the associated
resources to be destroyed.

The IDs can be found by querying the cluster's associated resources endpoint.
Any associated resource not included in the request will remain and continue
to accrue changes on your account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.destroy_associatedresourcesselective(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**load_balancers:** `typing.Optional[typing.List[str]]` — A list of IDs for associated load balancers to destroy along with the cluster.
    
</dd>
</dl>

<dl>
<dd>

**volumes:** `typing.Optional[typing.List[str]]` — A list of IDs for associated volumes to destroy along with the cluster.
    
</dd>
</dl>

<dl>
<dd>

**volume_snapshots:** `typing.Optional[typing.List[str]]` — A list of IDs for associated volume snapshots to destroy along with the cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">destroy_associatedresourcesdangerous</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a Kubernetes cluster with all of its associated resources, send a
DELETE request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/destroy_with_associated_resources/dangerous`.
A 204 status code with no body will be returned in response to a successful request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.destroy_associatedresourcesdangerous(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_kubeconfig</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns a kubeconfig file in YAML format. It can be used to
connect to and administer the cluster using the Kubernetes command line tool,
`kubectl`, or other programs supporting kubeconfig files (e.g., client libraries).

The resulting kubeconfig file uses token-based authentication for clusters
supporting it, and certificate-based authentication otherwise. For a list of
supported versions and more information, see "[How to Connect to a DigitalOcean
Kubernetes Cluster](https://docs.digitalocean.com/products/kubernetes/how-to/connect-to-cluster/)".

To retrieve a kubeconfig file for use with a Kubernetes cluster, send a GET
request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/kubeconfig`.

Clusters supporting token-based authentication may define an expiration by
passing a duration in seconds as a query parameter to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/kubeconfig?expiry_seconds=$DURATION_IN_SECONDS`.
If not set or 0, then the token will have a 7 day expiry. The query parameter
has no impact for other kubeconfig types.

Using an `sso` kubeconfig type requires `doctl` to be installed to handle the client side
of the OAuth2 flow.

Kubernetes Roles granted to a user are derived from that user's
DigitalOcean role. Predefined roles (Owner, Member, Modifier etc.) have an automatic mapping
to Kubernetes roles. Custom roles are not automatically mapped to any Kubernetes roles,
and require [additional configuration](https://docs.digitalocean.com/products/kubernetes/how-to/set-up-custom-rolebindings/)
by a cluster administrator.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_kubeconfig(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**expiry_seconds:** `typing.Optional[int]` — The duration in seconds that the returned Kubernetes credentials will be valid. If not set or 0, the credentials will have a 7 day expiry.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[KubernetesGetKubeconfigRequestType]` 

The type of credentials to return in the kubeconfig. When omitted, the
default credential type for the cluster is used: `sso` for clusters with SSO enabled, `token` for clusters without SSO enabled.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_credentials</a>(...) -> Credentials</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns a JSON object . It can be used to programmatically
construct Kubernetes clients which cannot parse kubeconfig files.

The resulting JSON object contains token-based authentication for clusters
supporting it, and certificate-based authentication otherwise. For a list of
supported versions and more information, see "[How to Connect to a DigitalOcean
Kubernetes Cluster](https://docs.digitalocean.com/products/kubernetes/how-to/connect-to-cluster/)".

To retrieve credentials for accessing a Kubernetes cluster, send a GET
request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/credentials`.

Clusters supporting token-based authentication may define an expiration by
passing a duration in seconds as a query parameter to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/credentials?expiry_seconds=$DURATION_IN_SECONDS`.
If not set or 0, then the token will have a 7 day expiry. The query parameter
has no impact in certificate-based authentication.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_credentials(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**expiry_seconds:** `typing.Optional[int]` — The duration in seconds that the returned Kubernetes credentials will be valid. If not set or 0, the credentials will have a 7 day expiry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_availableupgrades</a>(...) -> KubernetesGetAvailableUpgradesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To determine whether a cluster can be upgraded, and the versions to which it
can be upgraded, send a GET request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/upgrades`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_availableupgrades(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">upgrade_cluster</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To immediately upgrade a Kubernetes cluster to a newer patch release of
Kubernetes, send a POST request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/upgrade`.
The body of the request must specify a version attribute.

Available upgrade versions for a cluster can be fetched from
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/upgrades`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.upgrade_cluster(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**version:** `typing.Optional[str]` — The slug identifier for the version of Kubernetes that the cluster will be upgraded to.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">list_nodepools</a>(...) -> KubernetesListNodePoolsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the node pools in a Kubernetes clusters, send a GET request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/node_pools`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.list_nodepools(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">add_nodepool</a>(...) -> KubernetesAddNodePoolResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add an additional node pool to a Kubernetes clusters, send a POST request
to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/node_pools` with the following
attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.add_nodepool(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    size="s-1vcpu-2gb",
    name="new-pool",
    count=3,
    tags=[
        "frontend"
    ],
    auto_scale=True,
    min_nodes=3,
    max_nodes=6,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request:** `KubernetesNodePool` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_nodepool</a>(...) -> KubernetesGetNodePoolResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about a specific node pool in a Kubernetes cluster, send
a GET request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/node_pools/$NODE_POOL_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_nodepool(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    node_pool_id="cdda885e-7663-40c8-bc74-3a036c66545d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**node_pool_id:** `str` — A unique ID that can be used to reference a Kubernetes node pool.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">update_nodepool</a>(...) -> KubernetesUpdateNodePoolResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the name of a node pool, edit the tags applied to it, or adjust its
number of nodes, send a PUT request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/node_pools/$NODE_POOL_ID` with the
following attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.update_nodepool(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    node_pool_id="cdda885e-7663-40c8-bc74-3a036c66545d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**node_pool_id:** `str` — A unique ID that can be used to reference a Kubernetes node pool.
    
</dd>
</dl>

<dl>
<dd>

**request:** `KubernetesNodePoolUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">delete_nodepool</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a node pool, send a DELETE request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/node_pools/$NODE_POOL_ID`.

A 204 status code with no body will be returned in response to a successful
request. Nodes in the pool will subsequently be drained and deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.delete_nodepool(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    node_pool_id="cdda885e-7663-40c8-bc74-3a036c66545d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**node_pool_id:** `str` — A unique ID that can be used to reference a Kubernetes node pool.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">delete_node</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a single node in a pool, send a DELETE request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/node_pools/$NODE_POOL_ID/nodes/$NODE_ID`.

Appending the `skip_drain=1` query parameter to the request causes node
draining to be skipped. Omitting the query parameter or setting its value to
`0` carries out draining prior to deletion.

Appending the `replace=1` query parameter to the request causes the node to
be replaced by a new one after deletion. Omitting the query parameter or
setting its value to `0` deletes without replacement.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.delete_node(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    node_pool_id="cdda885e-7663-40c8-bc74-3a036c66545d",
    node_id="478247f8-b1bb-4f7a-8db9-2a5f8d4b8f8f",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**node_pool_id:** `str` — A unique ID that can be used to reference a Kubernetes node pool.
    
</dd>
</dl>

<dl>
<dd>

**node_id:** `str` — A unique ID that can be used to reference a node in a Kubernetes node pool.
    
</dd>
</dl>

<dl>
<dd>

**skip_drain:** `typing.Optional[int]` — Specifies whether or not to drain workloads from a node before it is deleted. Setting it to `1` causes node draining to be skipped. Omitting the query parameter or setting its value to `0` carries out draining prior to deletion.
    
</dd>
</dl>

<dl>
<dd>

**replace:** `typing.Optional[int]` — Specifies whether or not to replace a node after it has been deleted. Setting it to `1` causes the node to be replaced by a new one after deletion. Omitting the query parameter or setting its value to `0` deletes without replacement.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">recycle_node_pool</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The endpoint has been deprecated. Please use the DELETE
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/node_pools/$NODE_POOL_ID/nodes/$NODE_ID`
method instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.recycle_node_pool(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    node_pool_id="cdda885e-7663-40c8-bc74-3a036c66545d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**node_pool_id:** `str` — A unique ID that can be used to reference a Kubernetes node pool.
    
</dd>
</dl>

<dl>
<dd>

**nodes:** `typing.Optional[typing.List[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_clusteruser</a>(...) -> User</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information the user associated with a Kubernetes cluster, send a GET
request to `/v2/kubernetes/clusters/$K8S_CLUSTER_ID/user`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_clusteruser(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">list_options</a>() -> KubernetesOptions</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list the versions of Kubernetes available for use, the regions that support Kubernetes, and the available node sizes, send a GET request to `/v2/kubernetes/options`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.list_options()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_clusterlintresults</a>(...) -> ClusterlintResults</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To request clusterlint diagnostics for your cluster, send a GET request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/clusterlint`. If the `run_id` query
parameter is provided, then the diagnostics for the specific run is fetched.
By default, the latest results are shown.

To find out how to address clusterlint feedback, please refer to
[the clusterlint check documentation](https://github.com/digitalocean/clusterlint/blob/master/checks.md).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_clusterlintresults(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    run_id="50c2f44c-011d-493e-aee5-361a4a0d1844",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**run_id:** `typing.Optional[str]` — Specifies the clusterlint run whose results will be retrieved.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">run_clusterlint</a>(...) -> KubernetesRunClusterLintResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Clusterlint helps operators conform to Kubernetes best practices around
resources, security and reliability to avoid common problems while operating
or upgrading the clusters.

To request a clusterlint run on your cluster, send a POST request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/clusterlint`. This will run all
checks present in the `doks` group by default, if a request body is not
specified. Optionally specify the below attributes.

For information about the available checks, please refer to
[the clusterlint check documentation](https://github.com/digitalocean/clusterlint/blob/master/checks.md).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.run_clusterlint(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**include_groups:** `typing.Optional[typing.List[str]]` — An array of check groups that will be run when clusterlint executes checks.
    
</dd>
</dl>

<dl>
<dd>

**include_checks:** `typing.Optional[typing.List[str]]` — An array of checks that will be run when clusterlint executes checks.
    
</dd>
</dl>

<dl>
<dd>

**exclude_groups:** `typing.Optional[typing.List[str]]` — An array of check groups that will be omitted when clusterlint executes checks.
    
</dd>
</dl>

<dl>
<dd>

**exclude_checks:** `typing.Optional[typing.List[str]]` — An array of checks that will be run when clusterlint executes checks.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">add_registry</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To integrate the container registry with Kubernetes clusters, send a POST request to `/v2/kubernetes/registry`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.add_registry()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ClusterRegistry` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">remove_registry</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove the container registry from Kubernetes clusters, send a DELETE request to `/v2/kubernetes/registry`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.remove_registry()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ClusterRegistry` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">add_registries</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To integrate the container registries with Kubernetes clusters, send a POST request to `/v2/kubernetes/registries`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.add_registries()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ClusterRegistries` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">remove_registries</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove the container registries from Kubernetes clusters, send a DELETE request to `/v2/kubernetes/registries`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.remove_registries()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ClusterRegistries` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.kubernetes.<a href="src/pydo/kubernetes/client.py">get_status_messages</a>(...) -> KubernetesGetStatusMessagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve status messages for a Kubernetes cluster, send a GET request to
`/v2/kubernetes/clusters/$K8S_CLUSTER_ID/status_messages`. Status messages inform users of any issues that come up during the cluster lifecycle.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment
import datetime

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.kubernetes.get_status_messages(
    cluster_id="bd5f5959-5e1e-4205-a714-a914373942af",
    since=datetime.datetime.fromisoformat("2018-11-15T16:00:11+00:00"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cluster_id:** `str` — A unique ID that can be used to reference a Kubernetes cluster.
    
</dd>
</dl>

<dl>
<dd>

**since:** `typing.Optional[datetime.datetime]` — A timestamp used to return status messages emitted since the specified time. The timestamp should be in ISO8601 format.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Load Balancers
<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_list</a>(...) -> LoadBalancersListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the load balancer instances on your account, send a GET request
to `/v2/load_balancers`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_create</a>(...) -> LoadBalancersCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new load balancer instance, send a POST request to
`/v2/load_balancers`.

You can specify the Droplets that will sit behind the load balancer using one
of two methods:

* Set `droplet_ids` to a list of specific Droplet IDs.
* Set `tag` to the name of a tag. All Droplets with this tag applied will be
  assigned to the load balancer. Additional Droplets will be automatically
  assigned as they are tagged.

These methods are mutually exclusive.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, LoadBalancerCreateZero, ForwardingRule, LbFirewall
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_create(
    request=LoadBalancerCreateZero(
        name="example-lb-01",
        project_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
        forwarding_rules=[
            ForwardingRule(
                entry_protocol="http",
                entry_port=80,
                target_protocol="http",
                target_port=80,
            ),
            ForwardingRule(
                entry_protocol="https",
                entry_port=443,
                target_protocol="https",
                target_port=443,
                tls_passthrough=True,
            )
        ],
        http_idle_timeout_seconds=60,
        firewall=LbFirewall(
            deny=[
                "cidr:1.2.0.0/16",
                "ip:2.3.4.5"
            ],
            allow=[
                "ip:1.2.3.4",
                "cidr:2.3.4.0/24"
            ],
        ),
        droplet_ids=[
            3164444,
            3164445
        ],
        region="nyc3",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `LoadBalancerCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_get</a>(...) -> LoadBalancersGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about a load balancer instance, send a GET request to
`/v2/load_balancers/$LOAD_BALANCER_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_get(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_update</a>(...) -> LoadBalancersUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a load balancer's settings, send a PUT request to
`/v2/load_balancers/$LOAD_BALANCER_ID`. The request should contain a full
representation of the load balancer including existing attributes. It may
contain _one of_ the `droplets_ids` or `tag` attributes as they are mutually
exclusive. **Note that any attribute that is not provided will be reset to its
default value.**
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, LoadBalancerCreateZero, ForwardingRule, HealthCheck, StickySessions, LbFirewall
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_update(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    request=LoadBalancerCreateZero(
        name="updated-example-lb-01",
        project_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
        forwarding_rules=[
            ForwardingRule(
                entry_protocol="http",
                entry_port=80,
                target_protocol="http",
                target_port=80,
                certificate_id="",
                tls_passthrough=False,
            ),
            ForwardingRule(
                entry_protocol="https",
                entry_port=443,
                target_protocol="https",
                target_port=443,
                certificate_id="",
                tls_passthrough=True,
            )
        ],
        health_check=HealthCheck(
            protocol="http",
            port=80,
            path="/",
            check_interval_seconds=10,
            response_timeout_seconds=5,
            unhealthy_threshold=3,
            healthy_threshold=5,
        ),
        sticky_sessions=StickySessions(
            type="none",
        ),
        redirect_http_to_https=False,
        enable_proxy_protocol=True,
        enable_backend_keepalive=True,
        http_idle_timeout_seconds=60,
        vpc_uuid="c33931f2-a26a-4e61-b85c-4e95a2ec431b",
        firewall=LbFirewall(
            deny=[
                "cidr:1.2.0.0/16",
                "ip:2.3.4.5"
            ],
            allow=[
                "ip:1.2.3.4",
                "cidr:2.3.4.0/24"
            ],
        ),
        droplet_ids=[
            3164444,
            3164445
        ],
        region="nyc3",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**request:** `LoadBalancerCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a load balancer instance, disassociating any Droplets assigned to it
and removing it from your account, send a DELETE request to
`/v2/load_balancers/$LOAD_BALANCER_ID`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_delete(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_delete_cache</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a Global load balancer CDN cache, send a DELETE request to
`/v2/load_balancers/$LOAD_BALANCER_ID/cache`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_delete_cache(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_add_droplets</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To assign a Droplet to a load balancer instance, send a POST request to
`/v2/load_balancers/$LOAD_BALANCER_ID/droplets`. In the body of the request,
there should be a `droplet_ids` attribute containing a list of Droplet IDs.
Individual Droplets can not be added to a load balancer configured with a
Droplet tag. Attempting to do so will result in a "422 Unprocessable Entity"
response from the API.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_add_droplets(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    droplet_ids=[
        3164444,
        3164445
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**droplet_ids:** `typing.List[int]` — An array containing the IDs of the Droplets assigned to the load balancer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_remove_droplets</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove a Droplet from a load balancer instance, send a DELETE request to
`/v2/load_balancers/$LOAD_BALANCER_ID/droplets`. In the body of the request,
there should be a `droplet_ids` attribute containing a list of Droplet IDs.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_remove_droplets(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    droplet_ids=[
        3164444,
        3164445
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**droplet_ids:** `typing.List[int]` — An array containing the IDs of the Droplets assigned to the load balancer.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_add_forwarding_rules</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add an additional forwarding rule to a load balancer instance, send a POST
request to `/v2/load_balancers/$LOAD_BALANCER_ID/forwarding_rules`. In the body
of the request, there should be a `forwarding_rules` attribute containing an
array of rules to be added.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ForwardingRule
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_add_forwarding_rules(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    forwarding_rules=[
        ForwardingRule(
            entry_protocol="http",
            entry_port=443,
            target_protocol="http",
            target_port=80,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**forwarding_rules:** `typing.List[ForwardingRule]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.load_balancers.<a href="src/pydo/load_balancers/client.py">load_balancers_remove_forwarding_rules</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove forwarding rules from a load balancer instance, send a DELETE
request to `/v2/load_balancers/$LOAD_BALANCER_ID/forwarding_rules`. In the
body of the request, there should be a `forwarding_rules` attribute containing
an array of rules to be removed.

No response body will be sent back, but the response code will indicate
success. Specifically, the response code will be a 204, which means that the
action was successful with no returned body data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ForwardingRule
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.load_balancers.load_balancers_remove_forwarding_rules(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    forwarding_rules=[
        ForwardingRule(
            entry_protocol="http",
            entry_port=443,
            target_protocol="http",
            target_port=80,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**forwarding_rules:** `typing.List[ForwardingRule]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Monitoring
<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">list_alertpolicy</a>(...) -> MonitoringListAlertPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all alert policies that are configured for the given account. To List all alert policies, send a GET request to `/v2/monitoring/alerts`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.list_alertpolicy()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">create_alertpolicy</a>(...) -> MonitoringCreateAlertPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new alert, send a POST request to `/v2/monitoring/alerts`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, Alerts, SlackDetails
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.create_alertpolicy(
    alerts=Alerts(
        email=[
            "bob@exmaple.com"
        ],
        slack=[
            SlackDetails(
                channel="Production Alerts",
                url="https://hooks.slack.example/services/T1234567/AAAAAAAA/ZZZZZZ",
            )
        ],
    ),
    compare="GreaterThan",
    description="CPU Alert",
    enabled=True,
    entities=[
        "192018292"
    ],
    tags=[
        "droplet_tag"
    ],
    type="v1/insights/droplet/load_1",
    value=80,
    window="5m",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `AlertPolicyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_alertpolicy</a>(...) -> MonitoringGetAlertPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a given alert policy, send a GET request to `/v2/monitoring/alerts/{alert_uuid}`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_alertpolicy(
    alert_uuid="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**alert_uuid:** `str` — A unique identifier for an alert policy.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">update_alertpolicy</a>(...) -> MonitoringUpdateAlertPolicyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update en existing policy, send a PUT request to `v2/monitoring/alerts/{alert_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, Alerts, SlackDetails
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.update_alertpolicy(
    alert_uuid="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    alerts=Alerts(
        email=[
            "bob@exmaple.com"
        ],
        slack=[
            SlackDetails(
                channel="Production Alerts",
                url="https://hooks.slack.example/services/T1234567/AAAAAAAA/ZZZZZZ",
            )
        ],
    ),
    compare="GreaterThan",
    description="CPU Alert",
    enabled=True,
    entities=[
        "192018292"
    ],
    tags=[
        "droplet_tag"
    ],
    type="v1/insights/droplet/load_1",
    value=80,
    window="5m",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**alert_uuid:** `str` — A unique identifier for an alert policy.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AlertPolicyRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">delete_alertpolicy</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an alert policy, send a DELETE request to `/v2/monitoring/alerts/{alert_uuid}`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.delete_alertpolicy(
    alert_uuid="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**alert_uuid:** `str` — A unique identifier for an alert policy.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletbandwidthmetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve bandwidth metrics for a given Droplet, send a GET request to `/v2/monitoring/metrics/droplet/bandwidth`. Use the `interface` query parameter to specify if the results should be for the `private` or `public` interface. Use the `direction` query parameter to specify if the results should be for `inbound` or `outbound` traffic.
The metrics in the response body are in megabits per second (Mbps).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletbandwidthmetrics(
    host_id="17209102",
    interface="private",
    direction="inbound",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**interface:** `MonitoringGetDropletBandwidthMetricsRequestInterface` — The network interface.
    
</dd>
</dl>

<dl>
<dd>

**direction:** `MonitoringGetDropletBandwidthMetricsRequestDirection` — The traffic direction.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletcpumetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve CPU metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/cpu`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletcpumetrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletfilesystemfreemetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve filesystem free metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/filesystem_free`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletfilesystemfreemetrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletfilesystemsizemetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve filesystem size metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/filesystem_size`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletfilesystemsizemetrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletload1metrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve 1 minute load average metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/load_1`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletload1metrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletload5metrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve 5 minute load average metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/load_5`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletload5metrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletload15metrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve 15 minute load average metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/load_15`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletload15metrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletmemorycachedmetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve cached memory metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/memory_cached`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletmemorycachedmetrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletmemoryfreemetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve free memory metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/memory_free`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletmemoryfreemetrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletmemorytotalmetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve total memory metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/memory_total`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletmemorytotalmetrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_dropletmemoryavailablemetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve available memory metrics for a given droplet, send a GET request to `/v2/monitoring/metrics/droplet/memory_available`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_dropletmemoryavailablemetrics(
    host_id="17209102",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**host_id:** `str` — The droplet ID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_appmemorypercentagemetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve memory percentage metrics for a given app, send a GET request to `/v2/monitoring/metrics/apps/memory_percentage`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_appmemorypercentagemetrics(
    app_id="2db3c021-15ad-4088-bfe8-99dc972b9cf6",
    app_component="sample-application",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app UUID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**app_component:** `typing.Optional[str]` — The app component name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_appcpupercentagemetrics</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve cpu percentage metrics for a given app, send a GET request to `/v2/monitoring/metrics/apps/cpu_percentage`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_appcpupercentagemetrics(
    app_id="2db3c021-15ad-4088-bfe8-99dc972b9cf6",
    app_component="sample-application",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app UUID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**app_component:** `typing.Optional[str]` — The app component name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_apprestartcountmetrics_yml</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve restart count metrics for a given app, send a GET request to `/v2/monitoring/metrics/apps/restart_count`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_apprestartcountmetrics_yml(
    app_id="2db3c021-15ad-4088-bfe8-99dc972b9cf6",
    app_component="sample-application",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app UUID.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**app_component:** `typing.Optional[str]` — The app component name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_connections_current</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend total current active connections for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_connections_current`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_connections_current(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_connections_limit</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend max connections limit for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_connections_limit`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_connections_limit(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_cpu_utilization</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend average percentage CPU utilization for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_cpu_utilization`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_cpu_utilization(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_firewall_dropped_bytes</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve firewall dropped bytes for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_firewall_dropped_bytes`. This is currently only supported for network load balancers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_firewall_dropped_bytes(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_firewall_dropped_packets</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve firewall dropped packets per second for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_firewall_dropped_packets`. This is currently only supported for network load balancers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_firewall_dropped_packets(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_http_responses</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend HTTP rate of response code for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_http_responses`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_http_responses(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_http_requests_per_second</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend HTTP requests per second for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_http_requests_per_second`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_http_requests_per_second(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_network_throughput_http</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend HTTP throughput in bytes per second for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_network_throughput_http`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_network_throughput_http(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_network_throughput_udp</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend UDP throughput in bytes per second for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_network_throughput_udp`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_network_throughput_udp(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_network_throughput_tcp</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend TCP throughput in bytes per second for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_network_throughput_tcp`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_network_throughput_tcp(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_nlb_tcp_network_throughput</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend TCP throughput in bytes per second for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_nlb_tcp_network_throughput`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_nlb_tcp_network_throughput(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_nlb_udp_network_throughput</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend UDP throughput in bytes per second for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_nlb_udp_network_throughput`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_nlb_udp_network_throughput(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_tls_connections_current</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend current TLS connections rate for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_tls_connections_current`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_tls_connections_current(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_tls_connections_limit</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend max TLS connections limit for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_tls_connections_limit`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_tls_connections_limit(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_frontend_tls_connections_exceeding_rate_limit</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve frontend closed TLS connections for exceeded rate limit for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/frontend_tls_connections_exceeding_rate_limit`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_frontend_tls_connections_exceeding_rate_limit(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_session_duration_avg</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets average HTTP session duration in seconds for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_session_duration_avg`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_session_duration_avg(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_session_duration50p</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets 50th percentile HTTP session duration in seconds for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_session_duration_50p`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_session_duration50p(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_session_duration95p</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets 95th percentile HTTP session duration in seconds for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_session_duration_95p`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_session_duration95p(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_response_time_avg</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets average HTTP response time in seconds for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_response_time_avg`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_response_time_avg(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_response_time50p</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets 50th percentile HTTP response time in seconds for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_response_time_50p`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_response_time50p(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_response_time95p</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets 95th percentile HTTP response time in seconds for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_response_time_95p`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_response_time95p(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_response_time99p</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets 99th percentile HTTP response time in seconds for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_response_time_99p`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_response_time99p(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_queue_size</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets queue size for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_queue_size`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_queue_size(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_http_responses</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets HTTP rate of response code for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_http_responses`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_http_responses(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_connections</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets active connections for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_connections`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_connections(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_health_checks</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets health check status for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_health_checks`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_health_checks(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_lb_droplets_downtime</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve Droplets downtime status for a given load balancer, send a GET request to `/v2/monitoring/metrics/load_balancer/droplets_downtime`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_lb_droplets_downtime(
    lb_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lb_id:** `str` — A unique identifier for a load balancer.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_droplet_autoscale_current_instances</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the current size for a given Droplet Autoscale Pool, send a GET request to `/v2/monitoring/metrics/droplet_autoscale/current_instances`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_droplet_autoscale_current_instances(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_droplet_autoscale_target_instances</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the target size for a given Droplet Autoscale Pool, send a GET request to `/v2/monitoring/metrics/droplet_autoscale/target_instances`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_droplet_autoscale_target_instances(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_droplet_autoscale_current_cpu_utilization_yml</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the current average CPU utilization for a given Droplet Autoscale Pool, send a GET request to `/v2/monitoring/metrics/droplet_autoscale/current_cpu_utilization`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_droplet_autoscale_current_cpu_utilization_yml(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_droplet_autoscale_target_cpu_utilization</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the target average CPU utilization for a given Droplet Autoscale Pool, send a GET request to `/v2/monitoring/metrics/droplet_autoscale/target_cpu_utilization`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_droplet_autoscale_target_cpu_utilization(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_droplet_autoscale_current_memory_utilization</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the current average memory utilization for a given Droplet Autoscale Pool, send a GET request to `/v2/monitoring/metrics/droplet_autoscale/current_memory_utilization`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_droplet_autoscale_current_memory_utilization(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_droplet_autoscale_target_memory_utilization</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the target average memory utilization for a given Droplet Autoscale Pool, send a GET request to `/v2/monitoring/metrics/droplet_autoscale/target_memory_utilization`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_droplet_autoscale_target_memory_utilization(
    autoscale_pool_id="0d3db13e-a604-4944-9827-7ec2642d32ac",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**autoscale_pool_id:** `str` — A unique identifier for an autoscale pool.
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_cpu_usage</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve CPU usage (percent) for a MySQL cluster. Response is a time series of cluster-level CPU usage. Use **aggregate** to get avg, max, or min over the range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_cpu_usage(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    aggregate="avg",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**aggregate:** `MonitoringGetDatabaseMysqlCpuUsageRequestAggregate` — Aggregation over the time range (avg, max, or min).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_load</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve load metrics for a MySQL cluster. Use **metric** for the window: **load1** (1-minute), **load5** (5-minute), or **load15** (15-minute). Use **aggregate** to get either the average (avg) or maximum (max) over that window over the time range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_load(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    metric="load1",
    aggregate="avg",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**metric:** `MonitoringGetDatabaseMysqlLoadRequestMetric` — Load window: **load1** (1-minute), **load5** (5-minute), **load15** (15-minute). The value is either average or max over that window, depending on the **aggregate** parameter (avg or max).
    
</dd>
</dl>

<dl>
<dd>

**aggregate:** `MonitoringGetDatabaseMysqlLoadRequestAggregate` — Aggregation over the time range (avg or max).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_memory_usage</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve memory usage (percent) for a MySQL cluster. Use **aggregate** (avg, max, or min) over the time range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_memory_usage(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    aggregate="avg",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**aggregate:** `MonitoringGetDatabaseMysqlMemoryUsageRequestAggregate` — Aggregation over the time range (avg, max, or min).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_disk_usage</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve disk usage (percent) for a MySQL cluster. Use **aggregate** (avg, max, or min) over the time range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_disk_usage(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    aggregate="avg",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**aggregate:** `MonitoringGetDatabaseMysqlDiskUsageRequestAggregate` — Aggregation over the time range (avg, max, or min).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_threads_connected</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve current threads connected for a MySQL service (gauge).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_threads_connected(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_threads_created_rate</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve threads created rate for a MySQL service (per second).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_threads_created_rate(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_threads_active</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve active (running) threads for a MySQL service.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_threads_active(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_index_vs_sequential_reads</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve index vs sequential reads ratio (percent) for a MySQL service — i.e. percentage of reads using an index.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_index_vs_sequential_reads(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_op_rates</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve operations rate (per second) for a MySQL service. Use **metric** to choose select, insert, update, or delete.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_op_rates(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    metric="select",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**metric:** `MonitoringGetDatabaseMysqlOpRatesRequestMetric` — Operation type (select, insert, update, or delete).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_schema_throughput</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve table I/O throughput (rows per second) for a schema. Requires **schema** and **metric** (insert, fetch, update, delete).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_schema_throughput(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    schema="defaultdb",
    metric="insert",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**schema:** `str` — The schema (database) name.
    
</dd>
</dl>

<dl>
<dd>

**metric:** `MonitoringGetDatabaseMysqlSchemaThroughputRequestMetric` — Table I/O operation (insert, fetch, update, or delete).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_database_mysql_schema_latency</a>(...) -> Metrics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve table I/O latency (seconds) for a schema. Requires **schema** and **metric** (insert, fetch, update, delete).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_database_mysql_schema_latency(
    db_id="9cc10173-e9ea-4176-9dbc-a4cee4c4ff30",
    schema="defaultdb",
    metric="insert",
    start="1620683817",
    end="1620705417",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**db_id:** `str` — The DBaaS cluster UUID (database ID).
    
</dd>
</dl>

<dl>
<dd>

**schema:** `str` — The schema (database) name.
    
</dd>
</dl>

<dl>
<dd>

**metric:** `MonitoringGetDatabaseMysqlSchemaLatencyRequestMetric` — Table I/O operation (insert, fetch, update, or delete).
    
</dd>
</dl>

<dl>
<dd>

**start:** `str` — UNIX timestamp to start metric window.
    
</dd>
</dl>

<dl>
<dd>

**end:** `str` — UNIX timestamp to end metric window.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">list_destinations</a>() -> MonitoringListDestinationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all logging destinations, send a GET request to `/v2/monitoring/sinks/destinations`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.list_destinations()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">create_destination</a>(...) -> MonitoringCreateDestinationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new destination, send a POST request to `/v2/monitoring/sinks/destinations`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, OpensearchConfigRequest
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.create_destination(
    name="managed_opensearch_cluster",
    type="opensearch_dbaas",
    config=OpensearchConfigRequest(
        endpoint="db-opensearch-nyc3-123456-do-user-123456-0.g.db.ondigitalocean.com",
        cluster_uuid="85148069-7e35-4999-80bd-6fa1637ca385",
        cluster_name="managed_dbaas_cluster",
        index_name="logs",
        retention_days=14,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `DestinationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_destination</a>(...) -> MonitoringGetDestinationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get the details of a destination, send a GET request to `/v2/monitoring/sinks/destinations/${destination_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_destination(
    destination_uuid="1a64809f-1708-48ee-a742-dec8d481b8d1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**destination_uuid:** `str` — A unique identifier for a destination.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">update_destination</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the details of a destination, send a PATCH request to `/v2/monitoring/sinks/destinations/${destination_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, OpensearchConfigRequest
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.update_destination(
    destination_uuid="1a64809f-1708-48ee-a742-dec8d481b8d1",
    type="opensearch_dbaas",
    config=OpensearchConfigRequest(
        endpoint="example.com",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**destination_uuid:** `str` — A unique identifier for a destination.
    
</dd>
</dl>

<dl>
<dd>

**request:** `DestinationRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">delete_destination</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a destination and all associated sinks, send a DELETE request to `/v2/monitoring/sinks/destinations/${destination_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.delete_destination(
    destination_uuid="1a64809f-1708-48ee-a742-dec8d481b8d1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**destination_uuid:** `str` — A unique identifier for a destination.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">list_sinks</a>(...) -> MonitoringListSinksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all sinks, send a GET request to `/v2/monitoring/sinks`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.list_sinks(
    resource_id="do:droplet:13457723",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resource_id:** `typing.Optional[Urn]` — A unique URN for a resource.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">create_sink</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new sink, send a POST request to `/v2/monitoring/sinks`. Forwards logs from the 
resources identified in `resources` to the specified pre-existing destination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.create_sink()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**destination_uuid:** `typing.Optional[str]` — A unique identifier for an already-existing destination.
    
</dd>
</dl>

<dl>
<dd>

**resources:** `typing.Optional[typing.List[SinkResource]]` — List of resources identified by their URNs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">get_sink</a>(...) -> MonitoringGetSinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get the details of a sink (resources and destination), send a GET request to `/v2/monitoring/sinks/${sink_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.get_sink(
    sink_uuid="78b172b6-52c3-4a4b-96d5-78d3f1a0b18c",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sink_uuid:** `str` — A unique identifier for a sink.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.monitoring.<a href="src/pydo/monitoring/client.py">delete_sink</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a sink, send a DELETE request to `/v2/monitoring/sinks/${sink_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.monitoring.delete_sink(
    sink_uuid="78b172b6-52c3-4a4b-96d5-78d3f1a0b18c",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sink_uuid:** `str` — A unique identifier for a sink.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## NFS
<details><summary><code>client.nfs.<a href="src/pydo/nfs/client.py">list</a>(...) -> NfsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list NFS shares, send a GET request to `/v2/nfs?region=${region}`.

A successful request will return all NFS shares belonging to the authenticated user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs.list(
    region="atl1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**region:** `typing.Optional[str]` — The DigitalOcean region slug (e.g., nyc2, atl1) where the NFS share resides.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.nfs.<a href="src/pydo/nfs/client.py">create</a>(...) -> NfsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new NFS share, send a POST request to `/v2/nfs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs.create(
    name="sammy-share-drive",
    size_gib=1024,
    region="atl1",
    vpc_ids=[
        "796c6fe3-2a1d-4da2-9f3e-38239827dc91"
    ],
    performance_tier="standard",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — The human-readable name of the share.
    
</dd>
</dl>

<dl>
<dd>

**size_gib:** `int` — The desired/provisioned size of the share in GiB (Gibibytes). Must be >= 50.
    
</dd>
</dl>

<dl>
<dd>

**region:** `str` — The DigitalOcean region slug (e.g., nyc2, atl1) where the NFS share resides.
    
</dd>
</dl>

<dl>
<dd>

**vpc_ids:** `typing.List[str]` — List of VPC IDs that should be able to access the share.
    
</dd>
</dl>

<dl>
<dd>

**performance_tier:** `typing.Optional[str]` — The performance tier of the share.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.nfs.<a href="src/pydo/nfs/client.py">get</a>(...) -> NfsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get an NFS share, send a GET request to `/v2/nfs/{nfs_id}?region=${region}`.

A successful request will return the NFS share.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs.get(
    nfs_id="0a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
    region="atl1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nfs_id:** `str` — The unique ID of the NFS share
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — The DigitalOcean region slug (e.g., nyc2, atl1) where the NFS share resides.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.nfs.<a href="src/pydo/nfs/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an NFS share, send a DELETE request to `/v2/nfs/{nfs_id}?region=${region}`.

A successful request will return a `204 No Content` status code.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs.delete(
    nfs_id="0a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
    region="atl1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nfs_id:** `str` — The unique ID of the NFS share
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — The DigitalOcean region slug (e.g., nyc2, atl1) where the NFS share resides.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.nfs.<a href="src/pydo/nfs/client.py">list_snapshot</a>(...) -> NfsSnapshotListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all NFS snapshots, send a GET request to `/v2/nfs/snapshots?region=${region}&share_id={share_id}`.

A successful request will return all NFS snapshots belonging to the authenticated user in the specified region.

Optionally, you can filter snapshots by a specific NFS share by including the `share_id` query parameter.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs.list_snapshot(
    region="atl1",
    share_id="0a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**region:** `typing.Optional[str]` — The DigitalOcean region slug (e.g., nyc2, atl1) where the NFS share resides.
    
</dd>
</dl>

<dl>
<dd>

**share_id:** `typing.Optional[str]` — The unique ID of an NFS share. If provided, only snapshots of this specific share will be returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.nfs.<a href="src/pydo/nfs/client.py">get_snapshot</a>(...) -> NfsSnapshotGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get an NFS snapshot, send a GET request to `/v2/nfs/snapshots/{nfs_snapshot_id}?region=${region}`.

A successful request will return the NFS snapshot.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs.get_snapshot(
    nfs_snapshot_id="0a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
    region="atl1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nfs_snapshot_id:** `str` — The unique ID of the NFS snapshot
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — The DigitalOcean region slug (e.g., nyc2, atl1) where the NFS share resides.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.nfs.<a href="src/pydo/nfs/client.py">delete_snapshot</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an NFS snapshot, send a DELETE request to `/v2/nfs/snapshots/{nfs_snapshot_id}?region=${region}`.

A successful request will return a `204 No Content` status code.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs.delete_snapshot(
    nfs_snapshot_id="0a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
    region="atl1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nfs_snapshot_id:** `str` — The unique ID of the NFS snapshot
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — The DigitalOcean region slug (e.g., nyc2, atl1) where the NFS share resides.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## NFS Actions
<details><summary><code>client.nfs_actions.<a href="src/pydo/nfs_actions/client.py">nfs_create_action</a>(...) -> NfsActionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To execute an action (such as resize) on a specified NFS share, 
send a POST request to `/v2/nfs/{nfs_id}/actions`. In the JSON body 
to the request, set the `type` attribute to on of the supported action types:

| Action                           | Details |
| -------------------------------- | ----------- |
| <nobr>`resize`</nobr>            | Resizes an NFS share. Set the size_gib attribute to a desired value in GiB |
| <nobr>`snapshot`</nobr>          | Takes a snapshot of an NFS share |
| <nobr>`attach`</nobr>            | Attaches an NFS share to a VPC. Set the vpc_id attribute to the desired VPC ID |
| <nobr>`detach`</nobr>            | Detaches an NFS share from a VPC. Set the vpc_id attribute to the desired VPC ID |
| <nobr>`reassign`</nobr>          | Reassigns an NFS share from one VPC to another. Set the old_vpc_id and new_vpc_id attributes to the desired VPC IDs |
| <nobr>`switch_performance_tier`</nobr> | Switches the performance tier of an NFS share. Set the performance_tier attribute to the desired tier (e.g., standard, high) |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, NfsActionResize
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.nfs_actions.nfs_create_action(
    nfs_id="0a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
    request=NfsActionResize(
        type="resize",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nfs_id:** `str` — The unique ID of the NFS share
    
</dd>
</dl>

<dl>
<dd>

**request:** `NfsCreateActionRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Partner Network Connect
<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_list</a>(...) -> PartnerAttachmentsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the Partner Attachments on your account, send a `GET` request to `/v2/partner_network_connect/attachments`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_create</a>(...) -> PartnerAttachmentsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new partner attachment, send a `POST` request to
`/v2/partner_network_connect/attachments` with a JSON object containing the
required configuration details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_create(
    name="env.prod-partner-network-connect",
    connection_bandwidth_in_mbps=1000,
    region="nyc",
    naas_provider="megaport",
    vpc_ids=[
        "c140286f-e6ce-4131-8b7b-df4590ce8d6a",
        "994a2735-dc84-11e8-80bc-3cfdfea9fba1"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — The name of the partner attachment. Must be unique and may only contain alphanumeric characters, dashes, and periods.
    
</dd>
</dl>

<dl>
<dd>

**connection_bandwidth_in_mbps:** `int` — Bandwidth (in Mbps) of the connection.
    
</dd>
</dl>

<dl>
<dd>

**region:** `PartnerAttachmentWritableRegion` — The region to create the partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**naas_provider:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**vpc_ids:** `typing.List[str]` — An array of VPCs IDs.
    
</dd>
</dl>

<dl>
<dd>

**parent_uuid:** `typing.Optional[str]` — Optional associated partner attachment UUID
    
</dd>
</dl>

<dl>
<dd>

**bgp:** `typing.Optional[PartnerAttachmentWritableBgp]` — Optional BGP configurations
    
</dd>
</dl>

<dl>
<dd>

**redundancy_zone:** `typing.Optional[PartnerAttachmentWritableRedundancyZone]` — Optional redundancy zone for the partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_get</a>(...) -> PartnerAttachmentsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get the details of a partner attachment, send a `GET` request to
`/v2/partner_network_connect/attachments/{pa_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_get(
    pa_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pa_id:** `str` — A unique identifier for a partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_delete</a>(...) -> PartnerAttachmentsDeleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an existing partner attachment, send a `DELETE` request to
`/v2/partner_network_connect/attachments/{pa_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_delete(
    pa_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pa_id:** `str` — A unique identifier for a partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_patch</a>(...) -> PartnerAttachmentsPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an existing partner attachment, send a `PATCH` request to
`/v2/partner_network_connect/attachments/{pa_id}` with a JSON object containing the
fields to be updated.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, PartnerAttachmentUpdatableName
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_patch(
    pa_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    request=PartnerAttachmentUpdatableName(
        name="env.prod-partner-network-connect",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pa_id:** `str` — A unique identifier for a partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**request:** `PartnerAttachmentUpdatable` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_get_bgp_auth_key</a>(...) -> PartnerAttachmentsGetBgpAuthKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get the current BGP auth key for a partner attachment, send a `GET` request to
`/v2/partner_network_connect/attachments/{pa_id}/bgp_auth_key`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_get_bgp_auth_key(
    pa_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pa_id:** `str` — A unique identifier for a partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_list_remote_routes</a>(...) -> PartnerAttachmentsListRemoteRoutesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all remote routes associated with a partner attachment, send a `GET` request to
`/v2/partner_network_connect/attachments/{pa_id}/remote_routes`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_list_remote_routes(
    pa_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pa_id:** `str` — A unique identifier for a partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_get_service_key</a>(...) -> PartnerAttachmentsGetServiceKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get the current service key for a partner attachment, send a `GET` request to
`/v2/partner_network_connect/attachments/{pa_id}/service_key`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_get_service_key(
    pa_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pa_id:** `str` — A unique identifier for a partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.partner_network_connect.<a href="src/pydo/partner_network_connect/client.py">partner_attachments_create_service_key</a>(...) -> PartnerAttachmentsCreateServiceKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This operation generates a new service key for the specified partner attachment. The operation is asynchronous, and the response is an empty JSON object returned with a 202 status code. To poll for the new service key, send a `GET` request to `/v2/partner_network_connect/attachments/{pa_id}/service_key`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.partner_network_connect.partner_attachments_create_service_key(
    pa_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pa_id:** `str` — A unique identifier for a partner attachment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Projects
<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">list</a>(...) -> ProjectsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all your projects, send a GET request to `/v2/projects`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">create</a>(...) -> ProjectsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a project, send a POST request to `/v2/projects`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.create()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ProjectBase` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">get_default</a>() -> ProjectsGetDefaultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get your default project, send a GET request to `/v2/projects/default`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.get_default()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">update_default</a>(...) -> ProjectsUpdateDefaultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update you default project, send a PUT request to `/v2/projects/default`. All of the following attributes must be sent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.update_default()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Project` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">patch_default</a>(...) -> ProjectsPatchDefaultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update only specific attributes of your default project, send a PATCH request to `/v2/projects/default`. At least one of the following attributes needs to be sent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.patch_default(
    name="my-web-api",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Project` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">get</a>(...) -> ProjectsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a project, send a GET request to `/v2/projects/$PROJECT_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.get(
    project_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` — A unique identifier for a project.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">update</a>(...) -> ProjectsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a project, send a PUT request to `/v2/projects/$PROJECT_ID`. All of the following attributes must be sent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.update(
    project_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` — A unique identifier for a project.
    
</dd>
</dl>

<dl>
<dd>

**request:** `Project` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a project, send a DELETE request to `/v2/projects/$PROJECT_ID`. To
be deleted, a project must not have any resources assigned to it. Any existing
resources must first be reassigned or destroyed, or you will receive a 412 error.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.delete(
    project_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` — A unique identifier for a project.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.projects.<a href="src/pydo/projects/client.py">patch</a>(...) -> ProjectsPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update only specific attributes of a project, send a PATCH request to `/v2/projects/$PROJECT_ID`. At least one of the following attributes needs to be sent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.projects.patch(
    project_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    name="my-web-api",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` — A unique identifier for a project.
    
</dd>
</dl>

<dl>
<dd>

**request:** `Project` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Project Resources
<details><summary><code>client.project_resources.<a href="src/pydo/project_resources/client.py">projects_list_resources</a>(...) -> ProjectsListResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all your resources in a project, send a GET request to `/v2/projects/$PROJECT_ID/resources`.

This endpoint will only return resources that you are authorized to see. For example, to see Droplets in a project, include the `droplet:read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.project_resources.projects_list_resources(
    project_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` — A unique identifier for a project.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.project_resources.<a href="src/pydo/project_resources/client.py">projects_assign_resources</a>(...) -> ProjectsAssignResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To assign resources to a project, send a POST request to `/v2/projects/$PROJECT_ID/resources`.

You must have both `project:update` and `<resource>:read` scopes to assign new resources. For example, to assign a Droplet to a project, include both the `project:update` and `droplet:read` scopes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.project_resources.projects_assign_resources(
    project_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    resources=[
        "do:droplet:13457723",
        "do:domain:example.com"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` — A unique identifier for a project.
    
</dd>
</dl>

<dl>
<dd>

**request:** `ProjectAssignment` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.project_resources.<a href="src/pydo/project_resources/client.py">projects_list_resources_default</a>() -> ProjectsListResourcesDefaultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all your resources in your default project, send a GET request to `/v2/projects/default/resources`.

Only resources that you are authorized to see will be returned. For example, to see Droplets in a project, include the `droplet:read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.project_resources.projects_list_resources_default()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.project_resources.<a href="src/pydo/project_resources/client.py">projects_assign_resources_default</a>(...) -> ProjectsAssignResourcesDefaultResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To assign resources to your default project, send a POST request to `/v2/projects/default/resources`.

You must have both project:update and <resource>:read scopes to assign new resources. For example, to assign a Droplet to the default project, include both the `project:update` and `droplet:read` scopes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.project_resources.projects_assign_resources_default(
    resources=[
        "do:droplet:13457723",
        "do:domain:example.com"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ProjectAssignment` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Regions
<details><summary><code>client.regions.<a href="src/pydo/regions/client.py">list</a>(...) -> RegionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the regions that are available, send a GET request to `/v2/regions`.
The response will be a JSON object with a key called `regions`. The value of this will be an array of `region` objects, each of which will contain the standard region attributes.
Note: results are paginated. Use the `per_page` and `page` query parameters to control the slice you receive — see `meta.total` in the response for the full count.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.regions.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Container Registries
<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_list</a>() -> RegistriesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get information about any container registry in your account, send a GET request to `/v2/registries/`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_create</a>(...) -> RegistriesCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create your container registry, send a POST request to `/v2/registries`.

The `name` becomes part of the URL for images stored in the registry. For
example, if your registry is called `example`, an image in it will have the
URL `registry.digitalocean.com/example/image:tag`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_create(
    name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — A globally unique name for the container registry. Must be lowercase and be composed only of numbers, letters and `-`, up to a limit of 63 characters.
    
</dd>
</dl>

<dl>
<dd>

**subscription_tier_slug:** `typing.Optional[MultiregistryCreateSubscriptionTierSlug]` — The slug of the subscription tier to sign up for. Valid values can be retrieved using the options endpoint.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[MultiregistryCreateRegion]` — Slug of the region where registry data is stored. When not provided, a region will be selected.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_get</a>(...) -> RegistriesGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get information about any container registry in your account, send a GET request to `/v2/registries/{registry_name}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_get(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete your container registry, destroying all container image data stored in it, send a DELETE request to `/v2/registries/{registry_name}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_delete(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_get_docker_credentials</a>(...) -> DockerCredentials</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

In order to access your container registry with the Docker client or from a
Kubernetes cluster, you will need to configure authentication. The necessary
JSON configuration can be retrieved by sending a GET request to
`/v2/registries/{registry_name}/docker-credentials`.

The response will be in the format of a Docker `config.json` file. To use the
config in your Kubernetes cluster, create a Secret with:

    kubectl create secret generic docr \
      --from-file=.dockerconfigjson=config.json \
      --type=kubernetes.io/dockerconfigjson

By default, the returned credentials have read-only access to your registry
and cannot be used to push images. This is appropriate for most Kubernetes
clusters. To retrieve read/write credentials, suitable for use with the Docker
client or in a CI system, read_write may be provided as query parameter. For
example: `/v2/registries/{registry_name}/docker-credentials?read_write=true`

By default, the returned credentials will not expire. To retrieve credentials
with an expiry set, expiry_seconds may be provided as a query parameter. For
example: `/v2/registries/{registry_name}/docker-credentials?expiry_seconds=3600` will return
credentials that expire after one hour.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_get_docker_credentials(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_get_subscription</a>() -> RegistriesGetSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A subscription is automatically created when you configure your container registry. To get information about your subscription, send a GET request to `/v2/registries/subscription`. It is similar to GET `/v2/registry/subscription`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_get_subscription()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_update_subscription</a>(...) -> RegistriesUpdateSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

After creating your registry, you can switch to a different subscription tier to better suit your needs. To do this, send a POST request to `/v2/registries/subscription`. It is similar to POST `/v2/registry/subscription`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_update_subscription()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tier_slug:** `typing.Optional[RegistriesUpdateSubscriptionRequestTierSlug]` — The slug of the subscription tier to sign up for.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_get_options</a>() -> RegistriesGetOptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint serves to provide additional information as to which option values are available when creating a container registry.
There are multiple subscription tiers available for container registry. Each tier allows a different number of image repositories to be created in your registry, and has a different amount of storage and transfer included.
There are multiple regions available for container registry and controls where your data is stored.
To list the available options, send a GET request to `/v2/registries/options`. This is similar to GET `/v2/registry/options`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_get_options()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_get_garbage_collection</a>(...) -> RegistriesGetGarbageCollectionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get information about the currently-active garbage collection for a registry, send a GET request to `/v2/registry/$REGISTRY_NAME/garbage-collection`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_get_garbage_collection(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_run_garbage_collection</a>(...) -> RegistriesRunGarbageCollectionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Garbage collection enables users to clear out unreferenced blobs (layer &
manifest data) after deleting one or more manifests from a repository. If
there are no unreferenced blobs resulting from the deletion of one or more
manifests, garbage collection is effectively a noop.
[See here for more information](https://docs.digitalocean.com/products/container-registry/how-to/clean-up-container-registry/)
about how and why you should clean up your container registry periodically.

To request a garbage collection run on your registry, send a POST request to
`/v2/registries/$REGISTRY_NAME/garbage-collection`. This will initiate the
following sequence of events on your registry.

* Set the registry to read-only mode, meaning no further write-scoped
  JWTs will be issued to registry clients. Existing write-scoped JWTs will
  continue to work until they expire which can take up to 15 minutes.
* Wait until all existing write-scoped JWTs have expired.
* Scan all registry manifests to determine which blobs are unreferenced.
* Delete all unreferenced blobs from the registry.
* Record the number of blobs deleted and bytes freed, mark the garbage
  collection status as `success`.
* Remove the read-only mode restriction from the registry, meaning write-scoped
  JWTs will once again be issued to registry clients.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_run_garbage_collection(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_list_garbage_collections</a>(...) -> RegistriesListGarbageCollectionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get information about past garbage collections for a registry, send a GET request to `/v2/registry/$REGISTRY_NAME/garbage-collections`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_list_garbage_collections(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_update_garbage_collection</a>(...) -> RegistriesUpdateGarbageCollectionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To cancel the currently-active garbage collection for a registry, send a PUT request to `/v2/registries/$REGISTRY_NAME/garbage-collection/$GC_UUID` and specify one or more of the attributes below. It is similar to PUT `/v2/registries/$REGISTRY_NAME/garbage-collection/$GC_UUID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_update_garbage_collection(
    registry_name="example",
    garbage_collection_uuid="eff0feee-49c7-4e8f-ba5c-a320c109c8a8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**garbage_collection_uuid:** `str` — The UUID of a garbage collection run.
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdateRegistry` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_list_repositories_v2</a>(...) -> RegistriesListRepositoriesV2Response</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all repositories in your container registry, send a GET request to `/v2/registries/$REGISTRY_NAME/repositoriesV2`. It is similar to GET `/v2/registry/$REGISTRY_NAME/repositoriesV2`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_list_repositories_v2(
    registry_name="example",
    page_token="eyJUb2tlbiI6IkNnZGpiMjlz",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return. Ignored when 'page_token' is provided.
    
</dd>
</dl>

<dl>
<dd>

**page_token:** `typing.Optional[str]` — Token to retrieve of the next or previous set of results more quickly than using 'page'.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_delete_repository</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a container repository including all of its tags, send a DELETE request to
`/v2/registries/$REGISTRY_NAME/repositories/$REPOSITORY_NAME`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_delete_repository(
    registry_name="example",
    repository_name="repo-1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_list_repository_tags</a>(...) -> RegistriesListRepositoryTagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all tags in one of your container registry's repository, send a GET
request to `/v2/registries/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/tags`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to list tags for
`registry.digitalocean.com/example/my/repo`, the path would be
`/v2/registry/example/repositories/my%2Frepo/tags`. 

It is similar to GET `/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/tags`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_list_repository_tags(
    registry_name="example",
    repository_name="repo-1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_delete_repository_tag</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a container repository tag in on of our container registries, send a DELETE request to
`/v2/registries/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/tags/$TAG`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to delete
`registry.digitalocean.com/example/my/repo:mytag`, the path would be
`/v2/registry/example/repositories/my%2Frepo/tags/mytag`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully. It is similar to DELETE `/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/tags/$TAG`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_delete_repository_tag(
    registry_name="example",
    repository_name="repo-1",
    repository_tag="06a447a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**repository_tag:** `str` — The name of a container registry repository tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_list_repository_manifests</a>(...) -> RegistriesListRepositoryManifestsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all manifests in your container registry repository, send a GET
request to `/v2/registries/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/digests`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to list manifests for
`registry.digitalocean.com/example/my/repo`, the path would be
`/v2/registry/example/repositories/my%2Frepo/digests`.

It is similar to `/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/digests`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_list_repository_manifests(
    registry_name="example",
    repository_name="repo-1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_delete_repository_manifest</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a container repository manifest by digest in one of your registries, send a DELETE request to
`/v2/registries/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/digests/$MANIFEST_DIGEST`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to delete
`registry.digitalocean.com/example/my/repo@sha256:abcd`, the path would be
`/v2/registry/example/repositories/my%2Frepo/digests/sha256:abcd`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.

It is similar to DELETE `/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/digests/$MANIFEST_DIGEST`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_delete_repository_manifest(
    registry_name="example",
    repository_name="repo-1",
    manifest_digest="sha256:cb8a924afdf0229ef7515d9e5b3024e23b3eb03ddbba287f4a19c6ac90b8d221",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**manifest_digest:** `str` — The manifest digest of a container registry repository tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registries.<a href="src/pydo/container_registries/client.py">registries_validate_name</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To validate that a container registry name is available for use, send a POST
request to `/v2/registries/validate-name`.

If the name is both formatted correctly and available, the response code will
be 204 and contain no body. If the name is already in use, the response will
be a 409 Conflict. 

It is similar to `/v2/registry/validate-name`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registries.registries_validate_name(
    name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ValidateRegistry` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Container Registry
<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_get</a>() -> RegistryGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To get information about your container registry, send a GET
request to `/v2/registry`.

This operation is not compatible with multiple registries in a DO account. You should use `/v2/registries/{registry_name}` instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_create</a>(...) -> RegistryCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To create your container registry, send a POST request to `/v2/registry`.

The `name` becomes part of the URL for images stored in the registry. For
example, if your registry is called `example`, an image in it will have the
URL `registry.digitalocean.com/example/image:tag`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_create(
    name="example",
    subscription_tier_slug="starter",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — A globally unique name for the container registry. Must be lowercase and be composed only of numbers, letters and `-`, up to a limit of 63 characters.
    
</dd>
</dl>

<dl>
<dd>

**subscription_tier_slug:** `RegistryCreateSubscriptionTierSlug` — The slug of the subscription tier to sign up for. Valid values can be retrieved using the options endpoint.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[RegistryCreateRegion]` — Slug of the region where registry data is stored. When not provided, a region will be selected.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_delete</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To delete your container registry, destroying all container image
data stored in it, send a DELETE request to `/v2/registry`.

This operation is not compatible with multiple registries in a DO account. You should use `/v2/registries/{registry_name}` instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_delete()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_get_subscription</a>() -> RegistryGetSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

A subscription is automatically created when you configure your
container registry. To get information about your subscription, send a GET
request to `/v2/registry/subscription`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_get_subscription()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_update_subscription</a>(...) -> RegistryUpdateSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

After creating your registry, you can switch to a different
subscription tier to better suit your needs. To do this, send a POST request
to `/v2/registry/subscription`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_update_subscription()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tier_slug:** `typing.Optional[RegistryUpdateSubscriptionRequestTierSlug]` — The slug of the subscription tier to sign up for.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_get_docker_credentials</a>(...) -> DockerCredentials</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

In order to access your container registry with the Docker client or from a
Kubernetes cluster, you will need to configure authentication. The necessary
JSON configuration can be retrieved by sending a GET request to
`/v2/registry/docker-credentials`.

The response will be in the format of a Docker `config.json` file. To use the
config in your Kubernetes cluster, create a Secret with:

    kubectl create secret generic docr \
      --from-file=.dockerconfigjson=config.json \
      --type=kubernetes.io/dockerconfigjson

By default, the returned credentials have read-only access to your registry
and cannot be used to push images. This is appropriate for most Kubernetes
clusters. To retrieve read/write credentials, suitable for use with the Docker
client or in a CI system, read_write may be provided as query parameter. For
example: `/v2/registry/docker-credentials?read_write=true`

By default, the returned credentials will not expire. To retrieve credentials
with an expiry set, expiry_seconds may be provided as a query parameter. For
example: `/v2/registry/docker-credentials?expiry_seconds=3600` will return
credentials that expire after one hour.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_get_docker_credentials()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**expiry_seconds:** `typing.Optional[int]` — The duration in seconds that the returned registry credentials will be valid. If not set or 0, the credentials will not expire.
    
</dd>
</dl>

<dl>
<dd>

**read_write:** `typing.Optional[bool]` — By default, the registry credentials allow for read-only access. Set this query parameter to `true` to obtain read-write credentials.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_validate_name</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

 To validate that a container registry name is available for use, send a POST
 request to `/v2/registry/validate-name`.

 If the name is both formatted correctly and available, the response code will
 be 204 and contain no body. If the name is already in use, the response will
 be a 409 Conflict.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_validate_name(
    name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ValidateRegistry` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_list_repositories</a>(...) -> RegistryListRepositoriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

This endpoint has been deprecated in favor of the _List All Container Registry Repositories [V2]_ endpoint.

To list all repositories in your container registry, send a GET
request to `/v2/registry/$REGISTRY_NAME/repositories`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_list_repositories(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_list_repositories_v2</a>(...) -> RegistryListRepositoriesV2Response</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To list all repositories in your container registry, send a GET
request to `/v2/registry/$REGISTRY_NAME/repositoriesV2`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_list_repositories_v2(
    registry_name="example",
    page_token="eyJUb2tlbiI6IkNnZGpiMjlz",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return. Ignored when 'page_token' is provided.
    
</dd>
</dl>

<dl>
<dd>

**page_token:** `typing.Optional[str]` — Token to retrieve of the next or previous set of results more quickly than using 'page'.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_list_repository_tags</a>(...) -> RegistryListRepositoryTagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To list all tags in your container registry repository, send a GET
request to `/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/tags`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to list tags for
`registry.digitalocean.com/example/my/repo`, the path would be
`/v2/registry/example/repositories/my%2Frepo/tags`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_list_repository_tags(
    registry_name="example",
    repository_name="repo-1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_delete_repository_tag</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To delete a container repository tag, send a DELETE request to
`/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/tags/$TAG`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to delete
`registry.digitalocean.com/example/my/repo:mytag`, the path would be
`/v2/registry/example/repositories/my%2Frepo/tags/mytag`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_delete_repository_tag(
    registry_name="example",
    repository_name="repo-1",
    repository_tag="06a447a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**repository_tag:** `str` — The name of a container registry repository tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_list_repository_manifests</a>(...) -> RegistryListRepositoryManifestsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To list all manifests in your container registry repository, send a GET
request to `/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/digests`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to list manifests for
`registry.digitalocean.com/example/my/repo`, the path would be
`/v2/registry/example/repositories/my%2Frepo/digests`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_list_repository_manifests(
    registry_name="example",
    repository_name="repo-1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_delete_repository_manifest</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To delete a container repository manifest by digest, send a DELETE request to
`/v2/registry/$REGISTRY_NAME/repositories/$REPOSITORY_NAME/digests/$MANIFEST_DIGEST`.

Note that if your repository name contains `/` characters, it must be
URL-encoded in the request URL. For example, to delete
`registry.digitalocean.com/example/my/repo@sha256:abcd`, the path would be
`/v2/registry/example/repositories/my%2Frepo/digests/sha256:abcd`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_delete_repository_manifest(
    registry_name="example",
    repository_name="repo-1",
    manifest_digest="sha256:cb8a924afdf0229ef7515d9e5b3024e23b3eb03ddbba287f4a19c6ac90b8d221",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**repository_name:** `str` — The name of a container registry repository. If the name contains `/` characters, they must be URL-encoded, e.g. `%2F`.
    
</dd>
</dl>

<dl>
<dd>

**manifest_digest:** `str` — The manifest digest of a container registry repository tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_get_garbage_collection</a>(...) -> RegistryGetGarbageCollectionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To get information about the currently-active garbage collection
for a registry, send a GET request to `/v2/registry/$REGISTRY_NAME/garbage-collection`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_get_garbage_collection(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_run_garbage_collection</a>(...) -> RegistryRunGarbageCollectionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

Garbage collection enables users to clear out unreferenced blobs (layer &
manifest data) after deleting one or more manifests from a repository. If
there are no unreferenced blobs resulting from the deletion of one or more
manifests, garbage collection is effectively a noop.
[See here for more information](https://docs.digitalocean.com/products/container-registry/how-to/clean-up-container-registry/)
about how and why you should clean up your container registry periodically.

To request a garbage collection run on your registry, send a POST request to
`/v2/registry/$REGISTRY_NAME/garbage-collection`. This will initiate the
following sequence of events on your registry.

* Set the registry to read-only mode, meaning no further write-scoped
  JWTs will be issued to registry clients. Existing write-scoped JWTs will
  continue to work until they expire which can take up to 15 minutes.
* Wait until all existing write-scoped JWTs have expired.
* Scan all registry manifests to determine which blobs are unreferenced.
* Delete all unreferenced blobs from the registry.
* Record the number of blobs deleted and bytes freed, mark the garbage
  collection status as `success`.
* Remove the read-only mode restriction from the registry, meaning write-scoped
  JWTs will once again be issued to registry clients.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_run_garbage_collection(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[RegistryRunGcType]` — Type of the garbage collection to run against this registry
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_list_garbage_collections</a>(...) -> RegistryListGarbageCollectionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To get information about past garbage collections for a registry,
send a GET request to `/v2/registry/$REGISTRY_NAME/garbage-collections`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_list_garbage_collections(
    registry_name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_update_garbage_collection</a>(...) -> RegistryUpdateGarbageCollectionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

To cancel the currently-active garbage collection for a registry,
send a PUT request to `/v2/registry/$REGISTRY_NAME/garbage-collection/$GC_UUID`
and specify one or more of the attributes below.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_update_garbage_collection(
    registry_name="example",
    garbage_collection_uuid="eff0feee-49c7-4e8f-ba5c-a320c109c8a8",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**registry_name:** `str` — The name of a container registry.
    
</dd>
</dl>

<dl>
<dd>

**garbage_collection_uuid:** `str` — The UUID of a garbage collection run.
    
</dd>
</dl>

<dl>
<dd>

**request:** `UpdateRegistry` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.container_registry.<a href="src/pydo/container_registry/client.py">registry_get_options</a>() -> RegistryGetOptionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

**Note: This endpoint is deprecated and may be removed in a future version. There is no alternative.****Note: This endpoint is deprecated. Please use the `/v2/registries` endpoint instead.**

This endpoint serves to provide additional information as to which option values
are available when creating a container registry.

There are multiple subscription tiers available for container registry. Each
tier allows a different number of image repositories to be created in your
registry, and has a different amount of storage and transfer included.

There are multiple regions available for container registry and controls
where your data is stored.

To list the available options, send a GET request to
`/v2/registry/options`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.container_registry.registry_get_options()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reserved IPs
<details><summary><code>client.reserved_i_ps.<a href="src/pydo/reserved_i_ps/client.py">reserved_i_ps_list</a>(...) -> ReservedIPsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the reserved IPs available on your account, send a GET request to `/v2/reserved_ips`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_ps.reserved_i_ps_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_i_ps.<a href="src/pydo/reserved_i_ps/client.py">reserved_i_ps_create</a>(...) -> ReservedIPsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

On creation, a reserved IP must be either assigned to a Droplet or reserved to a region.
* To create a new reserved IP assigned to a Droplet, send a POST
  request to `/v2/reserved_ips` with the `droplet_id` attribute.

* To create a new reserved IP reserved to a region, send a POST request to
  `/v2/reserved_ips` with the `region` attribute.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ReservedIpCreateDropletId
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_ps.reserved_i_ps_create(
    request=ReservedIpCreateDropletId(
        droplet_id=2457247,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ReservedIpCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_i_ps.<a href="src/pydo/reserved_i_ps/client.py">reserved_i_ps_get</a>(...) -> ReservedIPsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about a reserved IP, send a GET request to `/v2/reserved_ips/$RESERVED_IP_ADDR`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_ps.reserved_i_ps_get(
    reserved_ip="45.55.96.47",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reserved_ip:** `str` — A reserved IP address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_i_ps.<a href="src/pydo/reserved_i_ps/client.py">reserved_i_ps_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a reserved IP and remove it from your account, send a DELETE request
to `/v2/reserved_ips/$RESERVED_IP_ADDR`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_ps.reserved_i_ps_delete(
    reserved_ip="45.55.96.47",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reserved_ip:** `str` — A reserved IP address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reserved IP Actions
<details><summary><code>client.reserved_ip_actions.<a href="src/pydo/reserved_ip_actions/client.py">reserved_i_ps_actions_list</a>(...) -> ReservedIPsActionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve all actions that have been executed on a reserved IP, send a GET request to `/v2/reserved_ips/$RESERVED_IP/actions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_ip_actions.reserved_i_ps_actions_list(
    reserved_ip="45.55.96.47",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reserved_ip:** `str` — A reserved IP address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_ip_actions.<a href="src/pydo/reserved_ip_actions/client.py">reserved_i_ps_actions_post</a>(...) -> ReservedIPsActionsPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To initiate an action on a reserved IP send a POST request to
`/v2/reserved_ips/$RESERVED_IP/actions`. In the JSON body to the request,
set the `type` attribute to on of the supported action types:

| Action     | Details
|------------|--------
| `assign`   | Assigns a reserved IP to a Droplet
| `unassign` | Unassign a reserved IP from a Droplet
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ReservedIpActionUnassign
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_ip_actions.reserved_i_ps_actions_post(
    reserved_ip="45.55.96.47",
    request=ReservedIpActionUnassign(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reserved_ip:** `str` — A reserved IP address.
    
</dd>
</dl>

<dl>
<dd>

**request:** `ReservedIPsActionsPostRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_ip_actions.<a href="src/pydo/reserved_ip_actions/client.py">reserved_i_ps_actions_get</a>(...) -> ReservedIPsActionsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the status of a reserved IP action, send a GET request to `/v2/reserved_ips/$RESERVED_IP/actions/$ACTION_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_ip_actions.reserved_i_ps_actions_get(
    reserved_ip="45.55.96.47",
    action_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reserved_ip:** `str` — A reserved IP address.
    
</dd>
</dl>

<dl>
<dd>

**action_id:** `int` — A unique numeric ID that can be used to identify and reference an action.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Reserved IPv6
<details><summary><code>client.reserved_i_pv6.<a href="src/pydo/reserved_i_pv6/client.py">reserved_i_pv6list</a>(...) -> ReservedIPv6ListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the reserved IPv6s available on your account, send a GET request to `/v2/reserved_ipv6`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_pv6.reserved_i_pv6list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_i_pv6.<a href="src/pydo/reserved_i_pv6/client.py">reserved_i_pv6create</a>(...) -> ReservedIPv6CreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

On creation, a reserved IPv6 must be reserved to a region.
* To create a new reserved IPv6 reserved to a region, send a POST request to
  `/v2/reserved_ipv6` with the `region_slug` attribute.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_pv6.reserved_i_pv6create(
    region_slug="nyc3",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**region_slug:** `str` — The slug identifier for the region the reserved IPv6 will be reserved to.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_i_pv6.<a href="src/pydo/reserved_i_pv6/client.py">reserved_i_pv6get</a>(...) -> ReservedIPv6GetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about a reserved IPv6, send a GET request to `/v2/reserved_ipv6/$RESERVED_IPV6`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_pv6.reserved_i_pv6get(
    reserved_ipv6="2409:40d0:f7:1017:74b4:3a96:105e:4c6e",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reserved_ipv6:** `str` — A reserved IPv6 address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.reserved_i_pv6.<a href="src/pydo/reserved_i_pv6/client.py">reserved_i_pv6delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a reserved IP and remove it from your account, send a DELETE request
to `/v2/reserved_ipv6/$RESERVED_IPV6`.

A successful request will receive a 204 status code with no body in response.
This indicates that the request was processed successfully.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.reserved_i_pv6.reserved_i_pv6delete(
    reserved_ipv6="2409:40d0:f7:1017:74b4:3a96:105e:4c6e",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reserved_ipv6:** `str` — A reserved IPv6 address.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## BYOIP Prefixes
<details><summary><code>client.byoip_prefixes.<a href="src/pydo/byoip_prefixes/client.py">byoip_prefixes_list</a>(...) -> ByoipPrefixesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all BYOIP prefixes, send a GET request to `/v2/byoip_prefixes`.
A successful response will return a list of all BYOIP prefixes associated with the account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.byoip_prefixes.byoip_prefixes_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.byoip_prefixes.<a href="src/pydo/byoip_prefixes/client.py">byoip_prefixes_create</a>(...) -> ByoipPrefixesCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a BYOIP prefix, send a POST request to `/v2/byoip_prefixes`.

A successful request will initiate the process of bringing your BYOIP Prefix into your account.
The response will include the details of the created prefix, including its UUID and status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.byoip_prefixes.byoip_prefixes_create(
    prefix="203.11.13.0/24",
    region="nyc3",
    signature="<sample-signature>",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prefix:** `str` — The IP prefix in CIDR notation to bring
    
</dd>
</dl>

<dl>
<dd>

**region:** `str` — The region where the prefix will be created
    
</dd>
</dl>

<dl>
<dd>

**signature:** `str` — The signature hash for the prefix creation request
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.byoip_prefixes.<a href="src/pydo/byoip_prefixes/client.py">byoip_prefixes_get</a>(...) -> ByoipPrefixesGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a BYOIP prefix, send a GET request to `/v2/byoip_prefixes/$byoip_prefix_uuid`. 

A successful response will return the details of the specified BYOIP prefix.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.byoip_prefixes.byoip_prefixes_get(
    byoip_prefix_uuid="f47ac10b-58cc-4372-a567-0e02b2c3d479",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**byoip_prefix_uuid:** `str` — The unique identifier for the BYOIP Prefix.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.byoip_prefixes.<a href="src/pydo/byoip_prefixes/client.py">byoip_prefixes_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a BYOIP prefix and remove it from your account, send a DELETE request
to `/v2/byoip_prefixes/$byoip_prefix_uuid`.

A successful request will receive a 202 status code with no body in response.
This indicates that the request was accepted and the prefix is being deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.byoip_prefixes.byoip_prefixes_delete(
    byoip_prefix_uuid="f47ac10b-58cc-4372-a567-0e02b2c3d479",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**byoip_prefix_uuid:** `str` — The unique identifier for the BYOIP Prefix.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.byoip_prefixes.<a href="src/pydo/byoip_prefixes/client.py">byoip_prefixes_patch</a>(...) -> ByoipPrefixesPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a BYOIP prefix, send a PATCH request to `/v2/byoip_prefixes/$byoip_prefix_uuid`.

Currently, you can update the advertisement status of the prefix.
The response will include the updated details of the prefix.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.byoip_prefixes.byoip_prefixes_patch(
    byoip_prefix_uuid="f47ac10b-58cc-4372-a567-0e02b2c3d479",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**byoip_prefix_uuid:** `str` — A unique identifier for a BYOIP prefix.
    
</dd>
</dl>

<dl>
<dd>

**advertise:** `typing.Optional[bool]` — Whether the BYOIP prefix should be advertised
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.byoip_prefixes.<a href="src/pydo/byoip_prefixes/client.py">byoip_prefixes_list_resources</a>(...) -> ByoipPrefixesListResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list resources associated with BYOIP prefixes, send a GET request to `/v2/byoip_prefixes/{byoip_prefix_uuid}/ips`.

A successful response will return a list of resources associated with the specified BYOIP prefix.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.byoip_prefixes.byoip_prefixes_list_resources(
    byoip_prefix_uuid="f47ac10b-58cc-4372-a567-0e02b2c3d479",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**byoip_prefix_uuid:** `str` — The unique identifier for the BYOIP Prefix.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Security
<details><summary><code>client.security.<a href="src/pydo/security/client.py">list_scans</a>(...) -> SecurityListScansResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all CSPM scans, send a GET request to `/v2/security/scans`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.list_scans()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">create_scan</a>() -> SecurityCreateScanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a CSPM scan, send a POST request to `/v2/security/scans`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.create_scan()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">get_scan</a>(...) -> SecurityGetScanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a CSPM scan by ID, send a GET request to `/v2/security/scans/{scan_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.get_scan(
    scan_id="497dcba3-ecbf-4587-a2dd-5eb0665e6880",
    type="CSPM",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scan_id:** `str` — The scan UUID.
    
</dd>
</dl>

<dl>
<dd>

**severity:** `typing.Optional[SecurityGetScanRequestSeverity]` — The finding severity level to include.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[str]` — The finding type to include.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">get_latest_scan</a>(...) -> SecurityGetLatestScanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get the latest CSPM scan, send a GET request to `/v2/security/scans/latest`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.get_latest_scan(
    type="CSPM",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**severity:** `typing.Optional[SecurityGetLatestScanRequestSeverity]` — The finding severity level to include.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[str]` — The finding type to include.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">create_scan_rule</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To mark a scan finding as a false positive, send a POST request to
`/v2/security/scans/rules` to create a new scan rule.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.create_scan_rule()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**resource:** `typing.Optional[str]` — The URN of a resource to exclude from future scans.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">list_scan_finding_affected_resources</a>(...) -> SecurityListScanFindingAffectedResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get affected resources for a scan finding, send a GET request to `/v2/security/scans/{scan_id}/findings/{finding_uuid}/affected_resources`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.list_scan_finding_affected_resources(
    scan_id="497dcba3-ecbf-4587-a2dd-5eb0665e6880",
    finding_uuid="50e14f43-dd4e-412f-864d-78943ea28d91",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scan_id:** `str` — The scan UUID.
    
</dd>
</dl>

<dl>
<dd>

**finding_uuid:** `str` — The finding UUID.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">list_settings</a>(...) -> Settings</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list CSPM scan settings, send a GET request to `/v2/security/settings`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.list_settings()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">update_settings_plan</a>(...) -> SecurityUpdateSettingsPlanResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update CSPM plan coverage, send a PUT request to `/v2/security/settings/plan`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.update_settings_plan()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tier_coverage:** `typing.Optional[typing.Dict[str, SecurityUpdateSettingsPlanRequestTierCoverageValue]]` — Scan coverage for each available plan tier.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">create_suppression</a>(...) -> SuppressedResourceRoot</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To suppress scan findings, send a POST request to `/v2/security/settings/suppressions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.create_suppression()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rule_uuid:** `typing.Optional[str]` — The rule UUID to suppress for the listed resources.
    
</dd>
</dl>

<dl>
<dd>

**resources:** `typing.Optional[typing.List[str]]` — The URNs of resources to suppress for the rule.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.security.<a href="src/pydo/security/client.py">delete_suppression</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To remove a suppression, send a DELETE request to `/v2/security/settings/suppressions/{suppression_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.security.delete_suppression(
    suppression_uuid="5b3b2b2d-5c9c-4a61-9e2f-4d8f80f30a12",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suppression_uuid:** `str` — The suppression UUID to remove.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sizes
<details><summary><code>client.sizes.<a href="src/pydo/sizes/client.py">list</a>(...) -> SizesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of available Droplet sizes, send a GET request to `/v2/sizes`.
The response will be a JSON object with a key called `sizes`. The value of this will be an array of `size` objects each of which contain the standard size attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.sizes.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Snapshots
<details><summary><code>client.snapshots.<a href="src/pydo/snapshots/client.py">list</a>(...) -> SnapshotsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the snapshots available on your account, send a GET request to
`/v2/snapshots`.

The response will be a JSON object with a key called `snapshots`. This will be
set to an array of `snapshot` objects, each of which will contain the standard
snapshot attributes.

### Filtering Results by Resource Type

It's possible to request filtered results by including certain query parameters.

#### List Droplet Snapshots

To retrieve only snapshots based on Droplets, include the `resource_type`
query parameter set to `droplet`. For example, `/v2/snapshots?resource_type=droplet`.

#### List Volume Snapshots

To retrieve only snapshots based on volumes, include the `resource_type`
query parameter set to `volume`. For example, `/v2/snapshots?resource_type=volume`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.snapshots.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**resource_type:** `typing.Optional[SnapshotsListRequestResourceType]` — Used to filter snapshots by a resource type.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="src/pydo/snapshots/client.py">get</a>(...) -> SnapshotsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve information about a snapshot, send a GET request to
`/v2/snapshots/$SNAPSHOT_ID`.

The response will be a JSON object with a key called `snapshot`. The value of
this will be an snapshot object containing the standard snapshot attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.snapshots.get(
    snapshot_id=6372321,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snapshot_id:** `SnapshotsGetRequestSnapshotId` — Either the ID of an existing snapshot. This will be an integer for a Droplet snapshot or a string for a volume snapshot.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="src/pydo/snapshots/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Both Droplet and volume snapshots are managed through the `/v2/snapshots/`
endpoint. To delete a snapshot, send a DELETE request to
`/v2/snapshots/$SNAPSHOT_ID`.

A status of 204 will be given. This indicates that the request was processed
successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.snapshots.delete(
    snapshot_id=6372321,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snapshot_id:** `SnapshotsDeleteRequestSnapshotId` — Either the ID of an existing snapshot. This will be an integer for a Droplet snapshot or a string for a volume snapshot.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Spaces Keys
<details><summary><code>client.spaces_keys.<a href="src/pydo/spaces_keys/client.py">spaces_key_list</a>(...) -> SpacesKeyListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list Spaces Access Key, send a GET request to `/v2/spaces/keys`. Sort parameter must be used with Sort Direction.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.spaces_keys.spaces_key_list(
    sort="created_at",
    sort_direction="desc",
    name="my-access-key",
    bucket="my-bucket",
    permission="read",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[str]` — The field to sort by.
    
</dd>
</dl>

<dl>
<dd>

**sort_direction:** `typing.Optional[str]` — The direction to sort by. Possible values are `asc` or `desc`.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The access key's name.
    
</dd>
</dl>

<dl>
<dd>

**bucket:** `typing.Optional[str]` — The bucket's name.
    
</dd>
</dl>

<dl>
<dd>

**permission:** `typing.Optional[str]` — The permission of the access key. Possible values are `read`, `readwrite`, `fullaccess`, or an empty string.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spaces_keys.<a href="src/pydo/spaces_keys/client.py">spaces_key_create</a>(...) -> SpacesKeyCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new Spaces Access Key, send a POST request to `/v2/spaces/keys`.
At the moment, you cannot mix a fullaccess permission with scoped permissions.
A fullaccess permission will be prioritized if fullaccess and scoped permissions are both added.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, Grant
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.spaces_keys.spaces_key_create(
    name="read-only-key",
    grants=[
        Grant(
            bucket="my-bucket",
            permission="read",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Key` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spaces_keys.<a href="src/pydo/spaces_keys/client.py">spaces_key_get</a>(...) -> SpacesKeyGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a Spaces Access Key, send a GET request to `/v2/spaces/keys/$ACCESS_KEY`.

A successful request will return the Access Key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.spaces_keys.spaces_key_get(
    access_key="DOACCESSKEYEXAMPLE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**access_key:** `str` — The access key's ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spaces_keys.<a href="src/pydo/spaces_keys/client.py">spaces_key_update</a>(...) -> SpacesKeyUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update Spaces Access Key, send a PUT or PATCH request to `/v2/spaces/keys/$ACCESS_KEY`. At the moment, you cannot convert a
fullaccess key to a scoped key or vice versa. You can only update the name of the key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.spaces_keys.spaces_key_update(
    access_key_="DOACCESSKEYEXAMPLE",
    name="new-key-name",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**access_key:** `str` — The access key's ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `Key` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spaces_keys.<a href="src/pydo/spaces_keys/client.py">spaces_key_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a Spaces Access Key, send a DELETE request to `/v2/spaces/keys/$ACCESS_KEY`.

A successful request will return a `204 No Content` status code.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.spaces_keys.spaces_key_delete(
    access_key="DOACCESSKEYEXAMPLE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**access_key:** `str` — The access key's ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.spaces_keys.<a href="src/pydo/spaces_keys/client.py">spaces_key_patch</a>(...) -> SpacesKeyPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update Spaces Access Key, send a PUT or PATCH request to `/v2/spaces/keys/$ACCESS_KEY`. At the moment, you cannot convert a
fullaccess key to a scoped key or vice versa. You can only update the name of the key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.spaces_keys.spaces_key_patch(
    access_key_="DOACCESSKEYEXAMPLE",
    name="new-key-name",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**access_key:** `str` — The access key's ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `Key` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Tags
<details><summary><code>client.tags.<a href="src/pydo/tags/client.py">list</a>(...) -> TagsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of your tags, you can send a GET request to `/v2/tags`.

This endpoint will only return tagged resources that you are authorized to see
(e.g. Droplets will only be returned if you have `droplet:read`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.tags.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tags.<a href="src/pydo/tags/client.py">create</a>(...) -> TagsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a tag you can send a POST request to `/v2/tags` with a `name` attribute.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.tags.create()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `Tags` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tags.<a href="src/pydo/tags/client.py">get</a>(...) -> TagsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve an individual tag, you can send a `GET` request to
`/v2/tags/$TAG_NAME`.

This endpoint will only return tagged resources that you are authorized to see.
For example, to see tagged Droplets, include the `droplet:read` scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.tags.get(
    tag_id="awesome",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tag_id:** `str` — The name of the tag. Tags may contain letters, numbers, colons, dashes, and underscores. There is a limit of 255 characters per tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tags.<a href="src/pydo/tags/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

A tag can be deleted by sending a `DELETE` request to `/v2/tags/$TAG_NAME`. Deleting a tag also untags all the resources that have previously been tagged by the Tag
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.tags.delete(
    tag_id="awesome",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tag_id:** `str` — The name of the tag. Tags may contain letters, numbers, colons, dashes, and underscores. There is a limit of 255 characters per tag.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tags.<a href="src/pydo/tags/client.py">assign_resources</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resources can be tagged by sending a POST request to
`/v2/tags/$TAG_NAME/resources` with an array of json objects containing
`resource_id` and `resource_type` attributes.

Currently only tagging of Droplets, Databases, Images, Volumes, and Volume
Snapshots is supported. `resource_type` is expected to be the string `droplet`,
`database`, `image`, `volume` or `volume_snapshot`. `resource_id` is expected
to be the ID of the resource as a string.

In order to tag a resource, you must have both `tag:create` and `<resource type>:update` scopes. For example, 
to tag a Droplet, you must have `tag:create` and `droplet:update`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, TagsResourceResourcesItem
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.tags.assign_resources(
    tag_id="awesome",
    resources=[
        TagsResourceResourcesItem(
            resource_id="9569411",
            resource_type="droplet",
        ),
        TagsResourceResourcesItem(
            resource_id="7555620",
            resource_type="image",
        ),
        TagsResourceResourcesItem(
            resource_id="3d80cb72-342b-4aaa-b92e-4e4abb24a933",
            resource_type="volume",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tag_id:** `str` — The name of the tag. Tags may contain letters, numbers, colons, dashes, and underscores. There is a limit of 255 characters per tag.
    
</dd>
</dl>

<dl>
<dd>

**request:** `TagsResource` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.tags.<a href="src/pydo/tags/client.py">unassign_resources</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resources can be untagged by sending a DELETE request to
`/v2/tags/$TAG_NAME/resources` with an array of json objects containing
`resource_id` and `resource_type` attributes.

Currently only untagging of Droplets, Databases, Images, Volumes, and Volume
Snapshots is supported. `resource_type` is expected to be the string `droplet`,
`database`, `image`, `volume` or `volume_snapshot`. `resource_id` is expected
to be the ID of the resource as a string.

In order to untag a resource, you must have both `tag:delete` and `<resource type>:update` scopes. For example, 
to untag a Droplet, you must have `tag:delete` and `droplet:update`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, TagsResourceResourcesItem
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.tags.unassign_resources(
    tag_id="awesome",
    resources=[
        TagsResourceResourcesItem(
            resource_id="9569411",
            resource_type="droplet",
        ),
        TagsResourceResourcesItem(
            resource_id="7555620",
            resource_type="image",
        ),
        TagsResourceResourcesItem(
            resource_id="3d80cb72-342b-4aaa-b92e-4e4abb24a933",
            resource_type="volume",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tag_id:** `str` — The name of the tag. Tags may contain letters, numbers, colons, dashes, and underscores. There is a limit of 255 characters per tag.
    
</dd>
</dl>

<dl>
<dd>

**request:** `TagsResource` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Block Storage
<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volumes_list</a>(...) -> VolumesListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the block storage volumes available on your account, send a GET request to `/v2/volumes`.
## Filtering Results
### By Region
The `region` may be provided as query parameter in order to restrict results to volumes available in a specific region. For example: `/v2/volumes?region=nyc1`
### By Name
It is also possible to list volumes on your account that match a specified name. To do so, send a GET request with the volume's name as a query parameter to `/v2/volumes?name=$VOLUME_NAME`.
**Note:** You can only create one volume per region with the same name.
### By Name and Region
It is also possible to retrieve information about a block storage volume by name. To do so, send a GET request with the volume's name and the region slug for the region it is located in as query parameters to `/v2/volumes?name=$VOLUME_NAME&region=nyc1`.


</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volumes_list(
    name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` — The block storage volume's name.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[RegionSlug]` — The slug identifier for the region where the resource is available.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volumes_create</a>(...) -> VolumesCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new volume, send a POST request to `/v2/volumes`. Optionally, a `filesystem_type` attribute may be provided in order to automatically format the volume's filesystem. Pre-formatted volumes are automatically mounted when attached to Ubuntu, Debian, Fedora, Fedora Atomic, and CentOS Droplets created on or after April 26, 2018. Attaching pre-formatted volumes to Droplets without support for auto-mounting is not recommended.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, VolumesExt4
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volumes_create(
    request=VolumesExt4(
        name="ext4-example",
        description="Block store for examples",
        size_gigabytes=10,
        filesystem_type="ext4",
        region="nyc1",
        filesystem_label="ext4_volume_01",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `VolumesCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volumes_delete_by_name</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Block storage volumes may also be deleted by name by sending a DELETE request with the volume's **name** and the **region slug** for the region it is located in as query parameters to `/v2/volumes?name=$VOLUME_NAME&region=nyc1`.
No response body will be sent back, but the response code will indicate success. Specifically, the response code will be a 204, which means that the action was successful with no returned body data.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volumes_delete_by_name(
    name="example",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` — The block storage volume's name.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[RegionSlug]` — The slug identifier for the region where the resource is available.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volume_snapshots_get_by_id</a>(...) -> VolumeSnapshotsGetByIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the details of a snapshot that has been created from a volume, send a GET request to `/v2/volumes/snapshots/$VOLUME_SNAPSHOT_ID`.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volume_snapshots_get_by_id(
    snapshot_id="fbe805e8-866b-11e6-96bf-000f53315a41",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snapshot_id:** `str` — The unique identifier for the snapshot.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volume_snapshots_delete_by_id</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a volume snapshot, send a DELETE request to
`/v2/volumes/snapshots/$VOLUME_SNAPSHOT_ID`.

A status of 204 will be given. This indicates that the request was processed
successfully, but that no response body is needed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volume_snapshots_delete_by_id(
    snapshot_id="fbe805e8-866b-11e6-96bf-000f53315a41",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**snapshot_id:** `str` — The unique identifier for the snapshot.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volumes_get</a>(...) -> VolumesGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about a block storage volume, send a GET request to `/v2/volumes/$VOLUME_ID`.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volumes_get(
    volume_id="7724db7c-e098-11e5-b522-000f53304e51",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**volume_id:** `str` — The ID of the block storage volume.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volumes_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a block storage volume, destroying all data and removing it from your account, send a DELETE request to `/v2/volumes/$VOLUME_ID`.
No response body will be sent back, but the response code will indicate success. Specifically, the response code will be a 204, which means that the action was successful with no returned body data.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volumes_delete(
    volume_id="7724db7c-e098-11e5-b522-000f53304e51",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**volume_id:** `str` — The ID of the block storage volume.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volume_snapshots_list</a>(...) -> VolumeSnapshotsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the snapshots that have been created from a volume, send a GET request to `/v2/volumes/$VOLUME_ID/snapshots`.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volume_snapshots_list(
    volume_id="7724db7c-e098-11e5-b522-000f53304e51",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**volume_id:** `str` — The ID of the block storage volume.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage.<a href="src/pydo/block_storage/client.py">volume_snapshots_create</a>(...) -> VolumeSnapshotsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a snapshot from a volume, sent a POST request to `/v2/volumes/$VOLUME_ID/snapshots`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage.volume_snapshots_create(
    volume_id="7724db7c-e098-11e5-b522-000f53304e51",
    name="big-data-snapshot1475261774",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**volume_id:** `str` — The ID of the block storage volume.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — A human-readable name for the volume snapshot.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[TagsArray]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Block Storage Actions
<details><summary><code>client.block_storage_actions.<a href="src/pydo/block_storage_actions/client.py">volume_actions_post</a>(...) -> VolumeActionsPostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To initiate an action on a block storage volume by Name, send a POST request to
`~/v2/volumes/actions`. The body should contain the appropriate
attributes for the respective action.

## Attach a Block Storage Volume to a Droplet

| Attribute   | Details                                                             |
| ----------- | ------------------------------------------------------------------- |
| type        | This must be `attach`                                               |
| volume_name | The name of the block storage volume                                |
| droplet_id  | Set to the Droplet's ID                                             |
| region      | Set to the slug representing the region where the volume is located |

Each volume may only be attached to a single Droplet. However, up to fifteen
volumes may be attached to a Droplet at a time. Pre-formatted volumes will be
automatically mounted to Ubuntu, Debian, Fedora, Fedora Atomic, and CentOS
Droplets created on or after April 26, 2018 when attached. On older Droplets,
[additional configuration](https://docs.digitalocean.com/products/volumes/how-to/mount/)
is required.

## Remove a Block Storage Volume from a Droplet

| Attribute   | Details                                                             |
| ----------- | ------------------------------------------------------------------- |
| type        | This must be `detach`                                               |
| volume_name | The name of the block storage volume                                |
| droplet_id  | Set to the Droplet's ID                                             |
| region      | Set to the slug representing the region where the volume is located |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, VolumeActionPostAttach
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage_actions.volume_actions_post(
    request=VolumeActionPostAttach(
        type="attach",
        region="nyc1",
        droplet_id=11612190,
        tags=[
            "aninterestingtag"
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `VolumeActionsPostRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage_actions.<a href="src/pydo/block_storage_actions/client.py">volume_actions_list</a>(...) -> VolumeActionsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve all actions that have been executed on a volume, send a GET request to `/v2/volumes/$VOLUME_ID/actions`.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage_actions.volume_actions_list(
    volume_id="7724db7c-e098-11e5-b522-000f53304e51",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**volume_id:** `str` — The ID of the block storage volume.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage_actions.<a href="src/pydo/block_storage_actions/client.py">volume_actions_post_by_id</a>(...) -> VolumeActionsPostByIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To initiate an action on a block storage volume by Id, send a POST request to
`~/v2/volumes/$VOLUME_ID/actions`. The body should contain the appropriate
attributes for the respective action.

## Attach a Block Storage Volume to a Droplet

| Attribute  | Details                                                             |
| ---------- | ------------------------------------------------------------------- |
| type       | This must be `attach`                                               |
| droplet_id | Set to the Droplet's ID                                             |
| region     | Set to the slug representing the region where the volume is located |

Each volume may only be attached to a single Droplet. However, up to fifteen
volumes may be attached to a Droplet at a time. Pre-formatted volumes will be
automatically mounted to Ubuntu, Debian, Fedora, Fedora Atomic, and CentOS
Droplets created on or after April 26, 2018 when attached. On older Droplets,
[additional configuration](https://docs.digitalocean.com/products/volumes/how-to/mount/)
is required.

## Remove a Block Storage Volume from a Droplet

| Attribute  | Details                                                             |
| ---------- | ------------------------------------------------------------------- |
| type       | This must be `detach`                                               |
| droplet_id | Set to the Droplet's ID                                             |
| region     | Set to the slug representing the region where the volume is located |

## Resize a Volume

| Attribute      | Details                                                             |
| -------------- | ------------------------------------------------------------------- |
| type           | This must be `resize`                                               |
| size_gigabytes | The new size of the block storage volume in GiB (1024^3)            |
| region         | Set to the slug representing the region where the volume is located |

Volumes may only be resized upwards. The maximum size for a volume is 16TiB.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, VolumeActionPostAttach
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage_actions.volume_actions_post_by_id(
    volume_id="7724db7c-e098-11e5-b522-000f53304e51",
    request=VolumeActionPostAttach(
        type="attach",
        region="nyc1",
        droplet_id=11612190,
        tags=[
            "aninterestingtag"
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**volume_id:** `str` — The ID of the block storage volume.
    
</dd>
</dl>

<dl>
<dd>

**request:** `VolumeActionsPostByIdRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.block_storage_actions.<a href="src/pydo/block_storage_actions/client.py">volume_actions_get</a>(...) -> VolumeActionsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve the status of a volume action, send a GET request to `/v2/volumes/$VOLUME_ID/actions/$ACTION_ID`.

</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.block_storage_actions.volume_actions_get(
    volume_id="7724db7c-e098-11e5-b522-000f53304e51",
    action_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**volume_id:** `str` — The ID of the block storage volume.
    
</dd>
</dl>

<dl>
<dd>

**action_id:** `int` — A unique numeric ID that can be used to identify and reference an action.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## VPCs
<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">list</a>(...) -> VpcsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the VPCs on your account, send a GET request to `/v2/vpcs`.
Each entry includes the VPC's name, region, IP range, and whether it's the default for that region. Use `per_page` and `page` to paginate; `meta.total` carries the full count.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">create</a>(...) -> VpcsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a VPC, send a POST request to `/v2/vpcs` specifying the attributes
in the table below in the JSON body.

**Note:** If you do not currently have a VPC network in a specific datacenter
region, the first one that you create will be set as the default for that
region. The default VPC for a region cannot be changed or deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.create()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the VPC. Must be unique and may only contain alphanumeric characters, dashes, and periods.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A free-form text field for describing the VPC's purpose. It may be a maximum of 255 characters.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — The slug identifier for the region where the VPC will be created.
    
</dd>
</dl>

<dl>
<dd>

**ip_range:** `typing.Optional[str]` — The range of IP addresses in the VPC in CIDR notation. Network ranges cannot overlap with other networks in the same account and must be in range of private addresses as defined in RFC1918. It may not be smaller than `/28` nor larger than `/16`. If no IP range is specified, a `/20` network range is generated that won't conflict with other VPC networks in your account.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">get</a>(...) -> VpcsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing VPC, send a GET request to `/v2/vpcs/$VPC_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.get(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">update</a>(...) -> VpcsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update information about a VPC, send a PUT request to `/v2/vpcs/$VPC_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.update(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the VPC. Must be unique and may only contain alphanumeric characters, dashes, and periods.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A free-form text field for describing the VPC's purpose. It may be a maximum of 255 characters.
    
</dd>
</dl>

<dl>
<dd>

**default:** `typing.Optional[bool]` — A boolean value indicating whether or not the VPC is the default network for the region. All applicable resources are placed into the default VPC network unless otherwise specified during their creation. The `default` field cannot be unset from `true`. If you want to set a new default VPC network, update the `default` field of another VPC network in the same region. The previous network's `default` field will be set to `false` when a new default VPC has been defined.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a VPC, send a DELETE request to `/v2/vpcs/$VPC_ID`. A 204 status
code with no body will be returned in response to a successful request.

The default VPC for a region can not be deleted. Additionally, a VPC can only
be deleted if it does not contain any member resources. Attempting to delete
a region's default VPC or a VPC that still has members will result in a
403 Forbidden error response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.delete(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">patch</a>(...) -> VpcsPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a subset of information about a VPC, send a PATCH request to
`/v2/vpcs/$VPC_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.patch(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the VPC. Must be unique and may only contain alphanumeric characters, dashes, and periods.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A free-form text field for describing the VPC's purpose. It may be a maximum of 255 characters.
    
</dd>
</dl>

<dl>
<dd>

**default:** `typing.Optional[bool]` — A boolean value indicating whether or not the VPC is the default network for the region. All applicable resources are placed into the default VPC network unless otherwise specified during their creation. The `default` field cannot be unset from `true`. If you want to set a new default VPC network, update the `default` field of another VPC network in the same region. The previous network's `default` field will be set to `false` when a new default VPC has been defined.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">list_members</a>(...) -> VpcsListMembersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the resources that are members of a VPC, send a GET request to
`/v2/vpcs/$VPC_ID/members`.

To only list resources of a specific type that are members of the VPC,
included a `resource_type` query parameter. For example, to only list Droplets
in the VPC, send a GET request to `/v2/vpcs/$VPC_ID/members?resource_type=droplet`.

Only resources that you are authorized to see will be returned (e.g. to see Droplets,
you must have `droplet:read`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.list_members(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    resource_type="droplet",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**resource_type:** `typing.Optional[str]` — Used to filter VPC members by a resource type.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">list_peerings</a>(...) -> VpcsListPeeringsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of a VPC's peerings, send a GET request to
`/v2/vpcs/$VPC_ID/peerings`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.list_peerings(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">create_peerings</a>(...) -> VpcsCreatePeeringsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new VPC peering for a given VPC, send a POST request to
`/v2/vpcs/$VPC_ID/peerings`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.create_peerings(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    name="nyc1-blr1-peering",
    vpcs_create_peerings_request_vpc_id="c140286f-e6ce-4131-8b7b-df4590ce8d6a",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the VPC peering. Must be unique and may only contain alphanumeric characters, dashes, and periods.
    
</dd>
</dl>

<dl>
<dd>

**vpcs_create_peerings_request_vpc_id:** `str` — The ID of the VPC to peer with.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpcs.<a href="src/pydo/vpcs/client.py">patch_peerings</a>(...) -> VpcsPatchPeeringsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the name of a VPC peering in a particular VPC, send a PATCH request 
to `/v2/vpcs/$VPC_ID/peerings/$VPC_PEERING_ID` with the new `name` in the 
request body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpcs.patch_peerings(
    vpc_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    vpc_peering_id="5a4981aa-9653-4bd1-bef5-d6bff52042e4",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_id:** `str` — A unique identifier for a VPC.
    
</dd>
</dl>

<dl>
<dd>

**vpc_peering_id:** `str` — A unique identifier for a VPC peering.
    
</dd>
</dl>

<dl>
<dd>

**request:** `VpcPeeringUpdatable` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## VPC Peerings
<details><summary><code>client.vpc_peerings.<a href="src/pydo/vpc_peerings/client.py">vpc_peerings_list</a>(...) -> VpcPeeringsListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the VPC peerings on your account, send a GET request to `/v2/vpc_peerings`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_peerings.vpc_peerings_list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[RegionSlug]` — The slug identifier for the region where the resource is available.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_peerings.<a href="src/pydo/vpc_peerings/client.py">vpc_peerings_create</a>(...) -> VpcPeeringsCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new VPC Peering, send a POST request to `/v2/vpc_peerings` 
specifying a name and a list of two VPC IDs to peer. The response code, 202 
Accepted, does not indicate the success or failure of the operation, just 
that the request has been accepted for processing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_peerings.vpc_peerings_create()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the VPC peering. Must be unique within the team and may only contain alphanumeric characters and dashes.
    
</dd>
</dl>

<dl>
<dd>

**vpc_ids:** `typing.Optional[typing.List[str]]` — An array of the two peered VPCs IDs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_peerings.<a href="src/pydo/vpc_peerings/client.py">vpc_peerings_get</a>(...) -> VpcPeeringsGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing VPC Peering, send a GET request to `/v2/vpc_peerings/$VPC_PEERING_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_peerings.vpc_peerings_get(
    vpc_peering_id="5a4981aa-9653-4bd1-bef5-d6bff52042e4",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_peering_id:** `str` — A unique identifier for a VPC peering.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_peerings.<a href="src/pydo/vpc_peerings/client.py">vpc_peerings_delete</a>(...) -> VpcPeeringsDeleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a VPC peering, send a DELETE request to `/v2/vpc_peerings/$VPC_PEERING_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_peerings.vpc_peerings_delete(
    vpc_peering_id="5a4981aa-9653-4bd1-bef5-d6bff52042e4",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_peering_id:** `str` — A unique identifier for a VPC peering.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_peerings.<a href="src/pydo/vpc_peerings/client.py">vpc_peerings_patch</a>(...) -> VpcPeeringsPatchResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the name of a VPC peering, send a PATCH request to `/v2/vpc_peerings/$VPC_PEERING_ID` with the new `name` in the request body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_peerings.vpc_peerings_patch(
    vpc_peering_id="5a4981aa-9653-4bd1-bef5-d6bff52042e4",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vpc_peering_id:** `str` — A unique identifier for a VPC peering.
    
</dd>
</dl>

<dl>
<dd>

**request:** `VpcPeeringUpdatable` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## VPC NAT Gateways
<details><summary><code>client.vpc_nat_gateways.<a href="src/pydo/vpc_nat_gateways/client.py">vpcnatgateways_list</a>(...) -> VpcnatgatewaysListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all VPC NAT gateways in your team, send a GET request to `/v2/vpc_nat_gateways`.
The response body will be a JSON object with a key of `vpc_nat_gateways` containing an array of VPC NAT gateway objects.
These each contain the standard VPC NAT gateway attributes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_nat_gateways.vpcnatgateways_list(
    name="my-vpc-nat-gateway",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**state:** `typing.Optional[VpcnatgatewaysListRequestState]` — The current state of the VPC NAT gateway.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[VpcnatgatewaysListRequestRegion]` — The region where the VPC NAT gateway is located.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[VpcnatgatewaysListRequestType]` — The type of the VPC NAT gateway.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the VPC NAT gateway.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_nat_gateways.<a href="src/pydo/vpc_nat_gateways/client.py">vpcnatgateways_create</a>(...) -> VpcnatgatewaysCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new VPC NAT gateway, send a POST request to `/v2/vpc_nat_gateways` setting the required attributes.

The response body will contain a JSON object with a key called `vpc_nat_gateway` containing the standard attributes for the new VPC NAT gateway.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, VpcNatGatewayCreateVpcsItem
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_nat_gateways.vpcnatgateways_create(
    name="test-vpc-nat-gateways",
    type="PUBLIC",
    region="tor1",
    size=1,
    vpcs=[
        VpcNatGatewayCreateVpcsItem(
            vpc_uuid="0eb1752f-807b-4562-a077-8018e13ab1fb",
            default_gateway=True,
        )
    ],
    udp_timeout_seconds=30,
    icmp_timeout_seconds=30,
    tcp_timeout_seconds=30,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `VpcNatGatewayCreate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_nat_gateways.<a href="src/pydo/vpc_nat_gateways/client.py">vpcnatgateways_get</a>(...) -> VpcnatgatewaysGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an individual VPC NAT gateway, send a GET request to
`/v2/vpc_nat_gateways/$VPC_NAT_GATEWAY_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_nat_gateways.vpcnatgateways_get(
    id="70e1b58d-cdec-4e95-b3ee-2d4d95feff51",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The unique identifier of the VPC NAT gateway.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_nat_gateways.<a href="src/pydo/vpc_nat_gateways/client.py">vpcnatgateways_update</a>(...) -> VpcnatgatewaysUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the configuration of an existing VPC NAT Gateway, send a PUT request to
`/v2/vpc_nat_gateways/$VPC_NAT_GATEWAY_ID`. The request must contain a full representation
of the VPC NAT Gateway including existing attributes. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, VpcNatGatewayUpdateVpcsItem
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_nat_gateways.vpcnatgateways_update(
    id="70e1b58d-cdec-4e95-b3ee-2d4d95feff51",
    name="test-vpc-nat-gateways-updated",
    size=2,
    vpcs=[
        VpcNatGatewayUpdateVpcsItem(
            vpc_uuid="0eb1752f-807b-4562-a077-8018e13ab1fb",
            default_gateway=False,
        )
    ],
    udp_timeout_seconds=60,
    icmp_timeout_seconds=60,
    tcp_timeout_seconds=60,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The unique identifier of the VPC NAT gateway.
    
</dd>
</dl>

<dl>
<dd>

**request:** `VpcNatGatewayUpdate` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.vpc_nat_gateways.<a href="src/pydo/vpc_nat_gateways/client.py">vpcnatgateways_delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To destroy a VPC NAT Gateway, send a DELETE request to the `/v2/vpc_nat_gateways/$VPC_NAT_GATEWAY_ID` endpoint.

A successful response will include a 202 response code and no content. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.vpc_nat_gateways.vpcnatgateways_delete(
    id="70e1b58d-cdec-4e95-b3ee-2d4d95feff51",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The unique identifier of the VPC NAT gateway.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Uptime
<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">list_checks</a>(...) -> UptimeListChecksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the Uptime checks on your account, send a GET request to `/v2/uptime/checks`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.list_checks()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">create_check</a>(...) -> UptimeCreateCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an Uptime check, send a POST request to `/v2/uptime/checks` specifying the attributes
in the table below in the JSON body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.create_check()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CheckUpdatable` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">get_check</a>(...) -> UptimeGetCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing check, send a GET request to `/v2/uptime/checks/$CHECK_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.get_check(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">update_check</a>(...) -> UptimeUpdateCheckResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the settings of an Uptime check, send a PUT request to `/v2/uptime/checks/$CHECK_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.update_check(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CheckUpdatable` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">delete_check</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an Uptime check, send a DELETE request to `/v2/uptime/checks/$CHECK_ID`. A 204 status
code with no body will be returned in response to a successful request.


Deleting a check will also delete alerts associated with the check.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.delete_check(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">get_checkstate</a>(...) -> UptimeGetCheckStateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing check's state, send a GET request to `/v2/uptime/checks/$CHECK_ID/state`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.get_checkstate(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">list_alerts</a>(...) -> UptimeListAlertsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all of the alerts for an Uptime check, send a GET request to `/v2/uptime/checks/$CHECK_ID/alerts`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.list_alerts(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items returned per page
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Which 'page' of paginated results to return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">create_alert</a>(...) -> UptimeCreateAlertResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an Uptime alert, send a POST request to `/v2/uptime/checks/$CHECK_ID/alerts` specifying the attributes
in the table below in the JSON body.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.create_alert(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**request:** `Alert` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">get_alert</a>(...) -> UptimeGetAlertResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To show information about an existing alert, send a GET request to `/v2/uptime/checks/$CHECK_ID/alerts/$ALERT_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.get_alert(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    alert_id="17f0f0ae-b7e5-4ef6-86e3-aa569db58284",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**alert_id:** `str` — A unique identifier for an alert.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">update_alert</a>(...) -> UptimeUpdateAlertResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the settings of an Uptime alert, send a PUT request to `/v2/uptime/checks/$CHECK_ID/alerts/$ALERT_ID`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.update_alert(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    alert_id="17f0f0ae-b7e5-4ef6-86e3-aa569db58284",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**alert_id:** `str` — A unique identifier for an alert.
    
</dd>
</dl>

<dl>
<dd>

**request:** `AlertUpdatable` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uptime.<a href="src/pydo/uptime/client.py">delete_alert</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an Uptime alert, send a DELETE request to `/v2/uptime/checks/$CHECK_ID/alerts/$ALERT_ID`. A 204 status
code with no body will be returned in response to a successful request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.uptime.delete_alert(
    check_id="4de7ac8b-495b-4884-9a69-1050c6793cd6",
    alert_id="17f0f0ae-b7e5-4ef6-86e3-aa569db58284",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**check_id:** `str` — A unique identifier for a check.
    
</dd>
</dl>

<dl>
<dd>

**alert_id:** `str` — A unique identifier for an alert.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## GradientAI Platform
<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_agents</a>(...) -> ApiListAgentsOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all agents, send a GET request to `/v2/gen-ai/agents`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_agents()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**only_deployed:** `typing.Optional[bool]` — Only list agents that are deployed.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_agent</a>(...) -> ApiCreateAgentOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new agent, send a POST request to `/v2/gen-ai/agents`. The response body contains a JSON object with the newly created agent object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_agent()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**anthropic_key_uuid:** `typing.Optional[str]` — Optional Anthropic API key ID to use with Anthropic models
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A text description of the agent, not used in inference
    
</dd>
</dl>

<dl>
<dd>

**instruction:** `typing.Optional[str]` — Agent instruction. Instructions help your agent to perform its job effectively. See [Write Effective Agent Instructions](https://docs.digitalocean.com/products/genai-platform/concepts/best-practices/#agent-instructions) for best practices.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_uuid:** `typing.Optional[typing.List[str]]` — Ids of the knowledge base(s) to attach to the agent
    
</dd>
</dl>

<dl>
<dd>

**mcp_servers:** `typing.Optional[typing.List[ApiMcpServer]]` — MCP (Model Context Protocol) servers to attach to the agent
    
</dd>
</dl>

<dl>
<dd>

**model_provider_key_uuid:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**model_router_uuid:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**model_uuid:** `typing.Optional[str]` — Identifier for the foundation model.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Agent name
    
</dd>
</dl>

<dl>
<dd>

**open_ai_key_uuid:** `typing.Optional[str]` — Optional OpenAI API key ID to use with OpenAI models
    
</dd>
</dl>

<dl>
<dd>

**project_id:** `typing.Optional[str]` — The id of the DigitalOcean project this agent will belong to
    
</dd>
</dl>

<dl>
<dd>

**reasoning_effort:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — The DigitalOcean region to deploy your agent in
    
</dd>
</dl>

<dl>
<dd>

**router_preset_slug:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — Agent tag to organize related resources
    
</dd>
</dl>

<dl>
<dd>

**thinking_token_budget:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**workspace_uuid:** `typing.Optional[str]` — Identifier for the workspace
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_agent_api_keys</a>(...) -> ApiListAgentApiKeysOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all agent API keys, send a GET request to `/v2/gen-ai/agents/{agent_uuid}/api_keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_agent_api_keys(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_agent_api_key</a>(...) -> ApiCreateAgentApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an agent API key, send a POST request to `/v2/gen-ai/agents/{agent_uuid}/api_keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_agent_api_key(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**api_create_agent_api_key_input_public_agent_uuid:** `typing.Optional[str]` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — A human friendly name to identify the key
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_agent_api_key</a>(...) -> ApiUpdateAgentApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an agent API key, send a PUT request to `/v2/gen-ai/agents/{agent_uuid}/api_keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_agent_api_key(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**api_update_agent_api_key_input_public_agent_uuid:** `typing.Optional[str]` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**api_update_agent_api_key_input_public_api_key_uuid:** `typing.Optional[str]` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_agent_api_key</a>(...) -> ApiDeleteAgentApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an API key for an agent, send a DELETE request to `/v2/gen-ai/agents/{agent_uuid}/api_keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_agent_api_key(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — A unique identifier for your agent.
    
</dd>
</dl>

<dl>
<dd>

**api_key_uuid:** `str` — API key for an agent.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_regenerate_agent_api_key</a>(...) -> ApiRegenerateAgentApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To regenerate an agent API key, send a PUT request to `/v2/gen-ai/agents/{agent_uuid}/api_keys/{api_key_uuid}/regenerate`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_regenerate_agent_api_key(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_attach_agent_function</a>(...) -> ApiLinkAgentFunctionOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a function route for an agent, send a POST request to `/v2/gen-ai/agents/{agent_uuid}/functions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_attach_agent_function(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**api_link_agent_function_input_public_agent_uuid:** `typing.Optional[str]` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Function description
    
</dd>
</dl>

<dl>
<dd>

**faas_name:** `typing.Optional[str]` — The name of the function in the DigitalOcean functions platform
    
</dd>
</dl>

<dl>
<dd>

**faas_namespace:** `typing.Optional[str]` — The namespace of the function in the DigitalOcean functions platform
    
</dd>
</dl>

<dl>
<dd>

**function_name:** `typing.Optional[str]` — Function name
    
</dd>
</dl>

<dl>
<dd>

**input_schema:** `typing.Optional[typing.Dict[str, typing.Any]]` — Describe the input schema for the function so the agent may call it
    
</dd>
</dl>

<dl>
<dd>

**output_schema:** `typing.Optional[typing.Dict[str, typing.Any]]` — Describe the output schema for the function so the agent handle its response
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_agent_function</a>(...) -> ApiUpdateAgentFunctionOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update the function route, send a PUT request to `/v2/gen-ai/agents/{agent_uuid}/functions/{function_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_agent_function(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    function_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**function_uuid:** `str` — Function id
    
</dd>
</dl>

<dl>
<dd>

**api_update_agent_function_input_public_agent_uuid:** `typing.Optional[str]` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Funciton description
    
</dd>
</dl>

<dl>
<dd>

**faas_name:** `typing.Optional[str]` — The name of the function in the DigitalOcean functions platform
    
</dd>
</dl>

<dl>
<dd>

**faas_namespace:** `typing.Optional[str]` — The namespace of the function in the DigitalOcean functions platform
    
</dd>
</dl>

<dl>
<dd>

**function_name:** `typing.Optional[str]` — Function name
    
</dd>
</dl>

<dl>
<dd>

**api_update_agent_function_input_public_function_uuid:** `typing.Optional[str]` — Function id
    
</dd>
</dl>

<dl>
<dd>

**input_schema:** `typing.Optional[typing.Dict[str, typing.Any]]` — Describe the input schema for the function so the agent may call it
    
</dd>
</dl>

<dl>
<dd>

**output_schema:** `typing.Optional[typing.Dict[str, typing.Any]]` — Describe the output schema for the function so the agent handle its response
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_detach_agent_function</a>(...) -> ApiUnlinkAgentFunctionOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a function route from an agent, send a DELETE request to `/v2/gen-ai/agents/{agent_uuid}/functions/{function_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_detach_agent_function(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    function_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — The id of the agent the function route belongs to.
    
</dd>
</dl>

<dl>
<dd>

**function_uuid:** `str` — The function route to be destroyed. This does not destroy the function itself.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_attach_agent_guardrails</a>(...) -> ApiLinkAgentGuardrailOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To attach guardrails to an agent, send a POST request to `/v2/gen-ai/agents/{agent_uuid}/guardrails`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_attach_agent_guardrails(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — The UUID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**api_link_agent_guardrails_input_public_agent_uuid:** `typing.Optional[str]` — The UUID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**guardrails:** `typing.Optional[typing.List[ApiAgentGuardrailInput]]` — The list of guardrails to attach.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_detach_agent_guardrail</a>(...) -> ApiUnlinkAgentGuardrailOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To detach a guardrail from an agent, send a DELETE request to `/v2/gen-ai/agents/{agent_uuid}/guardrails/{guardrail_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_detach_agent_guardrail(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    guardrail_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — The UUID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**guardrail_uuid:** `str` — The UUID of the guardrail to detach.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_attach_knowledge_bases</a>(...) -> ApiLinkKnowledgeBaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To attach knowledge bases to an agent, send a POST request to `/v2/gen-ai/agents/{agent_uuid}/knowledge_bases`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_attach_knowledge_bases(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — A unique identifier for an agent.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_attach_knowledge_base</a>(...) -> ApiLinkKnowledgeBaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To attach a knowledge base to an agent, send a POST request to `/v2/gen-ai/agents/{agent_uuid}/knowledge_bases/{knowledge_base_uuid}`
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_attach_knowledge_base(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    knowledge_base_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — A unique identifier for an agent.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_uuid:** `str` — A unique identifier for a knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_detach_knowledge_base</a>(...) -> ApiUnlinkKnowledgeBaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To detach a knowledge base from an agent, send a DELETE request to `/v2/gen-ai/agents/{agent_uuid}/knowledge_bases/{knowledge_base_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_detach_knowledge_base(
    agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    knowledge_base_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_uuid:** `str` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_attach_agent</a>(...) -> ApiLinkAgentOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add an agent route to an agent, send a POST request to `/v2/gen-ai/agents/{parent_agent_uuid}/child_agents/{child_agent_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_attach_agent(
    parent_agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    child_agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**parent_agent_uuid:** `str` — A unique identifier for the parent agent.
    
</dd>
</dl>

<dl>
<dd>

**child_agent_uuid:** `str` — Routed agent id
    
</dd>
</dl>

<dl>
<dd>

**api_link_agent_input_public_child_agent_uuid:** `typing.Optional[str]` — Routed agent id
    
</dd>
</dl>

<dl>
<dd>

**if_case:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**api_link_agent_input_public_parent_agent_uuid:** `typing.Optional[str]` — A unique identifier for the parent agent.
    
</dd>
</dl>

<dl>
<dd>

**route_name:** `typing.Optional[str]` — Name of route
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_attached_agent</a>(...) -> ApiUpdateLinkedAgentOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an agent route for an agent, send a PUT request to `/v2/gen-ai/agents/{parent_agent_uuid}/child_agents/{child_agent_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_attached_agent(
    parent_agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    child_agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**parent_agent_uuid:** `str` — A unique identifier for the parent agent.
    
</dd>
</dl>

<dl>
<dd>

**child_agent_uuid:** `str` — Routed agent id
    
</dd>
</dl>

<dl>
<dd>

**api_update_linked_agent_input_public_child_agent_uuid:** `typing.Optional[str]` — Routed agent id
    
</dd>
</dl>

<dl>
<dd>

**if_case:** `typing.Optional[str]` — Describes the case in which the child agent should be used
    
</dd>
</dl>

<dl>
<dd>

**api_update_linked_agent_input_public_parent_agent_uuid:** `typing.Optional[str]` — A unique identifier for the parent agent.
    
</dd>
</dl>

<dl>
<dd>

**route_name:** `typing.Optional[str]` — Route name
    
</dd>
</dl>

<dl>
<dd>

**uuid:** `typing.Optional[str]` — Unique id of linkage
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_detach_agent</a>(...) -> ApiUnlinkAgentOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an agent route from a parent agent, send a DELETE request to `/v2/gen-ai/agents/{parent_agent_uuid}/child_agents/{child_agent_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_detach_agent(
    parent_agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    child_agent_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**parent_agent_uuid:** `str` — Pagent agent id
    
</dd>
</dl>

<dl>
<dd>

**child_agent_uuid:** `str` — Routed agent id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_agent</a>(...) -> ApiGetAgentOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve details of an agent, GET request to `/v2/gen-ai/agents/{uuid}`. The response body is a JSON object containing the agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_agent(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Unique agent id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_agent</a>(...) -> ApiUpdateAgentOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an agent, send a PUT request to `/v2/gen-ai/agents/{uuid}`. The response body is a JSON object containing the agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_agent(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Unique agent id
    
</dd>
</dl>

<dl>
<dd>

**agent_log_insights_enabled:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**allowed_domains:** `typing.Optional[typing.List[str]]` — Optional list of allowed domains for the chatbot - Must use fully qualified domain name (FQDN) such as https://example.com
    
</dd>
</dl>

<dl>
<dd>

**anthropic_key_uuid:** `typing.Optional[str]` — Optional anthropic key uuid for use with anthropic models
    
</dd>
</dl>

<dl>
<dd>

**clear_mcp_servers:** `typing.Optional[bool]` — When true, removes all MCP servers from the agent. Use this instead of sending an empty mcp_servers array.
    
</dd>
</dl>

<dl>
<dd>

**conversation_logs_enabled:** `typing.Optional[bool]` — Optional update of conversation logs enabled
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Agent description
    
</dd>
</dl>

<dl>
<dd>

**instruction:** `typing.Optional[str]` — Agent instruction. Instructions help your agent to perform its job effectively. See [Write Effective Agent Instructions](https://docs.digitalocean.com/products/genai-platform/concepts/best-practices/#agent-instructions) for best practices.
    
</dd>
</dl>

<dl>
<dd>

**k:** `typing.Optional[int]` — How many results should be considered from an attached knowledge base
    
</dd>
</dl>

<dl>
<dd>

**max_tokens:** `typing.Optional[int]` — Specifies the maximum number of tokens the model can process in a single input or output, set as a number between 1 and 512. This determines the length of each response.
    
</dd>
</dl>

<dl>
<dd>

**mcp_servers:** `typing.Optional[typing.List[ApiMcpServer]]` — MCP (Model Context Protocol) servers to attach to the agent
    
</dd>
</dl>

<dl>
<dd>

**model_provider_key_uuid:** `typing.Optional[str]` — Optional Model Provider uuid for use with provider models
    
</dd>
</dl>

<dl>
<dd>

**model_router_uuid:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**model_uuid:** `typing.Optional[str]` — Identifier for the foundation model.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Agent name
    
</dd>
</dl>

<dl>
<dd>

**open_ai_key_uuid:** `typing.Optional[str]` — Optional OpenAI key uuid for use with OpenAI models
    
</dd>
</dl>

<dl>
<dd>

**project_id:** `typing.Optional[str]` — The id of the DigitalOcean project this agent will belong to
    
</dd>
</dl>

<dl>
<dd>

**provide_citations:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**reasoning_effort:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**retrieval_method:** `typing.Optional[ApiRetrievalMethod]` 
    
</dd>
</dl>

<dl>
<dd>

**router_preset_slug:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — A set of abitrary tags to organize your agent
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` — Controls the model’s creativity, specified as a number between 0 and 1. Lower values produce more predictable and conservative responses, while higher values encourage creativity and variation.
    
</dd>
</dl>

<dl>
<dd>

**thinking_token_budget:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**top_p:** `typing.Optional[float]` — Defines the cumulative probability threshold for word selection, specified as a number between 0 and 1. Higher values allow for more diverse outputs, while lower values ensure focused and coherent responses.
    
</dd>
</dl>

<dl>
<dd>

**api_update_agent_input_public_uuid:** `typing.Optional[str]` — Unique agent id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_agent</a>(...) -> ApiDeleteAgentOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an agent, send a DELETE request to `/v2/gen-ai/agents/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_agent(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Unique agent id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_agent_children</a>(...) -> ApiGetChildrenOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To view agent routes for an agent, send a GET requtest to `/v2/gen-ai/agents/{uuid}/child_agents`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_agent_children(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_agent_deployment_visibility</a>(...) -> ApiUpdateAgentDeploymentVisbilityOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Check whether an agent is public or private. To update the agent status, send a PUT request to `/v2/gen-ai/agents/{uuid}/deployment_visibility`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_agent_deployment_visibility(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Unique id
    
</dd>
</dl>

<dl>
<dd>

**api_update_agent_deployment_visibility_input_public_uuid:** `typing.Optional[str]` — Unique id
    
</dd>
</dl>

<dl>
<dd>

**visibility:** `typing.Optional[ApiDeploymentVisibility]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_agent_usage</a>(...) -> ApiGetAgentUsageOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get agent usage, send a GET request to `/v2/gen-ai/agents/{uuid}/usage`. Returns usage metrics for the specified agent within the provided time range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_agent_usage(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
    start="\"example string\"",
    stop="\"example string\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Agent id
    
</dd>
</dl>

<dl>
<dd>

**start:** `typing.Optional[str]` — Return all usage data from this date.
    
</dd>
</dl>

<dl>
<dd>

**stop:** `typing.Optional[str]` — Return all usage data up to this date, if omitted, will return up to the current date.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_agent_versions</a>(...) -> ApiListAgentVersionsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all agent versions, send a GET request to `/v2/gen-ai/agents/{uuid}/versions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_agent_versions(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Agent uuid
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_rollback_to_agent_version</a>(...) -> ApiRollbackToAgentVersionOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update to a specific agent version, send a PUT request to `/v2/gen-ai/agents/{uuid}/versions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_rollback_to_agent_version(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Agent unique identifier
    
</dd>
</dl>

<dl>
<dd>

**api_rollback_to_agent_version_input_public_uuid:** `typing.Optional[str]` — Agent unique identifier
    
</dd>
</dl>

<dl>
<dd>

**version_hash:** `typing.Optional[str]` — Unique identifier
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_anthropic_api_keys</a>(...) -> ApiListAnthropicApiKeysOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all Anthropic API keys, send a GET request to `/v2/gen-ai/anthropic/keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_anthropic_api_keys()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_anthropic_api_key</a>(...) -> ApiCreateAnthropicApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an Anthropic API key, send a POST request to `/v2/gen-ai/anthropic/keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_anthropic_api_key()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key:** `typing.Optional[str]` — Anthropic API key
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the key
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_anthropic_api_key</a>(...) -> ApiGetAnthropicApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve details of an Anthropic API key, send a GET request to `/v2/gen-ai/anthropic/keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_anthropic_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_anthropic_api_key</a>(...) -> ApiUpdateAnthropicApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an Anthropic API key, send a PUT request to `/v2/gen-ai/anthropic/keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_anthropic_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**api_key:** `typing.Optional[str]` — Anthropic API key
    
</dd>
</dl>

<dl>
<dd>

**api_update_anthropic_api_key_input_public_api_key_uuid:** `typing.Optional[str]` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the key
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_anthropic_api_key</a>(...) -> ApiDeleteAnthropicApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an Anthropic API key, send a DELETE request to `/v2/gen-ai/anthropic/keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_anthropic_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_agents_by_anthropic_key</a>(...) -> ApiListAgentsByAnthropicKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List Agents by Anthropic Key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_agents_by_anthropic_key(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Unique ID of Anthropic key
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_custom_models</a>(...) -> ApiListCustomModelsOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list custom models, send a GET request to `/v2/gen-ai/custom_models`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_custom_models()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number for pagination.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of items per page.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[GenaiListCustomModelsRequestStatus]` — Filter by model status.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_import_custom_model</a>(...) -> ApiImportCustomModelOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To import a custom model, send a POST request to `/v2/gen-ai/custom_models/import`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_import_custom_model()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**accept_terms_and_conditions:** `typing.Optional[bool]` — Whether the caller accepts the terms and conditions for importing this model
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Description of the model
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name for the imported model
    
</dd>
</dl>

<dl>
<dd>

**preferred_gpu_region:** `typing.Optional[str]` — Preferred GPU region for deployment
    
</dd>
</dl>

<dl>
<dd>

**source_ref:** `typing.Optional[CustomModelSourceRef]` 
    
</dd>
</dl>

<dl>
<dd>

**source_type:** `typing.Optional[CustomModelSourceType]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[CustomModelTags]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_custom_model</a>(...) -> ApiGetCustomModelOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve details of a custom model, send a GET request to `/v2/gen-ai/custom_models/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_custom_model(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — UUID of the custom model to retrieve
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_custom_model</a>(...) -> ApiDeleteCustomModelOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a custom model, send a DELETE request to `/v2/genai/custom_models/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_custom_model(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — UUID of the custom model to delete
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_custom_model_metadata</a>(...) -> ApiUpdateCustomModelMetadataOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update custom model metadata, send a PATCH request to `/v2/gen-ai/custom_models/{uuid}/metadata`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_custom_model_metadata(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — UUID of the custom model to update
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[CustomModelTags]` 
    
</dd>
</dl>

<dl>
<dd>

**api_update_custom_model_metadata_input_public_uuid:** `typing.Optional[str]` — UUID of the custom model to update
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_evaluation_datasets</a>(...) -> ApiListEvaluationDatasetsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list evaluation datasets, send a GET request to `/v2/gen-ai/evaluation_datasets`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_evaluation_datasets()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset_type:** `typing.Optional[GenaiListEvaluationDatasetsRequestDatasetType]` — Filter by evaluation dataset type.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_evaluation_dataset</a>(...) -> ApiCreateEvaluationDatasetOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an evaluation dataset, send a POST request to `/v2/gen-ai/evaluation_datasets`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_evaluation_dataset()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset_type:** `typing.Optional[ApiEvaluationDatasetType]` 
    
</dd>
</dl>

<dl>
<dd>

**file_upload_dataset:** `typing.Optional[ApiFileUploadDataSource]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the agent evaluation dataset.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_evaluation_dataset_file_upload_presigned_urls</a>(...) -> ApiCreateDataSourceFileUploadPresignedUrlsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create presigned URLs for evaluation dataset file upload, send a POST request to `/v2/gen-ai/evaluation_datasets/file_upload_presigned_urls`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_evaluation_dataset_file_upload_presigned_urls()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ApiCreateDataSourceFileUploadPresignedUrlsInputPublic` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_evaluation_dataset_download_url</a>(...) -> ApiGetEvaluationDatasetDownloadUrlOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a presigned download URL for an evaluation dataset, send a GET request to `/v2/genai/evaluation_datasets/{dataset_uuid}/download_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_evaluation_dataset_download_url(
    dataset_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataset_uuid:** `str` — UUID of the evaluation dataset.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_evaluation_metrics</a>() -> ApiListEvaluationMetricsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all evaluation metrics, send a GET request to `/v2/gen-ai/evaluation_metrics`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_evaluation_metrics()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_run_evaluation_test_case</a>(...) -> ApiRunEvaluationTestCaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To run an evaluation test case, send a POST request to `/v2/gen-ai/evaluation_runs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_run_evaluation_test_case()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_deployment_names:** `typing.Optional[typing.List[str]]` — Agent deployment names to run the test case against (ADK agent workspaces).
    
</dd>
</dl>

<dl>
<dd>

**agent_uuids:** `typing.Optional[typing.List[str]]` — Agent UUIDs to run the test case against (legacy agents).
    
</dd>
</dl>

<dl>
<dd>

**run_name:** `typing.Optional[str]` — The name of the run.
    
</dd>
</dl>

<dl>
<dd>

**test_case_uuid:** `typing.Optional[str]` — Test-case UUID to run
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_evaluation_run</a>(...) -> ApiGetEvaluationRunOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrive information about an existing evaluation run, send a GET request to `/v2/gen-ai/evaluation_runs/{evaluation_run_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_evaluation_run(
    evaluation_run_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**evaluation_run_uuid:** `str` — Evaluation run UUID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_evaluation_run_results</a>(...) -> ApiGetEvaluationRunResultsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve results of an evaluation run, send a GET request to `/v2/gen-ai/evaluation_runs/{evaluation_run_uuid}/results`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_evaluation_run_results(
    evaluation_run_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**evaluation_run_uuid:** `str` — Evaluation run UUID.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_evaluation_run_prompt_results</a>(...) -> ApiGetEvaluationRunPromptResultsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve results of an evaluation run, send a GET request to `/v2/gen-ai/evaluation_runs/{evaluation_run_uuid}/results/{prompt_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_evaluation_run_prompt_results(
    evaluation_run_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    prompt_id=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**evaluation_run_uuid:** `str` — Evaluation run UUID.
    
</dd>
</dl>

<dl>
<dd>

**prompt_id:** `int` — Prompt ID to get results for.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_evaluation_test_cases</a>() -> ApiListEvaluationTestCasesOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all evaluation test cases, send a GET request to `/v2/gen-ai/evaluation_test_cases`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_evaluation_test_cases()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_evaluation_test_case</a>(...) -> ApiCreateEvaluationTestCaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an evaluation test-case send a POST request to `/v2/gen-ai/evaluation_test_cases`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_evaluation_test_case()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_workspace_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**dataset_uuid:** `typing.Optional[str]` — Dataset against which the test‑case is executed.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Description of the test case.
    
</dd>
</dl>

<dl>
<dd>

**metrics:** `typing.Optional[typing.List[str]]` — Full metric list to use for evaluation test case.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the test case.
    
</dd>
</dl>

<dl>
<dd>

**star_metric:** `typing.Optional[ApiStarMetric]` 
    
</dd>
</dl>

<dl>
<dd>

**workspace_uuid:** `typing.Optional[str]` — The workspace uuid.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_evaluation_runs_by_test_case</a>(...) -> ApiListEvaluationRunsByTestCaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all evaluation runs by test case, send a GET request to `/v2/gen-ai/evaluation_test_cases/{evaluation_test_case_uuid}/evaluation_runs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_evaluation_runs_by_test_case(
    evaluation_test_case_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**evaluation_test_case_uuid:** `str` — Evaluation run UUID.
    
</dd>
</dl>

<dl>
<dd>

**evaluation_test_case_version:** `typing.Optional[int]` — Version of the test case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_evaluation_test_case</a>(...) -> ApiGetEvaluationTestCaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrive information about an existing evaluation test case, send a GET request to `/v2/gen-ai/evaluation_test_case/{test_case_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_evaluation_test_case(
    test_case_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**test_case_uuid:** `str` — The test case uuid to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**evaluation_test_case_version:** `typing.Optional[int]` — Version of the test case.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_evaluation_test_case</a>(...) -> ApiUpdateEvaluationTestCaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an evaluation test-case send a PUT request to `/v2/gen-ai/evaluation_test_cases/{test_case_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_evaluation_test_case(
    test_case_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**test_case_uuid:** `str` — Test-case UUID to update
    
</dd>
</dl>

<dl>
<dd>

**dataset_uuid:** `typing.Optional[str]` — Dataset against which the test‑case is executed.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Description of the test case.
    
</dd>
</dl>

<dl>
<dd>

**metrics:** `typing.Optional[ApiEvaluationTestCaseMetricList]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the test case.
    
</dd>
</dl>

<dl>
<dd>

**star_metric:** `typing.Optional[ApiStarMetric]` 
    
</dd>
</dl>

<dl>
<dd>

**api_update_evaluation_test_case_input_public_test_case_uuid:** `typing.Optional[str]` — Test-case UUID to update
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_indexing_jobs</a>(...) -> ApiListKnowledgeBaseIndexingJobsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all indexing jobs for a knowledge base, send a GET request to `/v2/gen-ai/indexing_jobs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_indexing_jobs()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_indexing_job</a>(...) -> ApiStartKnowledgeBaseIndexingJobOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To start an indexing job for a knowledge base, send a POST request to `/v2/gen-ai/indexing_jobs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_indexing_job()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**data_source_uuids:** `typing.Optional[typing.List[str]]` — List of data source ids to index, if none are provided, all data sources will be indexed
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_uuid:** `typing.Optional[str]` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_indexing_job_data_sources</a>(...) -> ApiListIndexingJobDataSourcesOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all datasources for an indexing job, send a GET request to `/v2/gen-ai/indexing_jobs/{indexing_job_uuid}/data_sources`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_indexing_job_data_sources(
    indexing_job_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**indexing_job_uuid:** `str` — Uuid of the indexing job
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_indexing_job_details_signed_url</a>(...) -> ApiGetIndexingJobDetailsSignedUrlOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a signed URL for indexing job details, send a GET request to `/v2/gen-ai/indexing_jobs/{uuid}/details_signed_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_indexing_job_details_signed_url(
    indexing_job_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**indexing_job_uuid:** `str` — The uuid of the indexing job
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_indexing_job</a>(...) -> ApiGetKnowledgeBaseIndexingJobOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get status of an indexing Job for a knowledge base, send a GET request to `/v2/gen-ai/indexing_jobs/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_indexing_job(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Indexing job id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_cancel_indexing_job</a>(...) -> ApiCancelKnowledgeBaseIndexingJobOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To cancel an indexing job for a knowledge base, send a PUT request to `/v2/gen-ai/indexing_jobs/{uuid}/cancel`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_cancel_indexing_job(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — A unique identifier for an indexing job.
    
</dd>
</dl>

<dl>
<dd>

**api_cancel_knowledge_base_indexing_job_input_public_uuid:** `typing.Optional[str]` — A unique identifier for an indexing job.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_knowledge_bases</a>(...) -> ApiListKnowledgeBasesOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all knowledge bases, send a GET request to `/v2/gen-ai/knowledge_bases`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_knowledge_bases()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_knowledge_base</a>(...) -> ApiCreateKnowledgeBaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a knowledge base, send a POST request to `/v2/gen-ai/knowledge_bases`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_knowledge_base()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**database_id:** `typing.Optional[str]` 

Identifier of the DigitalOcean OpenSearch database this knowledge base will use, optional.
If not provided, we create a new database for the knowledge base in
the same region as the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**datasources:** `typing.Optional[typing.List[ApiKbDataSource]]` — Optional data sources to attach at creation. Omit or use an empty list to create the knowledge base without sources, then add sources (with chunking strategy and sizes) using [Add a Data Source to a Knowledge Base](#operation/create_knowledge_base_data_source). When provided, see [Organize Data Sources](https://docs.digitalocean.com/products/gradient-ai-platform/how-to/create-manage-agent-knowledge-bases/#add-data-sources) for best practices.
    
</dd>
</dl>

<dl>
<dd>

**embedding_model_uuid:** `typing.Optional[str]` — Identifier for the [embedding model](https://docs.digitalocean.com/products/genai-platform/details/models/#embedding-models).
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**project_id:** `typing.Optional[str]` — Identifier of the DigitalOcean project this knowledge base will belong to.
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` — The datacenter region to deploy the knowledge base in.
    
</dd>
</dl>

<dl>
<dd>

**reranking_config:** `typing.Optional[ApiRerankingConfiguration]` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[ApiOpenSearchPlanSize]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — Tags to organize your knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**vpc_uuid:** `typing.Optional[str]` — The VPC to deploy the knowledge base database in
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_data_source_file_upload_presigned_urls</a>(...) -> ApiCreateDataSourceFileUploadPresignedUrlsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create presigned URLs for knowledge base data source file upload, send a POST request to `/v2/gen-ai/knowledge_bases/data_sources/file_upload_presigned_urls`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_data_source_file_upload_presigned_urls()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ApiCreateDataSourceFileUploadPresignedUrlsInputPublic` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_knowledge_base_data_sources</a>(...) -> ApiListKnowledgeBaseDataSourcesOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all data sources for a knowledge base, send a GET request to `/v2/gen-ai/knowledge_bases/{knowledge_base_uuid}/data_sources`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_knowledge_base_data_sources(
    knowledge_base_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_uuid:** `str` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_knowledge_base_data_source</a>(...) -> ApiCreateKnowledgeBaseDataSourceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To add a data source to a knowledge base, send a POST request to `/v2/gen-ai/knowledge_bases/{knowledge_base_uuid}/data_sources`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_knowledge_base_data_source(
    knowledge_base_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_uuid:** `str` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**aws_data_source:** `typing.Optional[ApiAwsDataSource]` 
    
</dd>
</dl>

<dl>
<dd>

**chunking_algorithm:** `typing.Optional[ApiChunkingAlgorithm]` 
    
</dd>
</dl>

<dl>
<dd>

**chunking_options:** `typing.Optional[ApiChunkingOptions]` 
    
</dd>
</dl>

<dl>
<dd>

**api_create_knowledge_base_data_source_input_public_knowledge_base_uuid:** `typing.Optional[str]` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**spaces_data_source:** `typing.Optional[ApiSpacesDataSource]` 
    
</dd>
</dl>

<dl>
<dd>

**web_crawler_data_source:** `typing.Optional[ApiWebCrawlerDataSource]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_knowledge_base_data_source</a>(...) -> ApiUpdateKnowledgeBaseDataSourceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a data source (e.g. chunking options), send a PUT request to `/v2/gen-ai/knowledge_bases/{knowledge_base_uuid}/data_sources/{data_source_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_knowledge_base_data_source(
    knowledge_base_uuid="123e4567-e89b-12d3-a456-426614174000",
    data_source_uuid="123e4567-e89b-12d3-a456-426614174000",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_uuid:** `str` — Knowledge Base ID (Path Parameter)
    
</dd>
</dl>

<dl>
<dd>

**data_source_uuid:** `str` — Data Source ID (Path Parameter)
    
</dd>
</dl>

<dl>
<dd>

**chunking_algorithm:** `typing.Optional[ApiChunkingAlgorithm]` 
    
</dd>
</dl>

<dl>
<dd>

**chunking_options:** `typing.Optional[ApiChunkingOptions]` 
    
</dd>
</dl>

<dl>
<dd>

**api_update_knowledge_base_data_source_input_public_data_source_uuid:** `typing.Optional[str]` — Data Source ID (Path Parameter)
    
</dd>
</dl>

<dl>
<dd>

**api_update_knowledge_base_data_source_input_public_knowledge_base_uuid:** `typing.Optional[str]` — Knowledge Base ID (Path Parameter)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_knowledge_base_data_source</a>(...) -> ApiDeleteKnowledgeBaseDataSourceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a data source from a knowledge base, send a DELETE request to `/v2/gen-ai/knowledge_bases/{knowledge_base_uuid}/data_sources/{data_source_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_knowledge_base_data_source(
    knowledge_base_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
    data_source_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_uuid:** `str` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**data_source_uuid:** `str` — Data source id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_indexing_jobs_by_knowledge_base</a>(...) -> ApiListKnowledgeBaseIndexingJobsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list latest 15 indexing jobs for a knowledge base, send a GET request to `/v2/gen-ai/knowledge_bases/{knowledge_base_uuid}/indexing_jobs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_indexing_jobs_by_knowledge_base(
    knowledge_base_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_uuid:** `str` — Knowledge base uuid in string
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_knowledge_base</a>(...) -> ApiGetKnowledgeBaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrive information about an existing knowledge base, send a GET request to `/v2/gen-ai/knowledge_bases/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_knowledge_base(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_knowledge_base</a>(...) -> ApiUpdateKnowledgeBaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a knowledge base, send a PUT request to `/v2/gen-ai/knowledge_bases/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_knowledge_base(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**database_id:** `typing.Optional[str]` — The id of the DigitalOcean database this knowledge base will use, optional.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Knowledge base name
    
</dd>
</dl>

<dl>
<dd>

**project_id:** `typing.Optional[str]` — The id of the DigitalOcean project this knowledge base will belong to
    
</dd>
</dl>

<dl>
<dd>

**reranking_config:** `typing.Optional[ApiRerankingConfiguration]` 
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[str]]` — Tags to organize your knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**api_update_knowledge_base_input_public_uuid:** `typing.Optional[str]` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_knowledge_base</a>(...) -> ApiDeleteKnowledgeBaseOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a knowledge base, send a DELETE request to `/v2/gen-ai/knowledge_bases/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_knowledge_base(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Knowledge base id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_model_eval_dataset_upload_presigned_urls</a>(...) -> ApiCreateDataSourceFileUploadPresignedUrlsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create presigned URLs for model evaluation dataset file upload, send a POST request to `/v2/genai/model_evaluation/datasets/file_upload_presigned_urls`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_model_eval_dataset_upload_presigned_urls()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**files:** `typing.Optional[typing.List[ApiPresignedUrlFile]]` — A list of files to generate presigned URLs for.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_evaluation_metrics</a>() -> ApiListModelEvaluationMetricsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all available metrics for model evaluation, send a GET request to `/v2/genai/model_evaluation_metrics`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_evaluation_metrics()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_evaluation_presets</a>() -> ApiListModelEvaluationPresetsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all saved model evaluation presets, send a GET request to `/v2/genai/model_evaluation_presets`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_evaluation_presets()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_model_evaluation_preset</a>(...) -> ApiGetModelEvaluationPresetOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a saved model evaluation preset, send a GET request to `/v2/genai/model_evaluation_presets/{eval_preset_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_model_evaluation_preset(
    eval_preset_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eval_preset_uuid:** `str` — UUID of the evaluation preset.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_model_evaluation_preset</a>(...) -> ApiDeleteModelEvaluationPresetOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a saved model evaluation preset, send a DELETE request to `/v2/gen-ai/model_evaluation_presets/{eval_preset_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_model_evaluation_preset(
    eval_preset_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eval_preset_uuid:** `str` — UUID of the evaluation preset to delete.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_evaluation_runs</a>(...) -> ApiListModelEvaluationRunsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list model evaluation runs, send a GET request to `/v2/genai/model_evaluation_runs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_evaluation_runs(
    eval_preset_uuid="123e4567-e89b-12d3-a456-426614174000",
    search="example string",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eval_preset_uuid:** `typing.Optional[str]` — UUID of the evaluation preset to filter by.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[GenaiListModelEvaluationRunsRequestStatus]` — Filter by evaluation run status.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**statuses:** `typing.Optional[typing.Union[GenaiListModelEvaluationRunsRequestStatusesItem, typing.Sequence[GenaiListModelEvaluationRunsRequestStatusesItem]]]` — Filter by one or more statuses. Empty means no status filter.
    
</dd>
</dl>

<dl>
<dd>

**candidate_types:** `typing.Optional[typing.Union[GenaiListModelEvaluationRunsRequestCandidateTypesItem, typing.Sequence[GenaiListModelEvaluationRunsRequestCandidateTypesItem]]]` 

Filter by one or more candidate model source types
(serverless, dedicated, router). Empty means no candidate-type filter.
    
</dd>
</dl>

<dl>
<dd>

**search:** `typing.Optional[str]` 

Free-text search across the eval run name, candidate model name and
dataset name (case-insensitive substring match). Empty means no search.
    
</dd>
</dl>

<dl>
<dd>

**sort_by:** `typing.Optional[GenaiListModelEvaluationRunsRequestSortBy]` — Field to sort by. Defaults to creation date when unspecified.
    
</dd>
</dl>

<dl>
<dd>

**sort_direction:** `typing.Optional[GenaiListModelEvaluationRunsRequestSortDirection]` — Sort direction. Defaults to descending when unspecified.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_model_evaluation_run</a>(...) -> ApiCreateModelEvaluationRunOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a model evaluation run, send a POST request to `/v2/genai/model_evaluation_runs`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_model_evaluation_run()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**candidate_inference_config:** `typing.Optional[ApiCandidateInferenceConfig]` 
    
</dd>
</dl>

<dl>
<dd>

**candidate_model_name:** `typing.Optional[str]` 

Model slug used to call the candidate model API.
For dedicated inference, this is the model slug from the deployment.
For serverless, this should match the model's internal name.
    
</dd>
</dl>

<dl>
<dd>

**candidate_model_source:** `typing.Optional[ApiCandidateModelSource]` 
    
</dd>
</dl>

<dl>
<dd>

**candidate_model_uuid:** `typing.Optional[str]` — UUID of the candidate model to evaluate.
    
</dd>
</dl>

<dl>
<dd>

**dataset_uuid:** `typing.Optional[str]` — UUID of the dataset to use for evaluation.
    
</dd>
</dl>

<dl>
<dd>

**eval_preset_uuid:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**judge_model_uuid:** `typing.Optional[str]` — UUID of the judge model used to score responses.
    
</dd>
</dl>

<dl>
<dd>

**metric_uuids:** `typing.Optional[typing.List[str]]` — UUIDs of metrics to evaluate (selected from ListModelEvaluationMetrics).
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**preset_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**save_as_preset:** `typing.Optional[bool]` 

If true, saves the inline config as a reusable preset  
Ignored when eval_preset_uuid is provided.
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Source of the run creation (api, sdk, cli).
    
</dd>
</dl>

<dl>
<dd>

**star_metric:** `typing.Optional[ApiStarMetric]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_model_evaluation_run</a>(...) -> ApiGetModelEvaluationRunOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve a model evaluation run, send a GET request to `/v2/genai/model_evaluation_runs/{eval_run_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_model_evaluation_run(
    eval_run_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eval_run_uuid:** `str` — UUID of the evaluation run.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number for per-prompt results (defaults to 1).
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Number of per-prompt results per page (defaults to 50).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_model_evaluation_run</a>(...) -> ApiDeleteModelEvaluationRunOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a model evaluation run, send a DELETE request to `/v2/gen-ai/model_evaluation_runs/{eval_run_uuid}`. The run must be in a terminal status (`successful`, `partially_successful`, `failed`, or `cancelled`). For runs still in progress, either wait for the run to finish or cancel it, then retry the delete once the run reaches a terminal status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_model_evaluation_run(
    eval_run_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eval_run_uuid:** `str` 

UUID of the model evaluation run to delete. The run must be in a terminal
status (`successful`, `partially_successful`, `failed`, or `cancelled`).
For runs still in progress, either wait for the run to finish or cancel
it, then retry the delete.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_cancel_model_evaluation_run</a>(...) -> ApiCancelModelEvaluationRunOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To cancel an in-progress model evaluation run, send a PUT request to `/v2/gen-ai/model_evaluation_runs/{eval_run_uuid}/cancel`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_cancel_model_evaluation_run(
    eval_run_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eval_run_uuid:** `str` 

UUID of the model evaluation run to cancel. Returned by `CreateModelEvaluationRun`
and listed via `ListModelEvaluationRuns`. The run must be in a non-terminal status
(queued, running_dataset, or evaluating_results); already-terminal runs return an
error.
    
</dd>
</dl>

<dl>
<dd>

**api_cancel_model_evaluation_run_input_public_eval_run_uuid:** `typing.Optional[str]` 

UUID of the model evaluation run to cancel. Returned by `CreateModelEvaluationRun`
and listed via `ListModelEvaluationRuns`. The run must be in a non-terminal status
(queued, running_dataset, or evaluating_results); already-terminal runs return an
error.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_model_evaluation_run_results_download_url</a>(...) -> ApiGetModelEvaluationRunResultsDownloadUrlOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To get a presigned download URL for model evaluation run results (gzip-compressed JSON), send a GET request to `/v2/genai/model_evaluation_runs/{eval_run_uuid}/results/download_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_model_evaluation_run_results_download_url(
    eval_run_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**eval_run_uuid:** `str` — UUID of the evaluation run.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_models</a>(...) -> ApiListModelsOutputPublic</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all models, send a GET request to `/v2/gen-ai/models`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_models()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**usecases:** `typing.Optional[typing.Union[GenaiListModelsRequestUsecasesItem, typing.Sequence[GenaiListModelsRequestUsecasesItem]]]` 

Include only models defined for the listed usecases.

 - MODEL_USECASE_UNKNOWN: The use case of the model is unknown
 - MODEL_USECASE_AGENT: The model maybe used in an agent
 - MODEL_USECASE_FINETUNED: The model maybe used for fine tuning
 - MODEL_USECASE_KNOWLEDGEBASE: The model maybe used for knowledge bases (embedding models)
 - MODEL_USECASE_GUARDRAIL: The model maybe used for guardrails
 - MODEL_USECASE_REASONING: The model usecase for reasoning
 - MODEL_USECASE_SERVERLESS: The model usecase for serverless inference
    
</dd>
</dl>

<dl>
<dd>

**public_only:** `typing.Optional[bool]` — Only include models that are publicly available.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_api_keys</a>(...) -> ApiListModelApiKeysOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all model API keys, send a GET request to `/v2/gen-ai/models/api_keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_api_keys()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_model_api_key</a>(...) -> ApiCreateModelApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a model API key, send a POST request to `/v2/gen-ai/models/api_keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_model_api_key()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` — A human friendly name to identify the key
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_model_api_key</a>(...) -> ApiUpdateModelApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a model API key, send a PUT request to `/v2/gen-ai/models/api_keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_model_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**api_update_model_api_key_input_public_api_key_uuid:** `typing.Optional[str]` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_model_api_key</a>(...) -> ApiDeleteModelApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an API key for a model, send a DELETE request to `/v2/gen-ai/models/api_keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_model_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key for an agent.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_regenerate_model_api_key</a>(...) -> ApiRegenerateModelApiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To regenerate a model API key, send a PUT request to `/v2/gen-ai/models/api_keys/{api_key_uuid}/regenerate`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_regenerate_model_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_catalog</a>(...) -> ApiListModelCatalogOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all available models.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_catalog()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_model_catalog_card</a>(...) -> ApiGetModelCatalogCardOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns detailed information for a specific model in the catalog including capabilities, pricing, and code examples.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_model_catalog_card(
    id="\"example string\"",
    model_id="\"example string\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**model_id:** `typing.Optional[str]` — Model identifier used for API calls (e.g., "llama3.1-70b-instruct"). Alternative to UUID lookup.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_routers</a>(...) -> ApiListModelRoutersOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list model routers, send a GET request to `/v2/gen-ai/models/routers`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_routers()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_model_router</a>(...) -> ApiCreateModelRouterOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a model router, send a POST request to `/v2/gen-ai/models/routers`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_model_router()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**description:** `typing.Optional[str]` — Model router description
    
</dd>
</dl>

<dl>
<dd>

**fallback_models:** `typing.Optional[typing.List[str]]` — Fallback models
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Model router name
    
</dd>
</dl>

<dl>
<dd>

**policies:** `typing.Optional[typing.List[ApiModelRouterTaskPolicy]]` — Router policies
    
</dd>
</dl>

<dl>
<dd>

**regions:** `typing.Optional[typing.List[str]]` — Target regions for the router
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_router_presets</a>(...) -> ApiListModelRouterPresetsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list model router presets, send a GET request to `/v2/gen-ai/models/routers/presets`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_router_presets()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_model_router_task_presets</a>(...) -> ApiListModelRouterTaskPresetsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list model router task presets, send a GET request to `/v2/gen-ai/models/routers/tasks/presets`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_model_router_task_presets()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_model_router</a>(...) -> ApiGetModelRouterOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve details of a model router, send a GET request to `/v2/gen-ai/models/routers/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_model_router(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Model router id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_model_router</a>(...) -> ApiUpdateModelRouterOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a model router, send a PUT request to `/v2/gen-ai/models/routers/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_model_router(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Model router id
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Model router description
    
</dd>
</dl>

<dl>
<dd>

**fallback_models:** `typing.Optional[typing.List[typing.Dict[str, typing.Any]]]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Model router name
    
</dd>
</dl>

<dl>
<dd>

**policies:** `typing.Optional[typing.List[ApiModelRouterTaskPolicy]]` — Router policies
    
</dd>
</dl>

<dl>
<dd>

**regions:** `typing.Optional[typing.List[str]]` — Target regions for the router
    
</dd>
</dl>

<dl>
<dd>

**api_update_model_router_input_public_uuid:** `typing.Optional[str]` — Model router id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_model_router</a>(...) -> ApiDeleteModelRouterOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a model router, send a DELETE request to `/v2/gen-ai/models/routers/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_model_router(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Model router id
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_oauth2dropbox_tokens</a>(...) -> ApiDropboxOauth2GetTokensOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To obtain the refresh token, needed for creation of data sources, send a GET request to `/v2/gen-ai/oauth2/dropbox/tokens`. Pass the code you obtrained from the oauth flow in the field 'code'
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_oauth2dropbox_tokens()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**code:** `typing.Optional[str]` — The oauth2 code from google
    
</dd>
</dl>

<dl>
<dd>

**redirect_url:** `typing.Optional[str]` — Redirect url
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_oauth2url</a>(...) -> ApiGenerateOauth2UrlOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To generate an Oauth2-URL for use with your localhost, send a GET request to `/v2/gen-ai/oauth2/url`. Pass 'http://localhost:3000 as redirect_url
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_oauth2url(
    type="\"example string\"",
    redirect_url="\"example string\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `typing.Optional[str]` — Type "google" / "dropbox".
    
</dd>
</dl>

<dl>
<dd>

**redirect_url:** `typing.Optional[str]` — The redirect url.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_openai_api_keys</a>(...) -> ApiListOpenAiapiKeysOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all OpenAI API keys, send a GET request to `/v2/gen-ai/openai/keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_openai_api_keys()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_openai_api_key</a>(...) -> ApiCreateOpenAiapiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create an OpenAI API key, send a POST request to `/v2/gen-ai/openai/keys`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_openai_api_key()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key:** `typing.Optional[str]` — OpenAI API key
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the key
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_openai_api_key</a>(...) -> ApiGetOpenAiapiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve details of an OpenAI API key, send a GET request to `/v2/gen-ai/openai/keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_openai_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_openai_api_key</a>(...) -> ApiUpdateOpenAiapiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update an OpenAI API key, send a PUT request to `/v2/gen-ai/openai/keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_openai_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**api_key:** `typing.Optional[str]` — OpenAI API key
    
</dd>
</dl>

<dl>
<dd>

**api_update_open_aiapi_key_input_public_api_key_uuid:** `typing.Optional[str]` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the key
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_openai_api_key</a>(...) -> ApiDeleteOpenAiapiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete an OpenAI API key, send a DELETE request to `/v2/gen-ai/openai/keys/{api_key_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_openai_api_key(
    api_key_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**api_key_uuid:** `str` — API key ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_agents_by_openai_key</a>(...) -> ApiListAgentsByOpenAiKeyOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List Agents by OpenAI Key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_agents_by_openai_key(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — Unique ID of OpenAI key
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_datacenter_regions</a>(...) -> ApiListRegionsOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all datacenter regions, send a GET request to `/v2/gen-ai/regions`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_datacenter_regions()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**serves_inference:** `typing.Optional[bool]` — Include datacenters that serve inference.
    
</dd>
</dl>

<dl>
<dd>

**serves_batch:** `typing.Optional[bool]` — Include datacenters that are capable of running batch jobs.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_scheduled_indexing</a>(...) -> ApiCreateScheduledIndexingOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create scheduled indexing for a knowledge base, send a POST request to `/v2/gen-ai/scheduled-indexing`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_scheduled_indexing()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**days:** `typing.Optional[typing.List[int]]` — Days for execution (day is represented same as in a cron expression, e.g. Monday begins with 1 )
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_uuid:** `typing.Optional[str]` — Knowledge base uuid for which the schedule is created
    
</dd>
</dl>

<dl>
<dd>

**time:** `typing.Optional[str]` — Time of execution (HH:MM) UTC
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_scheduled_indexing</a>(...) -> ApiGetScheduledIndexingOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Scheduled Indexing for knowledge base using knoweldge base uuid, send a GET request to `/v2/gen-ai/scheduled-indexing/knowledge-base/{knowledge_base_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_scheduled_indexing(
    knowledge_base_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_uuid:** `str` — UUID of the scheduled indexing entry
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_scheduled_indexing</a>(...) -> ApiDeleteScheduledIndexingOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete Scheduled Indexing for knowledge base, send a DELETE request to `/v2/gen-ai/scheduled-indexing/{uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_scheduled_indexing(
    uuid_="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**uuid:** `str` — UUID of the scheduled indexing
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_workspaces</a>() -> ApiListWorkspacesOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all workspaces, send a GET request to `/v2/gen-ai/workspaces`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_workspaces()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_create_workspace</a>(...) -> ApiCreateWorkspaceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To create a new workspace, send a POST request to `/v2/gen-ai/workspaces`. The response body contains a JSON object with the newly created workspace object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_create_workspace()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_uuids:** `typing.Optional[typing.List[str]]` — Ids of the agents(s) to attach to the workspace
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Description of the workspace
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Name of the workspace
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_get_workspace</a>(...) -> ApiGetWorkspaceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To retrieve details of a workspace, GET request to `/v2/gen-ai/workspaces/{workspace_uuid}`. The response body is a JSON object containing the workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_get_workspace(
    workspace_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_uuid:** `str` — Workspace UUID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_workspace</a>(...) -> ApiUpdateWorkspaceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To update a workspace, send a PUT request to `/v2/gen-ai/workspaces/{workspace_uuid}`. The response body is a JSON object containing the workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_workspace(
    workspace_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_uuid:** `str` — Workspace UUID.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — The new description of the workspace
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The new name of the workspace
    
</dd>
</dl>

<dl>
<dd>

**api_update_workspace_input_public_workspace_uuid:** `typing.Optional[str]` — Workspace UUID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_delete_workspace</a>(...) -> ApiDeleteWorkspaceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To delete a workspace, send a DELETE request to `/v2/gen-ai/workspace/{workspace_uuid}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_delete_workspace(
    workspace_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_uuid:** `str` — Workspace UUID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_agents_by_workspace</a>(...) -> ApiListAgentsByWorkspaceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all agents by a Workspace, send a GET request to `/v2/gen-ai/workspaces/{workspace_uuid}/agents`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_agents_by_workspace(
    workspace_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_uuid:** `str` — Workspace UUID.
    
</dd>
</dl>

<dl>
<dd>

**only_deployed:** `typing.Optional[bool]` — Only list agents that are deployed.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number.
    
</dd>
</dl>

<dl>
<dd>

**per_page:** `typing.Optional[int]` — Items per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_update_agents_workspace</a>(...) -> ApiMoveAgentsToWorkspaceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To move all listed agents a given workspace, send a PUT request to `/v2/gen-ai/workspaces/{workspace_uuid}/agents`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_update_agents_workspace(
    workspace_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_uuid:** `str` — Workspace uuid to move agents to
    
</dd>
</dl>

<dl>
<dd>

**agent_uuids:** `typing.Optional[typing.List[str]]` — Agent uuids
    
</dd>
</dl>

<dl>
<dd>

**api_move_agents_to_workspace_input_public_workspace_uuid:** `typing.Optional[str]` — Workspace uuid to move agents to
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.gradient_ai_platform.<a href="src/pydo/gradient_ai_platform/client.py">genai_list_evaluation_test_cases_by_workspace</a>(...) -> ApiListEvaluationTestCasesByWorkspaceOutput</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

To list all evaluation test cases by a workspace, send a GET request to `/v2/gen-ai/workspaces/{workspace_uuid}/evaluation_test_cases`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.gradient_ai_platform.genai_list_evaluation_test_cases_by_workspace(
    workspace_uuid="\"123e4567-e89b-12d3-a456-426614174000\"",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workspace_uuid:** `str` — Workspace UUID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Serverless Inference
<details><summary><code>client.serverless_inference.<a href="src/pydo/serverless_inference/client.py">inference_create_chat_completion</a>(...) -> ChatCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a model response for the given chat conversation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ChatMessage
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.serverless_inference.inference_create_chat_completion(
    messages=[
        ChatMessage(
            role="system",
        )
    ],
    model="llama3-8b-instruct",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ChatCompletionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serverless_inference.<a href="src/pydo/serverless_inference/client.py">inference_create_messages</a>(...) -> MessagesCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a structured list of input messages with text and/or image content, and the model will generate the next message in the conversation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, MessagesApiMessageParam
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.serverless_inference.inference_create_messages(
    model="claude-opus-4-6",
    max_tokens=1,
    messages=[
        MessagesApiMessageParam(
            role="user",
            content="content",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — Model ID (for example `claude-opus-4-6` or a serverless model id).
    
</dd>
</dl>

<dl>
<dd>

**max_tokens:** `int` — Maximum tokens to generate before stopping.
    
</dd>
</dl>

<dl>
<dd>

**messages:** `typing.List[MessagesApiMessageParam]` — Conversation turns. Each item has `role` `user` or `assistant` and `content` as a string or an array of content blocks.
    
</dd>
</dl>

<dl>
<dd>

**system:** `typing.Optional[MessagesCreateRequestSystem]` — System prompt as plain text or as an array of text blocks.
    
</dd>
</dl>

<dl>
<dd>

**stop_sequences:** `typing.Optional[typing.List[str]]` — Custom strings that stop generation when produced.
    
</dd>
</dl>

<dl>
<dd>

**stream:** `typing.Optional[bool]` — When true, the response is streamed using server-sent events (SSE).
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` — Sampling temperature between 0.0 and 1.0.
    
</dd>
</dl>

<dl>
<dd>

**top_p:** `typing.Optional[float]` — Nucleus sampling; use either `temperature` or `top_p`, not both.
    
</dd>
</dl>

<dl>
<dd>

**top_k:** `typing.Optional[int]` — Top-K sampling cutoff.
    
</dd>
</dl>

<dl>
<dd>

**tools:** `typing.Optional[typing.List[MessagesToolDefinitionParam]]` — Tool definitions the model may invoke.
    
</dd>
</dl>

<dl>
<dd>

**tool_choice:** `typing.Optional[MessagesToolChoiceParam]` 
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[MessagesCreateRequestMetadata]` — Optional request metadata.
    
</dd>
</dl>

<dl>
<dd>

**reasoning_effort:** `typing.Optional[MessagesCreateRequestReasoningEffort]` — DigitalOcean extension for reasoning-capable models. Ignored by executors that do not support it.
    
</dd>
</dl>

<dl>
<dd>

**speed:** `typing.Optional[MessagesCreateRequestSpeed]` — DigitalOcean extension for preferred inference speed. Ignored when not supported.
    
</dd>
</dl>

<dl>
<dd>

**thinking:** `typing.Optional[MessagesThinkingConfigParam]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serverless_inference.<a href="src/pydo/serverless_inference/client.py">inference_create_embedding</a>(...) -> EmbeddingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create vector embeddings for one or more text inputs. OpenAI-compatible request and response. Unknown fields in the request body are rejected. There is no streaming response for this endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.serverless_inference.inference_create_embedding(
    model="qwen3-embedding-0.6b",
    input="hello world",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — Model id to use for embeddings. Must match a model your account can access.
    
</dd>
</dl>

<dl>
<dd>

**input:** `EmbeddingsRequestInput` — A single string or 1–2048 strings; each string produces one row in `data`, in order.
    
</dd>
</dl>

<dl>
<dd>

**user:** `typing.Optional[str]` — Optional end-user identifier to help with abuse monitoring.
    
</dd>
</dl>

<dl>
<dd>

**encoding_format:** `typing.Optional[EmbeddingsRequestEncodingFormat]` — How embedding values are returned in each `data[].embedding` field.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serverless_inference.<a href="src/pydo/serverless_inference/client.py">inference_create_image</a>(...) -> ImagesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a high-quality image from a text prompt using GPT-IMAGE-1, the latest image generation model with automatic prompt optimization and enhanced visual capabilities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.serverless_inference.inference_create_image(
    prompt="A cute baby sea otter floating on its back in calm blue water",
    model="openai-gpt-image-1",
    n=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**prompt:** `str` — A text description of the desired image(s). Supports up to 32,000 characters and provides automatic prompt optimization for best results.
    
</dd>
</dl>

<dl>
<dd>

**model:** `str` — The model to use for image generation.
    
</dd>
</dl>

<dl>
<dd>

**n:** `int` — The number of images to generate. Must be between 1 and 10.
    
</dd>
</dl>

<dl>
<dd>

**moderation:** `typing.Optional[str]` — The moderation setting for the image generation. Supported values: low, auto.
    
</dd>
</dl>

<dl>
<dd>

**background:** `typing.Optional[str]` — The background setting for the image generation. Supported values: transparent, opaque, auto.
    
</dd>
</dl>

<dl>
<dd>

**output_format:** `typing.Optional[str]` — The output format for the image generation. Supported values: png, webp, jpeg.
    
</dd>
</dl>

<dl>
<dd>

**output_compression:** `typing.Optional[int]` — The output compression level for the image generation (0-100).
    
</dd>
</dl>

<dl>
<dd>

**quality:** `typing.Optional[str]` — The quality of the image that will be generated. Supported values: auto, high, medium, low.
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[CreateImageRequestSize]` — The size of the generated images. GPT-IMAGE-1 supports: auto (automatically select best size), 1536x1024 (landscape), 1024x1536 (portrait).
    
</dd>
</dl>

<dl>
<dd>

**stream:** `typing.Optional[bool]` — If set to true, partial image data will be streamed as the image is being generated. The response will be sent as server-sent events with partial image chunks. When stream is true, partial_images must be greater than 0.
    
</dd>
</dl>

<dl>
<dd>

**partial_images:** `typing.Optional[int]` — The number of partial image chunks to return during streaming generation. Defaults to 0. When stream=true, this must be greater than 0 to receive progressive updates of the image as it is being generated.
    
</dd>
</dl>

<dl>
<dd>

**user:** `typing.Optional[str]` — A unique identifier representing your end-user, which can help DigitalOcean to monitor and detect abuse.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serverless_inference.<a href="src/pydo/serverless_inference/client.py">inference_list_models</a>() -> ListModelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the currently available models, and provides basic information about each one such as the owner and availability.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.serverless_inference.inference_list_models()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serverless_inference.<a href="src/pydo/serverless_inference/client.py">inference_create_response</a>(...) -> CreateResponseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generate text responses from text prompts. This endpoint supports both streaming and non-streaming responses for supported text models.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.serverless_inference.inference_create_response(
    model="openai-gpt-oss-20b",
    input="What is the capital of France?",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — The model ID of the model you want to use. Get the model ID using `/v1/models` or on the available models page.
    
</dd>
</dl>

<dl>
<dd>

**input:** `CreateResponseRequestInput` — The prompt or input content you want the model to respond to. Can be a simple text string or an array of message objects for conversation context.
    
</dd>
</dl>

<dl>
<dd>

**max_output_tokens:** `typing.Optional[int]` — The maximum number of tokens to generate in the response.
    
</dd>
</dl>

<dl>
<dd>

**temperature:** `typing.Optional[float]` — A value between 0.0 and 2.0 to control randomness and creativity. Lower values like 0.2 make the output more focused and deterministic, while higher values like 0.8 make it more random.
    
</dd>
</dl>

<dl>
<dd>

**stream:** `typing.Optional[bool]` — Set to true to stream partial responses as Server-Sent Events.
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `typing.Optional[str]` — System-level instructions for the model. This sets the behavior and context for the response generation.
    
</dd>
</dl>

<dl>
<dd>

**top_p:** `typing.Optional[float]` — An alternative to sampling with temperature, called nucleus sampling, where the model considers the results of the tokens with top_p probability mass.
    
</dd>
</dl>

<dl>
<dd>

**stream_options:** `typing.Optional[CreateResponseRequestStreamOptions]` — Options for streaming response. Only set this when you set stream to true.
    
</dd>
</dl>

<dl>
<dd>

**tools:** `typing.Optional[typing.List[CreateResponseRequestToolsItem]]` — A list of tools the model may call.
    
</dd>
</dl>

<dl>
<dd>

**tool_choice:** `typing.Optional[CreateResponseRequestToolChoice]` — Controls which (if any) tool is called by the model.
    
</dd>
</dl>

<dl>
<dd>

**stop:** `typing.Optional[CreateResponseRequestStop]` — Up to 4 sequences where the API will stop generating further tokens.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, typing.Optional[str]]]` — Set of key-value pairs that can be attached to the request.
    
</dd>
</dl>

<dl>
<dd>

**user:** `typing.Optional[str]` — A unique identifier representing your end-user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.serverless_inference.<a href="src/pydo/serverless_inference/client.py">inference_create_async_invoke</a>(...) -> AsyncInvokeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generate Image, Audio, or Text-to-Speech Using fal Models. This endpoint starts an asynchronous job and returns a request_id. The job status is QUEUED initially. Use the request_id to poll for the result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment
from pydo.serverless_inference import AsyncInvokeRequestInput

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.serverless_inference.inference_create_async_invoke(
    model_id="fal-ai/flux/schnell",
    input=AsyncInvokeRequestInput(
        prompt="A futuristic city at sunset",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model_id:** `str` — The ID of the model to invoke asynchronously.
    
</dd>
</dl>

<dl>
<dd>

**input:** `AsyncInvokeRequestInput` 

The input parameters for the model invocation. Fields vary by model type.

For **image generation** models (e.g., `fal-ai/flux/schnell`, `fal-ai/fast-sdxl`), use `prompt` along with optional image parameters like `output_format`, `num_inference_steps`, `guidance_scale`, `num_images`, and `enable_safety_checker`.

For **audio generation** models (e.g., `fal-ai/stable-audio-25/text-to-audio`), use `prompt` along with `seconds_total` to control the duration.

For **text-to-speech** models (e.g., `fal-ai/elevenlabs/tts/multilingual-v2`), use `text` with the content you want converted to speech.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[AsyncInvokeRequestTagsItem]]` — An optional list of key-value tags to attach to the invocation request for tracking or categorization.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agent Inference
<details><summary><code>client.agent_inference.<a href="src/pydo/agent_inference/client.py">agent_inference_create_chat_completion</a>(...) -> ChatCompletionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a model response for the given chat conversation via a customer-provisioned
agent endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean, ChatMessage
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.agent_inference.agent_inference_create_chat_completion(
    agent=True,
    messages=[
        ChatMessage(
            role="system",
        )
    ],
    model="llama3-8b-instruct",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent:** `bool` — Must be set to true for agent-based completion behavior.
    
</dd>
</dl>

<dl>
<dd>

**request:** `ChatCompletionRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Batch Inference
<details><summary><code>client.batch_inference.<a href="src/pydo/batch_inference/client.py">inference_create_batch_file</a>(...) -> BatchFileCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a file record and returns a `file_id` plus a short-lived presigned `PUT` URL (typically valid for ~15 minutes). Upload the raw JSONL bytes to `upload_url` (see `PUT /{upload_path}`) before calling `POST /v1/batches`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.batch_inference.inference_create_batch_file(
    file_name="batch_requests.jsonl",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_name:** `str` — The file you plan to upload. Must end with `.jsonl` (case-insensitive) and contain one request per line in the schema expected by the target `provider`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.batch_inference.<a href="src/pydo/batch_inference/client.py">inference_upload_batch_file</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uploads the raw JSONL bytes to the presigned `upload_url` returned by `POST /v1/batches/files`.

**The URL is dynamic — do not construct it.** Use the `upload_url` value from the previous step verbatim. Its host, path, and query parameters are part of the short-lived (~15 minute) signature and change per request; the server and path shown here are illustrative. If the URL expires before the upload completes, create a new file intent and retry.

`POST /v1/batches` performs a `HEAD` check on the uploaded object and will reject the batch if this upload has not completed.

Send the raw JSONL bytes verbatim. Presigned PUT URLs are signature-sensitive to request headers — prefer `application/octet-stream` or omit `Content-Type` entirely. A custom value (for example `application/jsonl`) can cause signature mismatches unless the URL was signed for that exact header.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.batch_inference.inference_upload_batch_file()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.Union[bytes, typing.Iterator[bytes], typing.AsyncIterator[bytes]]` — Raw JSONL bytes — one request per line.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.batch_inference.<a href="src/pydo/batch_inference/client.py">inference_list_batches</a>(...) -> BatchListResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a cursor-paginated list of batch jobs, ordered newest first. Use `limit` to control page size and `after` to page forward using the `last_id` from the previous response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.batch_inference.inference_list_batches(
    after="7b2e9c1a-6f4d-4d9b-a0f1-5c4b7e2f8a12",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**after:** `typing.Optional[str]` — Cursor for pagination. Pass the `last_id` value from the previous response to fetch the next page. Omit for the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of batches to return per page.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[InferenceListBatchesRequestStatus]` — Optional filter restricting results to batches in the given lifecycle state.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.batch_inference.<a href="src/pydo/batch_inference/client.py">inference_create_batch</a>(...) -> Batch</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submits a batch job against a previously uploaded JSONL input file. The upload must have completed before this call; otherwise the request is rejected.

Supply a unique `request_id` to make the submission idempotent — retries with the same value return the existing job. When `provider` is `openai`, the `url` on each JSONL line must match `endpoint`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.batch_inference.inference_create_batch(
    file_id="a1b2c3d4-e5f6-4789-90ab-cdef12345678",
    provider="openai",
    endpoint="/v1/chat/completions",
    completion_window="24h",
    request_id="c7e3ad1e-20c3-4e47-9bf2-6f2a4d6a2f11",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file_id:** `str` — The `file_id` returned by `POST /v1/batches/files`.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `BatchCreateRequestProvider` — The inference provider whose JSONL schema the input file conforms to. `openai` follows the OpenAI Batch API input schema (`custom_id`, `method`, `url`, `body`); `anthropic` follows the Anthropic Message Batches JSONL conventions.
    
</dd>
</dl>

<dl>
<dd>

**completion_window:** `BatchCreateRequestCompletionWindow` — Time window in which the job must complete. Jobs that do not finish in time transition to `expired`.
    
</dd>
</dl>

<dl>
<dd>

**request_id:** `str` — Client-supplied idempotency key. Retries with the same value return the existing job instead of creating a duplicate.
    
</dd>
</dl>

<dl>
<dd>

**endpoint:** `typing.Optional[BatchCreateRequestEndpoint]` — Inference endpoint each request is dispatched to. **Required when `provider` is `openai` and must match the `url` on every JSONL line. Must be omitted when `provider` is `anthropic`.**
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, typing.Optional[str]]]` — Optional string-valued metadata to attach to the job.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.batch_inference.<a href="src/pydo/batch_inference/client.py">inference_get_batch</a>(...) -> Batch</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the current state of a batch job. Poll until `status` reaches a terminal value (`completed`, `failed`, `expired`, or `cancelled`).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.batch_inference.inference_get_batch(
    batch_id="0e9d1d35-3d1e-4d66-9a2f-8c7e0f6b3e21",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**batch_id:** `str` — The batch job identifier.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.batch_inference.<a href="src/pydo/batch_inference/client.py">inference_get_batch_results</a>(...) -> BatchResultsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns short-lived presigned download URLs for the output (and optional error sidecar) of a completed batch job. If results are not yet ready, the response sets `result_available: false` or returns `412 Precondition Failed`; in both cases, keep polling batch status and retry.

Download the artifacts soon after fetching — the URLs are short-lived. Result files themselves are retained for up to 30 days after the job completes, after which they are deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.batch_inference.inference_get_batch_results(
    batch_id="0e9d1d35-3d1e-4d66-9a2f-8c7e0f6b3e21",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**batch_id:** `str` — The batch job identifier.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.batch_inference.<a href="src/pydo/batch_inference/client.py">inference_cancel_batch</a>(...) -> Batch</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Requests cancellation of a batch job. The job transitions to `cancelling` and, once in-flight requests drain, to `cancelled`. Jobs already in a terminal state (`completed`, `failed`, `expired`, `cancelled`) cannot be cancelled and return `409 Conflict`. Cancellation is also rejected with `409 Conflict` while the job has not yet been submitted to the upstream provider — there is nothing to cancel until the provider batch id is assigned.

Partial results produced before cancellation remain available via `GET /v1/batches/{batch_id}/results`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from pydo import DigitalOcean
from pydo.environment import DigitalOceanEnvironment

client = DigitalOcean(
    token="<token>",
    environment=DigitalOceanEnvironment.PRODUCTION,
)

client.batch_inference.inference_cancel_batch(
    batch_id="0e9d1d35-3d1e-4d66-9a2f-8c7e0f6b3e21",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**batch_id:** `str` — The batch job identifier.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

