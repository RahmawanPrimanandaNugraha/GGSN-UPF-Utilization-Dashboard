# GGSN / UPF Utilization Dashboard

This repository contains four sanitized Grafana dashboards for monitoring GGSN and UPF utilization. The dashboards use synthetic placeholders and must be adapted to the local ClickHouse data model before production use.

## Dashboards

- `dashboards/ggsn_upf_throughput_utilization.json` - overall GGSN/UPF throughput and utilization, including site, node, source, and occupancy views.
- `dashboards/ggsn_upf_per_service_apn.json` - utilization analysis grouped by synthetic service/APN names.
- `dashboards/ggsn_upf_per_gi_lan.json` - utilization analysis grouped by synthetic GI-LAN groups.
- `dashboards/ggsn_upf_weekly_peak.json` - weekly peak monitoring across the most recent synthetic reporting days.

The dashboards share the ClickHouse datasource contract and use the same placeholder source concepts. They can be imported independently or as a group and should be mapped consistently.

## Requirements

- Grafana with the ClickHouse datasource plugin.
- A Grafana datasource variable named `DS_CLICKHOUSE` that references the local ClickHouse datasource.
- Network and ClickHouse access configured only in Grafana datasource settings; do not embed endpoints or credentials in dashboard JSON.

## Placeholder data mapping

Replace the synthetic table references and values while preserving the dashboard structure:

- `example_db.ggsn_source_a_hourly`
- `example_db.ggsn_source_b_hourly`
- `example_db.upf_source_a_hourly`

Expected placeholder source names include `source_a`, `source_b`, and the matching source variable. The dashboards also contain synthetic identifiers such as `NODE_01`, `SITE_01`, `GROUP_01`, and `SERVICE_01`. Replace these with real mapped values, not as literal production credentials or organization names.

## Variables and import

The dashboard variables include `DS_CLICKHOUSE`, plus `site`, `node`, `source`, and the weekly day variables `d7` through `d1` where applicable. Configure the variables after import to match real ClickHouse data.

Synthetic data and placeholder tables must be replaced before operational use. Queries, panel names, and identifiers in the JSON are preserved from the sanitized source package.
