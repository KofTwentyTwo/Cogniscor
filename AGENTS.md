# Cogniscor

Level: Everything

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/java.md`, `code/shell.md`.

## Commands

```bash
mvn clean package
```

## Map

`pom.xml` builds the Java tool in `src/`. `cogniscor.sh` launches the research workflow.

## Traps

Keep network lookups and model calls out of repeatable checks. Use sample company data.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
