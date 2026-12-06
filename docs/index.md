<h1 align="center"><a href="https://github.com/webysther/jellyfin-sdk-python" target="_blank">Jellyfin SDK for Python</a></h1>

> **⚠️ Archived (December 2026).** This project is no longer maintained. It targets Jellyfin 10.10 and 10.11 only and has no bindings for Jellyfin 12.x.
>
> Alternatives:
>
> - [jellyfin-apiclient-python](https://github.com/jellyfin/jellyfin-apiclient-python): official and actively maintained.
> - [aiojellyfin](https://pypi.org/project/aiojellyfin/): async client.
> - Typed bindings: save your server's OpenAPI spec (`https://<your-server>/api-docs/openapi.json`) as `specs/openapi_<version>.json` and run [`build.sh`](https://github.com/webysther/jellyfin-sdk-python/blob/main/build.sh) with the [templates](https://github.com/webysther/jellyfin-sdk-python/tree/main/templates) from the repository.

---

A High-level Wrapper for OpenAPI Generated Bindings for Jellyfin API.

```sh
pip install jellyfin-sdk
```

```python
import jellyfin

api = jellyfin.api('https://jellyfin.example.com', 'API_TOKEN')

print(api.system.info.version, api.system.info.server_name)
```

- <a href="https://github.com/webysther/jellyfin-sdk-python#usage" target="_blank">Usage</a>
- [SDK Reference](./sdk.md)
- [Jellyfin API 10.10](./api_10_10/README.md) (Stable)
- [Jellyfin API 10.11](./api_10_11/README.md) (Stable)