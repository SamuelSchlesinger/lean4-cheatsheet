# Lean 4 Expression Language Cheatsheet

## Literals
```lean
42                    -- Nat (via OfNat)
-7                    -- Int by default (Neg.neg on numeric lit)
3.14  1.5e-3          -- Float (via OfScientific)
0xFF  0b1010  0o77    -- hex, binary, octal
1_000_000             -- underscores for readability
"hello"  r"raw\n"    -- String, raw string
'x'  '\n'  '\u0041'  -- Char
true  false           -- Bool
s!"x = {1+1}"        -- string interpolation (also m!, f!)
`foo.bar              -- Name literal (Lean.Name)
```

## Collections
```lean
#[1, 2, 3]           -- Array Nat
[1, 2, 3]            -- List Nat (sugar for 1 :: 2 :: 3 :: [])
(1, 2)               -- Prod.mk 1 2
(1, 2, 3)            -- (1, (2, 3))  right-associative
()                    -- Unit.unit
⟨1, 2⟩               -- anonymous constructor (type from context)
```

## Universes
```lean
Prop                  -- Sort 0 (propositions)
Type                  -- Sort 1 (types of values)
Type u                -- Sort (u+1) (universe-polymorphic)
Sort u                -- universe at level u
```

## Types
```lean
α → β                 -- non-dependent function (also α -> β)
(x : α) → β x        -- dependent function (Pi type)
∀ x : α, β x         -- same as above (also forall)
∃ x : α, p x         -- existential (Exists)
(a : α) × β a        -- Sigma type (also Σ a : α, β a)
{ x : α // p x }     -- subtype
```

## Binders
```lean
(x : α)               -- explicit
{x : α}               -- implicit (solved by unification)
⦃x : α⦄              -- strict implicit (also {{x : α}})
[x : α]               -- instance (solved by typeclass synthesis)
(x : α := val)        -- with default value
(x : α := by tac)     -- auto-param (filled by tactic)
```

## Lambdas
```lean
fun x => x + 1                   -- basic lambda
fun (x : Nat) (y : Int) => x    -- annotated params
fun {x} [inst] => ...            -- implicit/instance params
fun ⟨a, b⟩ => a + b             -- destructuring
fun (a, b) => a + b              -- tuple destructuring
fun | 0 => true | _ => false     -- pattern-matching lambda
nofun                             -- empty pattern-matching (no cases)
(· + 1)                           -- placeholder: fun x => x + 1
(·, ·)                            -- fun x y => (x, y)
```

## Application
```lean
f x y                 -- function application (left-assoc)
f (x := val)          -- named argument
@f x y                -- explicit (provide all implicits)
.ctor args            -- leading dot: resolves in expected type's namespace
f <| x                -- low-precedence apply (also f $ x)
x |> f                -- forward pipe
x |>.field            -- pipeline field access
```

## Let, Have, Where
```lean
let x := 5; x + 1              -- let binding
let x : Nat := 5; x + 1        -- typed let
let (a, b) := (1, 2); a        -- destructuring let
let rec f : Nat → Nat | 0 => 0 | n+1 => f n; f 5  -- recursive let
have h : 1 = 1 := rfl; h       -- proof binding (erased in compiled code)
have h := rfl; h                -- have with inferred type
letI : Inhabited Nat := ⟨99⟩; default   -- local typeclass instance (retained)
haveI : Inhabited Nat := ⟨99⟩; default  -- local typeclass instance (erased)
suffices h : 1 = 1 from h; rfl -- backwards reasoning
x + y where x := 1; y := 2     -- local auxiliary definitions
```

## Type Ascription & Holes
```lean
(e : T)               -- type annotation
show T from e         -- type ascription (proof style)
_                     -- hole (inferred by unification)
?m                    -- named metavariable
?_                    -- auto-named metavariable
```

## Conditionals
```lean
if x > 0 then "pos" else "non"         -- requires Decidable
if h : x > 0 then ... else ...         -- dependent if (h in scope)
if let some v := opt then v else 0     -- pattern-matching if
```

## Match
```lean
match x with
| 0 => "zero"
| n + 1 => "succ"          -- Nat successor pattern
| _ => "other"              -- wildcard

match x, y with              -- multi-discriminant
| 0, _ => ...
| _, 0 => ...

match h : x with | ... => ... -- h : equation about x in branches
nomatch e                     -- no valid cases exist
```

### Patterns
```lean
_                     -- wildcard
x                     -- variable binding
Ctor a b              -- constructor
(a, b)                -- tuple
⟨a, b⟩               -- anonymous constructor
42  "hi"  'a'         -- literals
n + 1                 -- Nat successor
p | q                 -- or-pattern
x@pat                 -- as-pattern (binds x to whole match)
.(expr)               -- inaccessible (determined by other patterns)
{ x := p, y := q }   -- structure
#[a, b, c]            -- array
```

## Do Notation
```lean
do
  let x ← action              -- monadic bind (← desugars to >>=)
  let (a, b) ← action          -- destructuring bind
  let some v ← action | return 0  -- bind with fallback on mismatch
  f (← action)                  -- nested action (inline bind)
  action                        -- sequenced action
  return x                      -- early return
  unless cond do ...            -- guard (else = pure ())
  if cond then ...              -- single-branch if (else = pure ())
```

### Mutable State
```lean
do
  let mut sum := 0
  sum := sum + 1                -- reassign
```

### Loops
```lean
for x in xs do ...              -- for-in (needs ForIn instance)
for i in [0:10] do ...          -- range [0, 10)
for i in [0:10:2] do ...        -- range with step
for x in xs, y in ys do ...     -- parallel iteration
while cond do ...               -- while loop
repeat ... until cond           -- repeat-until
break                           -- exit loop
continue                        -- next iteration
```

### Exception Handling
```lean
try action catch e => handler
try action catch | pat => ... | pat => ...
try action finally cleanup
throw error
```

## Structures
```lean
{ x := 1, y := 2 }             -- struct literal (type inferred)
{ x := 1, y := 2 : Point }     -- with type annotation
{ p with y := 3 }              -- functional update
p.x                             -- field access
p.1                             -- numeric projection (first field)
e.method args                   -- generalized dot notation (T.method e args)
```

## Operators

| Category | Operators |
|----------|-----------|
| Arith | `+ - * / % ^` (`^` is right-assoc) |
| Compare | `= ≠ == < > ≤ ≥` (`=` propositional, `==` boolean) |
| Logic | `∧ ∨ ¬ → ↔` (also `/\ \/ Not -> <->`) |
| Bool | `&& \|\| !` (short-circuit, on `Bool`) |
| Bitwise | `&&& \|\|\| ^^^ ~~~ <<< >>>` |
| Sequence | `++ ::` (append, cons) `∈ ∉` |
| Function | `∘` (composition) `<\| \|> $` (pipes) |
| Monadic | `>>= >> <$> <*> <\|>` |

## Tactics as Terms
```lean
by tac                -- construct term via tactic
by { tac1; tac2 }    -- tactic block
decide                -- decision procedure (Decidable → Bool)
by native_decide      -- native-code decision (tactic only)
```

## Calc Blocks
```lean
calc
  a = b := proof1
  _ < c := proof2     -- _ refers to previous RHS
  _ = d := proof3     -- relations can mix (needs Trans)
```

## Proof Terms
```lean
absurd h1 h2          -- from h1 : P and h2 : ¬P, derive anything
‹P›                   -- resolves to assumption of type P in context
this                  -- refers to most recent anonymous have
```

## Escape Hatches
```lean
sorry                 -- stub any term/proof (warning)
panic! "msg"          -- runtime panic (requires Inhabited)
unreachable!          -- panic "unreachable code reached"
unsafe e              -- bypass type safety
unsafeCast x          -- cast between any types
```

## Other
```lean
↑x                    -- explicit upward coercion (via Coe chain)
open Ns in expr       -- open namespace in expression scope
inferInstance         -- synthesize typeclass instance
inferInstanceAs T     -- synthesize specific instance
dbg_trace "msg"; e    -- debug print to stderr, then evaluate e
assert! cond          -- runtime assertion (panics if false)
```

## Quotation (Metaprogramming)
```lean
`(term)               -- quote syntax → Syntax
`(tactic| tac)        -- quote tactic
$x                    -- antiquotation (splice into quotation)
$(expr)               -- splice expression result
$[items]*             -- splice array with repetition
```

## Interactive Commands
```lean
#check expr           -- display the type of an expression
#eval expr            -- evaluate and print an expression
#reduce expr          -- kernel-reduce an expression
#print name           -- print the definition of a name
```
