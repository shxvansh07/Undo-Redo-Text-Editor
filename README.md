<img src="docs/cover.png" width="100%" alt="Undo / Redo Text Editor">

# Undo / Redo Text Editor

A Python desktop editor for exploring two design questions. How should a document remember edits when its history branches? How does the choice of text buffer change the cost of inserting and deleting text?

[Launch](#launch) · [Test suite](tests/) · [Benchmark data](benchmarks/results.json) · [Project report](PROJECT_REPORT.md)

## Launch

Use Python 3 with Tkinter and an available graphical display. The first command opens a small window to verify Tk support. Close it before starting the editor.

```bash
python3 -m tkinter
python3 main.py
```

**Try branching history.** Type a line, make another edit, undo it, then type something different. Inspect [the undo tree](models/undo_tree.py) to see how the model represents alternate edit paths.

## Inside the editor

| Component | Responsibility |
| --- | --- |
| [Commands](models/commands.py) | Represent reversible editing operations. |
| [Document](models/document.py) | Coordinate text storage, editing and history. |
| [Buffers](models/buffer.py) | Implement string, gap buffer, piece table and rope storage behind a common interface. |
| [Search](models/search.py) | Handle text search and replacement. |
| [Controller](controllers/editor_controller.py) | Connect Tkinter events to document operations. |

## Check behaviour and performance

```bash
python3 run_tests.py
```

The [runner](run_tests.py) exercises edits, search, history and buffer implementations. The [benchmark driver](benchmarks/benchmark_buffers.py) compares workloads including sequential inserts, prepends and random inserts. Compare implementations within the same workload because the operation counts differ.

## Credits

This fork builds on [kommsiee’s original project](https://github.com/kommsiee/Undo-Redo-Text-Editor). My contribution covers the MVC refactor, reversible commands, interchangeable buffers, search and replacement, and the test suite.
