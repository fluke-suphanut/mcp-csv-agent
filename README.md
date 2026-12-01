# mcp-csv-agent

> An MCP server that lets an AI client list, summarise, read and filter CSV files in a local `data/` folder.

## Overview

mcp-csv-agent is a small FastMCP server. An MCP client connects to it over HTTP and uses its tools, prompts and resources to work with the CSV files in the `data/` folder.

## Objectives

The project name in `pyproject.toml` is `workshop4-mcp-csv-agent`, so it was built for a workshop.
The repository does not name the workshop.

## Key Features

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
- Converts `NaN` values to `null` in the rows that `read_csv_rows` and `filter_csv` return, so that the results are valid JSON.

## Architecture

`server.py` creates one FastMCP app and registers three modules on it:

| Module | Registers |
|---|---|
| `src/tools/csv_tools.py` | The five tools |
| `src/prompts/analysis_prompts.py` | The two prompts |
| `src/resources/system_resources.py` | The two resources |

`src/utils/validation.py` holds the shared helpers: the path check (`get_safe_path`) and the `NaN` cleaner (`clean_nans`). The data folder is always `data/` at the project root, whatever the working directory is.

## System Workflow

```text
MCP client --HTTP--> server.py (FastMCP, port 8000)
  -> tool call -> get_safe_path(file_name) -> pandas.read_csv -> result as JSON
```

1. The MCP client calls a tool with a file name.
2. The tool resolves the name inside `data/` and rejects it if it resolves outside that folder or does not exist.
3. The tool reads the whole file with pandas and builds the result.
4. FastMCP returns the result to the client.

## Tech Stack

- Python 3.14, managed with uv
- FastMCP 2.14 or later
- pandas

## Quick Start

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

## Configuration

The server reads no environment variables.
The host and port are fixed in `server.py`. The data folder is fixed to `data/` in `src/utils/validation.py`.

## Usage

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

## Project Structure

The main files and folders:

```text
server.py                           FastMCP app and entry point
src/tools/csv_tools.py              MCP tools
src/prompts/analysis_prompts.py     MCP prompts (Thai text)
src/resources/system_resources.py   MCP resources
src/utils/validation.py             Path check and NaN cleaner
data/                               CSV files the server reads (two samples)
pyproject.toml, uv.lock             Dependencies
```

## Testing & Evaluation

The project has no tests.

## Deployment

There is no deployment setup; the server runs locally with `uv run server.py`.

## Monitoring & Observability

The server prints one startup line to standard output. It has no other logging, metrics or health endpoint.

## Security

- The server has no authentication and listens on all network interfaces.
- The tools pass each file name through `get_safe_path`, which rejects names that resolve outside `data/`.
- The `csv://schema/{filename}` resource does not use the path check. A code comment notes this.
- The path check compares strings by prefix, so a sibling folder whose name starts with `data` passes it.
- `filter_csv` evaluates the query with the pandas Python engine. Do not expose it to untrusted users.

## Troubleshooting

- **A tool says the file is not found:** the file must be directly in `data/`, not in a subfolder. `list_csv_files` shows the names the server can see.
- **`get_unique_values` raises a `ValueError`:** the column name does not exist in the file. Column names are case-sensitive.
- **`filter_csv` raises `Query Error`:** pandas could not parse the query. Quote string values, for example `Region == 'North'`.
- **The client cannot connect:** check that the server is running and that the client uses `http://localhost:8000/mcp`.

## Known Limitations

- Every call reads the whole file into memory. `filter_csv` and `get_unique_values` have no row limit.
- `list_csv_files` does not look in subfolders of `data/`.
- The tools accept optional `sessionId`, `action`, `chatInput` and `toolCallId` parameters, but the code ignores them.
- The host and port are fixed in `server.py`.
- `python-dotenv` is a dependency, but the code does not use it.
- `summarize_csv` does not convert `NaN` values in its `head` and `describe` output.

## Contributing

This is a workshop project. Open an issue to report a bug or suggest a change.

## Documentation

- This README is the only documentation.
- Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository has no licence file, so default copyright applies.
Maintained by fluke-suphanut.
