# Swap Widget Dimension

A tool that swaps the field used by one item on a Sisense chart widget panel, such as
the dimension on a bar chart's category axis or a measure on its values panel, without
opening the widget editor.

Built to be safe to run without a developer involved:

- Previews every change before making it.
- Backs up the widget it touches, so a single command undoes the run if needed.
- Never touches any panel, field, or widget other than the one targeted.

## Quick start

1. Install the requirements (see [Setup](#setup) below).
2. If `config.yaml` doesn't already exist, create it from the example first:
   ```bash
   cp config.example.yaml config.yaml
   ```
   Then open `config.yaml` in a text editor and fill in the Sisense domain, API token,
   and the widget to change (see [Configuration](#configuration)).
3. Check the widget's current panel structure, without changing anything:
   ```bash
   python swap_widget_dimension.py --show
   ```
4. Preview what the swap would do:
   ```bash
   python swap_widget_dimension.py
   ```
5. Apply it, then check the result in Sisense:
   ```bash
   python swap_widget_dimension.py --apply
   ```
6. If the result isn't right, undo it:
   ```bash
   python swap_widget_dimension.py --undo
   ```

The rest of this document explains each step, and the options available, in more
detail.

## How a chart widget stores its fields

A Sisense chart widget's configuration lives under `metadata.panels`, a list of panel
objects. For a bar chart, the panel named `categories` holds the dimension shown on the
category axis, and the panel named `values` holds the measures. Each panel has an
`items` list, and each item carries a `jaql` object identifying one field, with `table`,
`column`, and `dim` keys (`dim` in the form `[Table.Column]`), plus a `title` and other
fields, such as `datatype` or `agg`, that vary by field type.

Panel names and item order can differ by widget type and by how a chart was originally
built, so it's worth confirming the structure on the specific widget being changed
rather than assuming it. `python swap_widget_dimension.py --show` prints a widget's
current panels for exactly this purpose, before anything is changed.

## Requirements

- Python 3.10 or later.
- [pySisense](https://github.com/sisense/pysisense), installed from the `dev` branch -
  see [Setup](#setup). `get_widget_by_id`, `update_widget`, and `find_widgets_by_type`
  are not yet in the release on PyPI.
- A Sisense API token. Only a dashboard's owner can write to its widgets; see
  [Admin access](#admin-access) for what happens when the token's user doesn't own the
  widget being changed.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate      # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Configuration

If `config.yaml` doesn't already exist, create it from the example file first:

```bash
cp config.example.yaml config.yaml
```

Then edit it:

```yaml
sisense:
  domain: https://your-instance.sisense.com
  token: YOUR_API_TOKEN_HERE
  is_ssl: true

widget:
  dashboard_id: YOUR_DASHBOARD_ID
  widget_id: YOUR_WIDGET_ID

dimension:
  table: Commerce
  column: Region
  title: Region
```

| Field | What to put here |
| --- | --- |
| `sisense.domain`, `sisense.token`, `sisense.is_ssl` | Connection details for the Sisense instance. |
| `widget.dashboard_id`, `widget.widget_id` | The widget to change. Both can be overridden for a single run with `--dashboard-id` and `--widget-id`. |
| `widget.admin_access` | Left unset by default, which auto-detects the right setting; see [Admin access](#admin-access). Set to `true` or `false`, or pass `--admin-access`/`--no-admin-access`, only to skip that auto-detection. |
| `dimension.panel` | The `metadata.panels` entry to change: `categories` for a bar chart's category axis, `values` for its measures. Defaults to `categories` if unset. Can be overridden with `--panel`. |
| `dimension.table`, `dimension.column`, `dimension.title` | The new field to apply. `table` and `column` identify it; `title` is the label shown on the widget and defaults to `column` when omitted. All three can be overridden with `--table`, `--column`, and `--title`. |

**`config.yaml` contains a real credential once filled in.** Treat it like a password -
don't email it, message it, or commit it anywhere. When sharing this tool with someone
else, share `config.example.yaml` (which has no real credentials in it), not the
filled-in `config.yaml`.

## Usage

```bash
# Inspect the widget's current panels before changing anything
python swap_widget_dimension.py --show

# Preview the change without writing it
python swap_widget_dimension.py

# Apply the change
python swap_widget_dimension.py --apply

# If the result is not correct, revert to the widget's prior state
python swap_widget_dimension.py --undo
```

A widget with more than one item on the panel being changed, such as a grouped bar
chart with two category dimensions, needs `--match-column` to identify which one to
replace:

```bash
python swap_widget_dimension.py --apply --match-column Category
```

Run `python swap_widget_dimension.py --help` to see every available option.

### Worked example: swapping a measure from Revenue to Cost

A dashboard can have two versions of the same bar chart widget that differ only in
their `values` panel, one totaling `Commerce.Revenue`, the other `Commerce.Cost`.
Pointing the script at the Revenue widget and targeting the `values` panel swaps it to
Cost, keeping its sum aggregation intact:

```bash
python swap_widget_dimension.py \
  --dashboard-id YOUR_DASHBOARD_ID --widget-id YOUR_WIDGET_ID \
  --panel values --table Commerce --column Cost --title "Total Cost" \
  --apply
```

`table`, `column`, `dim`, `columnTitle`, `tableTitle`, and `title` all change to match
the new field; `datatype` and the existing aggregation in `agg` carry over unchanged.

## Admin access

Whether a widget fetch needs `adminAccess=true` depends on ownership, not the Sisense
version. `get_widget_by_id` can fail with a schema validation error mentioning
`adminAccess`, on Sisense instances that reject the parameter outright, or with a
permission error, on instances that require it for a widget the API token's user
doesn't own. Rather than have the caller guess which applies, the script tries without
admin access first, and only retries with admin access if that fails. It also prints a
line identifying the token's user and whether that user owns the widget, so the reason
either attempt succeeded is visible. `--admin-access` and `--no-admin-access` are still
available to force one path and skip the auto-detection.

## Full option reference

```
usage: swap_widget_dimension.py [-h] [--config FILE] [--dashboard-id ID]
                                [--widget-id ID] [--panel PANEL]
                                [--table TABLE] [--column COLUMN]
                                [--title TITLE] [--match-column COLUMN]
                                [--show] [--apply] [--undo]
                                [--backup-file FILE] [--admin-access |
                                --no-admin-access]

Swap the field used by one item on a Sisense chart widget panel.

options:
  -h, --help            show this help message and exit
  --config FILE         Path to config.yaml.
  --dashboard-id ID     Overrides widget.dashboard_id from config.yaml.
  --widget-id ID        Overrides widget.widget_id from config.yaml.
  --panel PANEL         Name of the metadata.panels entry to change, for
                        example categories (a bar chart's category axis) or
                        values (its measures). Overrides dimension.panel from
                        config.yaml. Defaults to 'categories' if neither is
                        set.
  --table TABLE         Overrides dimension.table from config.yaml.
  --column COLUMN       Overrides dimension.column from config.yaml.
  --title TITLE         Overrides dimension.title from config.yaml.
  --match-column COLUMN
                        Column name of the item to replace within --panel, if
                        it has more than one item. Defaults to the first item.
  --show                Print the widget's current metadata.panels and exit.
                        Use this to confirm panel names and item order before
                        swapping anything.
  --apply               Write the change to Sisense. Without this flag, only a
                        preview is printed.
  --undo                Restore the widget to the state recorded in --backup-
                        file, then exit.
  --backup-file FILE    Where the widget's prior state is saved before a
                        change, and read back from during --undo.
  --admin-access        Always fetch with adminAccess=true, skipping auto-
                        detection. Needed when the API token's user does not
                        own the widget.
  --no-admin-access     Always fetch without adminAccess=true, skipping auto-
                        detection. Needed on Sisense instances that reject
                        adminAccess as an unrecognized query parameter.
```

## Troubleshooting

**The tool reports `config.yaml` is missing**
Follow [Configuration](#configuration): `config.example.yaml` likely hasn't been
copied to `config.yaml` yet.

**`get_widget_by_id` fails with a schema validation error mentioning `adminAccess`**
See [Admin access](#admin-access). Pass `--no-admin-access`, or set
`widget.admin_access: false` in `config.yaml`.

**A widget update seems to succeed but nothing changed**
Run `python swap_widget_dimension.py --show` again to confirm the widget's actual
current state, rather than assuming success or failure from the command's own output
alone.

**Reverting a change**
Run `python swap_widget_dimension.py --undo`. It restores the widget from
`widget_backup.json`, the file written just before the most recent applied change.
