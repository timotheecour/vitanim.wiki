## parser
* example PR showing a change in parser [new syntax for lvalue references: `byaddr x = expr` by timotheecour · Pull Request #13342 · nim-lang/Nim : new syntax for lvalue references: `byaddr x = expr` by timotheecour · Pull Request #13342 · nim-lang/Nim](https://github.com/nim-lang/Nim/pull/13342)

## semantic phase
* example showing using a regular nim callback to implement a compiler semExpr
```nim
if b[1][0].whichPragma == wByAddr3:
  if n.len == 1:
    result = newTree(nkCall)
    result.add newIdentNode(getIdent(c.cache, "byAddr3Impl"), n.info)
    result.add b[0]
    result.add a[2]
    result = semExprNoType(c, result)
```
(extracted from https://github.com/nim-lang/Nim/pull/13508)
