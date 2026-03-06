# Codebase Evaluation: OpenBook

**Date**: 2026-03-06
**Evaluator**: Claude (automated review)
**Codebase**: OpenBook — Real-Time Crypto Order Book GUI

## Overview

OpenBook is a real-time Binance Futures order book visualization desktop app built in Rust. It streams depth and trade data over WebSocket, renders a Bookmap-style depth heatmap, and provides dockable analytics panes (order book, trade tape, market impact estimator, Fill:Kill analysis).

**Tech stack**: Rust + eframe/egui + tokio + tokio-tungstenite

**Stats**: ~7,700 lines of Rust across 5 source files + 5 test files. 72 tests, all passing. Zero clippy warnings.

## Architecture

```
src/
├── main.rs       (673 lines)  Entry point, WS orchestration, snapshot sync, reconnect
├── models.rs     (897 lines)  Core data models (OrderBook, depth/trade history, shared state)
├── ui.rs         (3689 lines) egui/eframe UI, pane rendering, heatmap, snapshot cloning
├── micro.rs      (650 lines)  Fill:Kill burst logic, rolling KPIs, cumulative series
└── workspace.rs  (476 lines)  Dock layout tree, pane definitions, profile persistence
```

Data flow:
```
Binance WS/REST -> background tokio thread -> Arc<Mutex<SharedState>> -> UI snapshot clone -> pane rendering
```

## Strengths

1. **Clean architecture**: Well-separated modules with clear responsibilities
2. **Robust order book sync**: Correct Binance snapshot-bridge-contiguous update pipeline with desync detection and auto-reconnect
3. **Sophisticated domain logic**: Fill:Kill burst detection with pre-burst resting liquidity comparison, rolling-window cumulative tracking
4. **Efficient depth heatmap**: Checkpoint+delta model with memory budgeting prevents unbounded growth
5. **Good test coverage**: 72 tests covering core logic, edge cases (NaN, empty books, boundary conditions)
6. **Zero clippy warnings**: Clean linter output

## Areas for Improvement

1. **`ui.rs` monolith** (3,689 lines): Should be split into heatmap, panes, picker, layout sub-modules
2. **`SharedState` bloat**: 25+ fields mixing live data, snapshot caches, and connection metadata
3. **Mutex contention risk**: Single `Arc<Mutex<SharedState>>` locked by both WS loop and UI thread
4. **Runtime per connection**: Each WS/ticker task creates a new `tokio::runtime::Runtime`; a shared runtime would be lighter
5. **No structured logging**: Errors via `eprintln!` and status strings; no `tracing`/`log` integration
6. **Memory concerns**: Acknowledged ~600MB on active markets; 160MB depth history budget + frequent checkpoints
7. **Hardcoded config**: API URLs, default symbol, burst parameters all inline constants
8. **No CI/CD**: No GitHub Actions, no automated lint/test checks
9. **Dead parameter**: `_bucket_size` in `ws_loop` is unused

## Quality Summary

| Category | Rating | Notes |
|----------|--------|-------|
| Architecture | Good | Clean module separation, sound data flow |
| Correctness | Strong | Proper Binance sync protocol, careful NaN/edge handling |
| Test Coverage | Good | 72 tests on core logic |
| Performance | Moderate | Known memory issues; mutex contention risk |
| Code Hygiene | Good | Zero clippy warnings, consistent style |
| Documentation | Good | Thorough README with architecture diagram |
| Maintainability | Moderate | `ui.rs` monolith hurts readability |
| Error Handling | Needs Work | No structured logging |
| CI/CD | Missing | No automated checks |

## Verdict

A well-built, domain-specific tool with solid Rust fundamentals. The order book sync logic and Fill:Kill analytics show strong domain knowledge. Main technical debt is the UI monolith and memory management — both addressable without architectural changes. For a solo-developer project, code quality is above average.
