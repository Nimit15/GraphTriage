# GraphTriage

A test fails because a user record is missing its income field. Which function should you inspect first? Which other tests cover it? And if an earlier incident suggested a fix, is that advice still current?

GraphTriage uses FalkorDB to answer those questions in a small Python sandbox. You can inspect the relationships behind each answer.

![GraphTriage incident investigation flow](architecture-flow.svg)

[Run the example](#run-the-example) · [Architecture](docs/ARCHITECTURE.md) · [Usage](docs/USAGE.md) · [Security](docs/SECURITY.md)

## Run the example

Use Python 3.11+, an activated virtual environment and a disposable local database. The demo writes to `graphtriage_demo` and `graphtriage_demo_memory`. Use a fresh instance so existing data stays separate.

```sh
docker run -d --name graphtriage-db -p 127.0.0.1:6379:6379 -p 127.0.0.1:3000:3000 falkordb/falkordb:latest
python -m pip install -r requirements.txt
```

Copy [.env.example](.env.example) to `.env` and use the local database at `127.0.0.1:6379`. Keep credentials out of version control. Once the database is ready, run

```sh
python scripts/run_live_demo.py
```

The [demo](scripts/run_live_demo.py) deliberately investigates `test_incident_process_user_data_missing_income`. A failure in the [sandbox test](sandbox_service/test_failing_incident.py) is part of the example.

## Follow the evidence

Open [FalkorDB Browser](http://localhost:3000), select `graphtriage_demo` and run

```cypher
MATCH (t:Test)-[:COVERS]->(f:Function {name: 'process_user_data'})
RETURN t.name, t.status, t.module
```

Compare the rows with the impact report from the [resolver](src/core/incident_resolver.py). The demo seeds modules, functions and test coverage from a synthetic inventory. It does not infer `CALLS` edges from arbitrary Python source, so missing relationships limit how far a trace can go.

## When yesterday’s fix expires

An incident records what happened. A semantic fact records what the team believed at the time. The [memory layer](src/core/temporal_memory.py) can supersede that fact while preserving its history. A playbook stores steps that might help the next time a similar fault appears.

![How GraphTriage retains and supersedes facts](temporal-memory-lifecycle.svg)

## Recorded timings

| Operation | Median | Mean |
|---|---:|---:|
| Failure path across multiple queries | 55.5 ms | 63.2 ms |
| Blast radius | 29.2 ms | 29.2 ms |
| Temporal memory | 235.4 ms | 241.5 ms |
| End to end | 2.78 s | 2.99 s |

The [original record](benchmark_results.json) omits hardware details. Its comparison of 5 targeted tests with 50 total tests illustrates test selection only. It does not measure elapsed time saved.

```sh
python -m pytest tests/test_incident_resolver.py tests/test_temporal_memory.py -v
```

## AI-use disclosure

AI coding tools assisted with implementation, debugging and documentation. The project owner reviewed the implementation and ran the local test suite.

## License

MIT. See [LICENSE](./LICENSE).
