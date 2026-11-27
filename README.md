# mcp-csv-agent

![mcp-csv-agent banner](docs/banner.png)

An MCP server that lets an AI client list, summarise, read and filter CSV files in a local `data/` folder.

Portfolio: https://suphanut.pages.dev

## What it does

- Exposes five MCP tools:
  - `list_csv_files`: lists the `.csv` files in `data/`.
  - `summarize_csv`: returns the row count, column names, the first five rows and numeric column statistics.
  - `read_csv_rows`: returns rows from an `offset`, `limit` rows at a time (default 10).
  - `get_unique_values`: returns the distinct non-empty values of one column.
  - `filter_csv`: filters rows with a pandas query string, such as `Score > 80`.
- Exposes two MCP prompts, written in Thai:
  - `analyze_monthly_report(filename)`: asks the model to total sales, find trends and anomalies, and answer in a Markdown table.
  - `debug_csv_format`: asks the model to check a CSV file's structure and missing columns.
- Exposes two MCP resources:
  - `config://app-version`: the app version string.
  - `csv://schema/{filename}`: the header line of a CSV file.
- Rejects file names that resolve outside `data/` in the tools.
- Converts `NaN` values to `null` so that results are valid JSON.

## Why

The project name in `pyproject.toml` is `workshop4-mcp-csv-agent`, so it was built for a workshop.
The repository does not name the workshop.

## Tech stack

- Python 3.14, managed with uv
- FastMCP 2.14 or later
- pandas

## How to run

The server reads no environment variables.

1. Install the dependencies:

   ```bash
   uv sync
   ```

2. Put your CSV files in the `data/` folder.
3. Start the server:

   ```bash
   uv run server.py
   ```

   The server uses the FastMCP HTTP transport on `0.0.0.0`, port 8000.
4. Connect an MCP client to `http://localhost:8000/mcp`, the default FastMCP HTTP path.

## Example

The `data/` folder has two sample files:

- `sales_sample.csv`: columns `Date`, `Region`, `Product`, `Quantity`, `UnitPrice` and `SalesPerson`.
- `students_scores.csv`: columns `StudentId`, `Name`, `Subject` and `Score`.

To find large orders in one region, an MCP client calls `filter_csv` with these arguments:

```json
{
  "file_name": "sales_sample.csv",
  "query": "Region == 'North' and Quantity > 5"
}
```

The tool returns the matching rows as a list of JSON objects.
To list the subjects in the scores file, call `get_unique_values` with
`"file_name": "students_scores.csv"` and `"column_name": "Subject"`.

## Limits

- The server has no authentication and listens on all network interfaces.
- The `csv://schema/{filename}` resource does not use the path check. A code comment notes this.
- The path check compares strings by prefix, so a sibling folder whose name starts with `data` passes it.
- `filter_csv` evaluates the query with the pandas Python engine. Do not expose it to untrusted users.
- Every call reads the whole file into memory. `filter_csv` and `get_unique_values` have no row limit.
- `list_csv_files` does not look in subfolders of `data/`.
- The tools accept optional `sessionId`, `action`, `chatInput` and `toolCallId` parameters, but the code ignores them.
- The host and port are fixed in `server.py`.
- `python-dotenv` is a dependency, but the code does not use it.
- The project has no tests.

## Licence

This repository has no licence file, so default copyright applies.
