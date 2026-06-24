# DScript Wiki

DScript is an open-source, object-oriented, JavaScript-like scripting language implemented in C#. It compiles source to bytecode and executes on a stack-based virtual machine.

## Contents

| Page | Description |
|---|---|
| [Engine](Engine) | Core engine API — creating, configuring, and running scripts |
| [Language](Language) | Full language reference — syntax, types, operators, control flow |
| [Standard-Library](Standard-Library) | DScript.Extras module reference (`console`, `Math`, `fs`, `http`, …) |
| [REPL](REPL) | Interactive read-eval-print loop |
| [Resource-Limits](Resource-Limits) | Timeouts, instruction limits, and `ScriptTimeoutException` |
| [Permissions](Permissions) | Sandboxing with `EnginePermissions` |
| [Host-Objects](Host-Objects) | Exposing C# objects to scripts with `SetGlobal` |
| [Modules](Modules) | `require`, `import`, `module`, `exports`, `__filename`, `__dirname` |
| [Debugger](Debugger) | Step debugger and breakpoint API |
| [Profiler](Profiler) | CPU profiling with V8-compatible `.cpuprofile` output |
| [Bytecode](Bytecode) | Compiling, serialising, and reloading bytecode |
| [JIT](JIT) | Optional JIT compilation of hot chunks; Reflection.Emit and no-reflection back-ends |

## Quick start

```csharp
using DScript;
using DScript.Extras;

var engine = new ScriptEngine();
new EngineFunctionLoader().RegisterFunctions(engine);

engine.Execute("var result = 6 * 7;");
Console.WriteLine(engine.Root.GetParameter("result").Int); // 42
```

```
dotnet add package DScript
dotnet add package DScript.Extras
```
