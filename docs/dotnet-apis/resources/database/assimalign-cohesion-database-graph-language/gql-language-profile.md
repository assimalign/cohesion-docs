# GqlLanguageProfile

Declares the executable GQL clause set and lexical vocabulary.

Namespace: `Assimalign.Cohesion.Database.Graph.Language`.

## Signature

```csharp
public static class GqlLanguageProfile
{
    public static QueryLanguageProfile Instance { get; }
}
```

## Behavior and exceptions

Instance is the shared immutable GQL profile. Its clauses advertise CASE alongside matching,
projection, ORDER BY, OFFSET/SKIP, LIMIT, mutations, SHOW, EXPLAIN and label expressions. CASE/WHEN/THEN/ELSE/END and
COALESCE/NULLIF are keywords; the function table contains count, sum, avg, min, max, collect_list
and collect, plus core scalar signatures/aliases and cast. GqlClauses.QuantifiedPath enables
quantified edges/subpaths. GqlClauses.GroupBy advertises ISO GROUP BY. COALESCE and NULLIF parse into
case-abbreviation nodes, without registry function calls. Reserved vocabulary is larger than the
executable profile; recognized excluded constructs produce CK00001. NULLS, FIRST and LAST
are contextual words outside Keywords; first and last remain usable variable names.

The static accessor introduces no validation exceptions. GqlQueryParser returns diagnostics for
malformed text, including CG00002 for malformed conditional/composite syntax and CG00006 for
duplicate map keys. Semantic checks belong to the engine, including CG03003 parameter bounds,
CG02013 evaluated value bounds and CG07016 for unnegotiated possible composite wire results.
See [GQL diagnostics](../../../../database/graph/language/diagnostics.md).

GqlClauses.Reduce and ListPredicate are enabled. They admit
[reduce](gql-reduce-expression.md) and [all/any/none/single](gql-list-predicate-expression.md)
binding expressions. GqlClauses.PatternComprehension is enabled for
[pattern collections](../../../../database/graph/language/expressions/pattern-comprehensions.md).

GqlClauses.SetOperation, UnionDistinct, UnionAll, Except, ExceptDistinct, ExceptAll,
Intersect, IntersectDistinct, IntersectAll and Otherwise are enabled for
[composite queries](../../../../database/graph/language/clauses/union.md). Missing operands use
CG00015; mixing UNION and UNION ALL uses CG00016. EXCEPT/INTERSECT quantifiers may mix.
All four operators have equal precedence and bind above NEXT.

GqlClauses.Call enables [inline CALL](../../../../database/graph/language/clauses/next.md#inline-call-subqueries),
including optional, returning and unit bodies. Named procedures and CALL IN TRANSACTIONS use
CK00001. The parser produces a [GqlCallStage](gql-call-stage.md).

## Example

```csharp
using System;
using System.Linq;
using Assimalign.Cohesion.Database.Graph.Language;

Console.WriteLine(GqlLanguageProfile.Instance.Supports(GqlClauses.Case)); // True
Console.WriteLine(GqlLanguageProfile.Instance.Functions.Contains("substring")); // True
var parsed = new GqlQueryParser().Parse("RETURN CASE 42 WHEN 17, 42 THEN 1 END");
Console.WriteLine(parsed.Diagnostics.Count); // 0
```

The RETURN executes as one Int64 value, 1.

GqlClauses.Set, GqlClauses.Remove, GqlClauses.PathMode and GqlClauses.PathSelector are enabled.
Set and Remove admit property/map/label updates through [GqlSetStage](gql-set-stage.md) and
[GqlRemoveStage](gql-remove-stage.md). GqlClauses.Merge is enabled and produces
[GqlMergeStage](gql-merge-stage.md) for executable whole-pattern match/create decisions.

## Related reference

[Assembly](index.md) · [GqlCaseExpression](gql-case-expression.md) · [GqlCoalesceExpression](gql-coalesce-expression.md) · [GqlNullIfExpression](gql-null-if-expression.md) · [Design](design.md)

## Path modes and arrows

GqlClauses.PathMode admits outer WALK/TRAIL/SIMPLE/ACYCLIC. Omitted mode resolves to Trail.
Instance.RecognizeLeftArrow and Instance.ToLexerOptions().RecognizeLeftArrow are true,
retaining GQL's incoming arrow; SQL/OQL leave this option false.

```csharp
using System;
using Assimalign.Cohesion.Database.Graph.Language;

Console.WriteLine(GqlLanguageProfile.Instance.Supports(GqlClauses.PathMode)); // True
Console.WriteLine(GqlLanguageProfile.Instance.RecognizeLeftArrow); // True
```

See [GqlPathMode](gql-path-mode.md) for mode scope and refusal codes.

## Sources

- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GqlWritingCallTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlClauses.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/src/GqlLanguageProfile.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph.Language/tests/GqlLanguageProfileTests.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Graph/tests/GraphValueTests.cs`.
