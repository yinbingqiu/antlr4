# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

ANTLR 4 is a parser generator written in Java (Maven multi-module project). It generates parsers/lexers for 10 target languages. See `README.md` and `doc/building-antlr.md` for full details.

### Prerequisites

- **Java 11+** (JDK) — required for all builds and tests
- **Maven 3.8+** — primary build system (`sudo apt-get install -y maven` if missing)

### Key commands

| Task | Command |
|---|---|
| Full build (no tests) | `export MAVEN_OPTS="-Xmx1G" && mvn install -DskipTests` |
| Tool unit tests | `cd tool-testsuite && mvn test` |
| Java runtime tests | `cd runtime-testsuite && mvn -Dtest='java.**' test` |
| JS lint | `cd runtime/JavaScript && npm run lint` |
| JS build | `cd runtime/JavaScript && npm run build` |
| JS tests | `cd runtime/JavaScript && npm test` |
| Run ANTLR on a grammar | `java -jar ~/.m2/repository/org/antlr/antlr4/4.13.2-SNAPSHOT/antlr4-4.13.2-SNAPSHOT-complete.jar <grammar>.g4` |

### Non-obvious caveats

- **Always set `MAVEN_OPTS="-Xmx1G"`** on Linux before running Maven. Builds will OOM without it.
- **Run `mvn install -DskipTests` before running any tests.** The project has a self-dependency (ANTLR is written in itself), so test modules need the tool jar in the local Maven cache (`~/.m2/repository`). Without it, you'll get `Could not find artifact org.antlr:antlr4-maven-plugin` errors.
- The `runtime-testsuite` can run tests per-target (e.g. `mvn -Dtest='python3.**' test`), but each target requires its language runtime installed. Java target tests work with just the JDK.
- The JavaScript runtime lives in `runtime/JavaScript/` and uses npm. Run `npm install` there before lint/build/test.
- Commits require DCO sign-off: use `git commit -s -m "message"`.
