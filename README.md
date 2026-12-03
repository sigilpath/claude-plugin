# SigilPath plugin for Claude

Check NICE CXone **Desktop Studio** scripts from Claude before you import or
deploy them: structure validation, flow-bug review, and a coding-standards
check, run by the SigilPath checking service.

The plugin itself is in [`sigilpath/`](sigilpath/). Its
[README](sigilpath/README.md) explains what it checks, what it sends, and
where.

## Install in Claude Code

```
/plugin install sigilpath --marketplace sigilpath/claude-plugin
```

## License

MIT. See [LICENSE](LICENSE). The license covers the files in this repository,
not the hosted SigilPath service.
