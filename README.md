# grafana-dashboards

Grafana dashboards for infrastructure supervision, built on the Zabbix data source plugin (`alexanderzobnin-zabbix-datasource`).

![validate](https://github.com/zakaria-bzioui/grafana-dashboards/actions/workflows/validate.yml/badge.svg)

## Dashboards
| File | Purpose |
|------|---------|
| `dashboards/linux-host-overview.json` | Per-host CPU, memory, disk, uptime, load and network, filtered by host group and host |

## Requirements
- Grafana 10 or newer
- Zabbix data source plugin, connected to a Zabbix 7.0 API user with read access
- Hosts linked to the stock `Linux by Zabbix agent` template (item names match its defaults)

## Import
Grafana > Dashboards > New > Import, upload the JSON, select your Zabbix data source.

## Provisioning
`provisioning/` holds a dashboard provider and a data source example (password read from an environment variable). Mount `dashboards/` at `/var/lib/grafana/dashboards`.

## Conventions
- Stable `uid` per dashboard, data source chosen at import (`${DS_ZABBIX}`).
- Thresholds: green below 70, orange from 70, red from 90.
- CI checks the JSON is valid and uids are unique.

## Status
Item filters follow the stock Linux template names. Adjust the regexes if your items are renamed.

## License
MIT
