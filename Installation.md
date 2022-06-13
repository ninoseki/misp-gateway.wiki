## Requirements

- Python 3.9+
- Poetry

## Setup

```
git clone https://github.com/ninoseki/misp-gateway
cd misp-gateway
poetry install
```

## Configuration

Configuration can be done via environment variables, or in a `.env` file.

Also you can overwrite the configuration via HTTP header. 

| Name            | Desc.                        | Default          | Header              |
|-----------------|------------------------------|------------------|---------------------|
| MISP_URL        | MISP URL                     | http://localhost | `x-misp-url`        |
| MISP_API_KEY    | MISP API key                 |                  | `authorization`     |
| MISP_VERIFY_SSL | Whether to verify SSL or not | True             | `x-misp-verify-ssl` |
