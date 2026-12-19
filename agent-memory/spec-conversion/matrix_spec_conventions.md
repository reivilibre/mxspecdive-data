---
tags:
- matrix_spec
- msc_conversion
---
Every data/api/client-server/<name>.yaml is included in a page via `{{% http-api spec="client-server" api="<name>" %}}` inside a content/*.md file; a new api file must be added to the shortcode of the most fitting existing module (e.g. account_data.md) or it is never rendered. Note the api name is the filename without .yaml (account-data.yaml -> api="account-data", device-account-data.yaml -> api="device-account-data").