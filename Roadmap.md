We have some unsupported features, and here are some plans/ideas for them.

| Ruby construct | Note |
|----------------|------|
| Singleton class definition | `<<self` will be supported |
| Class variable | Not supported yet |

| RBS constructs | Note |
|----------------|------|
| Interface declaration | You can use `# @rbs!` |
| Type alias declaration | You can use `# @rbs!` |
| Overload level annotation | Not supported yet |
| Class/module alias | Not supported yet |

| Editor features | Note |
|-----------------|------|
| Syntax highlighting | Custom syntax highlighting for annotations will be helpful. |
| Jump to definition from annotation comment | No jump from annotations works. |
| Error reporting | The syntax/semantics errors are reported on generated RBS files. |
| Completion | No completion for syntax nor type names. |
