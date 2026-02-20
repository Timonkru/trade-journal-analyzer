# Trade Journal Analyzer (Python)

Python CLI tool that analyzes trade history from CSV exports (MT5, cTrader) and generates an HTML report with performance statistics, equity curve and weekday/symbol breakdowns.

## Features

- **Auto-Detect CSV Format** - Supports MT5, cTrader and custom CSV formats with tab, semicolon or comma delimiters
- **Performance Statistics** - Win rate, profit factor, net profit, max drawdown, average win/loss, streaks
- **Equity Curve Chart** - Visual equity curve with fill
- **P/L Distribution** - Bar chart of profit/loss per trade
- **Weekday Analysis** - Performance breakdown by day of the week
- **Symbol Analysis** - Performance breakdown by trading instrument
- **Dark-Themed HTML Report** - Self-contained HTML report with embedded charts

## Requirements

```
pip install matplotlib
```

## Usage

```bash
python trade_journal_analyzer.py trades.csv
python trade_journal_analyzer.py trades.csv --output report.html
python trade_journal_analyzer.py trades.csv --balance 50000
```

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| file | (required) | Path to CSV file with trade history |
| --output, -o | trade_report.html | Output HTML file path |
| --balance, -b | 10000 | Initial account balance |

## CSV Format

The tool auto-detects columns. Expected headers include:

- `Ticket`/`Order`/`ID` - Trade identifier
- `Symbol`/`Instrument` - Trading instrument
- `Type`/`Direction` - Buy/Sell
- `Open Time`/`Close Time` - Trade timestamps
- `Open Price`/`Close Price` - Entry and exit prices
- `Volume`/`Lots` - Position size
- `Profit`/`Net Profit` - Trade result

## License

MIT License - Free to use, modify and distribute.

## Author

[KruegerAlgorithms](https://kruegeralgorithms.com)
