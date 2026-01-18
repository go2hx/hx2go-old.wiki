# Architecture of hx2go
The hx2go compiler is built in "layers" where the AST will pass through each layer.

## Compiler
### Layers / Responsibilities
- PlatformConfig: The Init.hx file configures the Haxe compiler to be used with hx2go, please refer to the [haxe documentation](https://api.haxe.org/haxe/macro/PlatformConfig.html)
- Parsing: We use .dump files produced by the Haxe Compiler to reconstruct the AST, this AST has already been through DCE and the Haxe Analyser. The parsing has two parts to it: RecordParser and ExprParser.
    - RecordParser: This parses the actual .dump file with all of its fields.
    - ExprParser: Turns the expressions contained within the .dump file into the actual AST.
- Preprocessor: The intent with the preprocessor is to ensure the AST is structurally sound: statements cannot be used expressions and expression cannot be used as statements. The preprocessor uses various strategies to transform the AST to achieve this goal, with some additional steps being done to ensure the AST remains semantically correct. In rare cases some additional processing may be done if it relies upon having access to the original AST (but again, this is very rare and *should* be avoided).
- Transformer: The transformer's goal is to process the AST and apply general transformations like: renaming, try/catch, converting types, etc.
- Translator: The translator will convert the final Haxe AST (which has been transformed to be directly compatible with Go) into Go source code. A rule of thumb is to **never** do any kind of transformations inside of the translation stage.
- Write: the final stringified AST is written.

### Module
All passes are contained and ran inside of a module, a module contain some metadata (imports, main class, etc), the passes and the context.

### Context
The context contains a cache of these modules as modules are compiled recursively, for example:
- You try to compile `Main`.
- `Main` requires `String` and `Array`.
- `String` has no dependencies.
- `String` is built.
- `Array` requires `Iterator`.
- `Iterator` has no dependencies.
- `Iterator` is built.
- `Array` is built.

### Diagram
For your convenience we have provided a diagram of the architecture:
```mermaid
graph TD
    Start[.dump files from Haxe Compiler] --> PC[PlatformConfig]
    PC --> Parse[Parsing Layer]
    
    Parse --> RP[RecordParser<br/>Parse .dump file fields]
    Parse --> EP[ExprParser<br/>Build AST from expressions]
    
    RP --> Pre[Preprocessor]
    EP --> Pre
    
    Pre --> Trans[Transformer]
    Trans --> Transl[Translator]
    Transl --> Write[Write Go Files]
    
    subgraph Legend
        L1[PlatformConfig: Configure Haxe compiler]
        L2[Preprocessor: Ensure structural soundness]
        L3[Transformer: Renaming, try/catch, type conversion]
        L4[Translator: Convert AST to Go source]
    end
    
    subgraph Module
        M[Module contains:]
        M --> Meta[Metadata]
        M --> Passes[All Passes]
        M --> Ctx[Context with Module Cache]
    end
    
    Write --> Output[Go Source Code]
    
    style Start fill:#4a90e2,stroke:#333,stroke-width:3px,color:#fff
    style PC fill:#4a90e2,stroke:#333,stroke-width:3px,color:#fff
    style Parse fill:#f5a623,stroke:#333,stroke-width:3px,color:#000
    style RP fill:#f5a623,stroke:#333,stroke-width:3px,color:#000
    style EP fill:#f5a623,stroke:#333,stroke-width:3px,color:#000
    style Pre fill:#e94b8b,stroke:#333,stroke-width:3px,color:#fff
    style Trans fill:#50c878,stroke:#333,stroke-width:3px,color:#000
    style Transl fill:#9b59b6,stroke:#333,stroke-width:3px,color:#fff
    style Write fill:#e74c3c,stroke:#333,stroke-width:3px,color:#fff
    style Output fill:#27ae60,stroke:#333,stroke-width:3px,color:#fff
    style Module fill:#34495e,stroke:#333,stroke-width:3px,color:#fff
```

## Standard Library
hx2go re-implements the Haxe standard library, generally we try to avoid turning the Haxe standard library into go externs. Consider the following:
- You want to implement ``println`` of ``Sys.hx``.
- You first extern the parts of Go's standard library that you need to implement the Haxe counterpart.
```hx
@:go.StructAccess({ name: "fmt", imports: ["fmt"] })
extern class Fmt {
    public static function println(e: haxe.Rest<Dynamic>): Void;
}
```
- You then shadow the class that you want to implement:
```hx
import go.Fmt;

class Sys {

    public static function println<T>(v:T)
        Fmt.println(v);

}
```

**NOTE:** 
- Please avoid the usage of ``Syntax.code(...)`` or ``@:go.StructAccess`` inside of the Haxe standard library implementation.
- Please try to avoid changing function signatures or types, the Haxe compiler might protest.