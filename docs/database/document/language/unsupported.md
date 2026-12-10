# Unsupported language features

OQL rejects recognized forms beyond its executable SQL++ subset with coded diagnostics.

## Language matrix

| Construct | Diagnostic | Boundary |
| --- | --- | --- |
| General/comma joins, reversed equality, ON KEYS, derived/expression right-hand sources | CK00001 | [Key JOIN and NEST](clauses/join.md) execute with META(b).id = key; top-level qualified stars execute in ungrouped joined SELECTs |
| WITH; explicit set-operator DISTINCT | CK00001 | [UNION, INTERSECT and EXCEPT](statements/select.md#set-operations), including ALL, execute in every query position |
| General ANSI MERGE predicates, target-dependent keys and source references in MERGE RETURNING | CK00001 | [MERGE](statements/merge.md) accepts lookup or key-equality targets. |
| Offset RANGE, GROUPS, EXCLUDE and dynamic ROWS offsets | CK00001 | [Frames](statements/select.md#windows) support physical ROWS and offset-free RANGE. |
| Nonliteral NTILE counts, LAG/LEAD offsets or NTH_VALUE indexes | CK00001 | Counts and indexes must be positive and offsets nonnegative Int64 literals. |
| Scalar function with OVER | CD01052 | Built-in and registered aggregates and window-only functions accept OVER. |
| Subqueries in compound ORDER BY; extra outer tail on an already-tailed lone parenthesized query | CK00001 | Compounds execute in expression subqueries, derived FROM and INSERT/UPSERT sources |
| LIMIT m, n and FETCH FIRST | CK00001 | Use [LIMIT n OFFSET m](clauses/limit-offset.md); SELECT paging executes |
| Multi-binding quantifiers, ANY AND EVERY, ODMG FOR ALL/EXISTS | CK00001 | [ANY/SOME/EVERY](expressions/quantified-predicates.md) with one binding and [array IN](expressions/operators.md#in-and-between) execute |
| UNNEST/JOIN/NEST in UPDATE/DELETE, WITHIN, FLATTEN calls | CK00001 | SELECT [UNNEST/LEFT UNNEST](clauses/unnest.md) executes |
| OPTIONS | CK00001 | No statement TTL/version header; [RETURNING](clauses/returning.md) executes on INSERT, UPSERT, UPDATE, DELETE and MERGE |
| UPDATE USE KEYS, LIMIT or FOR | CK00001 | One collection, SET and/or UNSET and optional WHERE |
| DELETE USE KEYS or LIMIT | CK00001 | One collection and optional WHERE; no key-selector or delete pagination |
| IS KNOWN/IS UNKNOWN, UNDEFINED | CK00001 | MISSING is the absent value; NIL means NULL |
| ARRAY()/FIRST() calls, LAST, SET constructors; UNIQUE outside CREATE UNIQUE INDEX | CK00001 | [ARRAY/FIRST comprehensions](expressions/comprehensions.md) execute with one IN binding; WITHIN, position variables, multiple bindings and OBJECT transformation remain deferred |
| ALL ARRAY index keys | CK00001 | [DISTINCT ARRAY](statements/create-index.md#array-keys-and-when) executes with restricted WHEN; at most one array key |
| Computed object member names | CD00002 | Use identifier or string keys, such as `{a: 1}` |
| REGEXP_LIKE, REGEXP_REPLACE, REGEXP_POSITION | CK00001 | Deferred calls; [34 scalar functions](functions/scalar-functions.md) and [ARRAY_AGG](functions/aggregate-functions.md) execute |
| Unknown function names | CD00008 | Not in the public executable function table |
| CREATE/DROP DATABASE, USE, ALTER | CK00001 | Database lifecycle belongs to the API |
| Text controls without negotiated transaction-status | CD07002 | [BEGIN/START, COMMIT and ROLLBACK](statements/transactions.md) execute in process and through a current Documents client |
| SET TRANSACTION, EXPLAIN controls | CK00001 | [Named savepoints](statements/transactions.md#named-savepoints) execute; isolation mutation remains unsupported |
| OQL collection/index DDL in an explicit transaction | CD04105 | Faults the transaction; use automatic DDL and ROLLBACK to recover |
| General database-qualified source | CD00002 | Sources stay in the session database |
| Multiple statements, invalid subscripts | CD00002 | One statement; array indices are nonnegative Int32 |
| Unsupported parameter marker ? or :name | CD00002 | Shared supported-form message |

DEFINE, ELEMENT, FLATTEN, STRUCT, LIST, BAG, LISTTOSET and TYPEOF are ordinary unquoted field
names. DEFINE is rejected statement-initially; the retired operations remain rejected in call
position. Quoted names and properties after dots retain field access, including d.end and d.case.

## Engine limits

[GROUP AS and group-term aliases](clauses/group-by.md) execute. LETTING remains refused with CK00001.

Queries materialize input and results in managed memory. Accounted retained SELECT sources,
groups, native aggregates and output share [StatementMemoryBudget](functions/aggregate-functions.md#statement-memory);
exhaustion reports CD05018 before result publication. Bounded server response buffering does
not bound query execution memory or pooled-client result materialization. There is no external
sort or cost-statistics model. Strings use ordinal case-sensitive comparison. Documents protocol
server/client and hosting composition execute; replication and model-specific security remain
outside this reference's implemented surface.

## See also

[Language (OQL)](index.md) · [Diagnostics](diagnostics.md) · [Document](../index.md)

## Sources

- **Reservations and capabilities** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/docs/DESIGN.md`.
- **Vocabulary** — `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/Internal/OqlUnsupportedVocabulary.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Execution/DocumentPlanExecutor.Frames.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents.Language/src/OqlQueryParser.Windows.cs`.
- `cohesion/resources/Database/Assimalign.Cohesion.Database.Documents/src/Internal/Planning/DocumentPlanner.Merge.cs`.
