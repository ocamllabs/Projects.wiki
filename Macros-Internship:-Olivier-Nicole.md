## 22nd July

* Macro support has been implemented in `ocamlc.opt` (bytecode compiler running
  on the native back-end), after various bug corrections. The execution of
  macros is as follows:
  1. static code is compiled to bytecode and written to a temporary `.cmm` file
  2. that `.cmm` file is linked with its dependencies to make a temporary
     bytecode executable
  3. using `Sys.command`, `ocamlrun` is called on that file. The executable runs
     and writes the top-level splices to the file passed as a command-line
     argument.
  4. The untyped parse trees are unmarshalled and spliced into the run-time
     code.
* I pushed further the idea of HTML templates using the Markup.ml library. An
  example of a code that can be run (and that includes run-time strings in the
  template) is:
```
open Markup
open Htmltemplate
​
let par =
  Printf.printf "Please enter a string: ";
  read_line ()
​
let () =
  $(template [Lit {|
    <!DOCTYPE html>
    <html>
      <head>
        <title>Some page</title>
      </head>
      <body>
        <h1>Some page</h1>
        <p>|}; Var <<par>>; Lit {|</p>
      </body>
    </html>
  |} ])
    |> of_list |> pretty_print |> write_html |> to_string
    |> print_endline
```
  The HTML tree is constructed statically, entailing no parsing costs at
  run-time. The next step is to convert the Markup.ml tree to a TyXML tree to
  have the typechecker enforce the validity of the HTML tree.

## 18th July

* Automatic loading implemented in the bytecode linker, both at compile-time and for linking of runtime code. Automatic here means that the needed .cmm, .cmo and .cma file are automatically searched for in the include path. It's mainly for convenience reasons now, if it is too big a change it can be suppressed later.

* `ocamlc.opt` should work very soon, I just need to make phase-1 built-in exceptions work.

* I experimented a bit, trying to use macros with the Markup.ml library (with HTML templates in mind). The very simple following code runs and prints "<p>lol</p>":

```

static identity str =

  let open ^Markup in

  let open ^Pervasives in

  let res =

    (string str |> parse_html |> signals |> write_html |> to_string) in

  Expr.of_string res

​

let () = print_endline $(identity "<p>lol")

```
I will try writing more useful macros ASAP

## 8th July

* Testing of rebased branch and subsequent corrections finished. The remaining test failures are (all but one) due to lack of support for recursive modules, except for an unexpectedly long type error, probably due to the twofold compilation.

* Alain Frisch's native toplevel (`ocamlnat`) now compiles again, but has no macro support.

* Macro support was added to `ocamlopt` (careful, not `ocamlc.opt`). There was almost nothing to do since `ocamlopt` is a bytecode program.

* Installing packages with `opam` is possible again but the fix is very ugly (`ln -s ocamlc ocamlc.opt`). `opam` doesn't seem to support bytecode-only installations.

## 4th July

* Vast changes in the way dependencies of static code are loaded: although `.cmm` files are still automatically loaded from the include path (`-I`), `.cmo` and `.cma` dependencies of static code must now be specified using the `-m` command-line flag. Since dependencies of dependencies must be specified as well, it can lead to rather large compilation commands. This is intended as a backward-compatibility feature, since hopefully dependency management in OCaml should soon evolve to loading `.cmo` files from path during linking, if Leo White's proposal for that gets accepted.

​The changes made to dependency loading involved a bootstrap of the compiler, and a modification of the stdlib makefile (and 3 days of very painful debugging because of a line that hadn't been removed).

* A rebase on `trunk` was performed to avoind falling behind, but some work is necessary to get the native compiler running again (without trying to make it support macros yet) before the testsuite can be run.

* Static and runtime declarations can now be interleaved in the REPL. To achieve this, the symbol table used for linking now carries phase information (i.e. the symtable is now mapping (identifier, phase) pairs to positions in the global data array).

* Cross-stage identifiers may now be quoted inside toplevel splices. To do that, it was necessary to make the typechecker track the top-levelness of the current environment, but also to propagate upwards the set of cross-stage identifiers encountered in the environment. The only missing form of cross-stage persistence (CSP) left to implement is *path closures*.

* Redaction of a report about macros to motivate a second, 6-month internship, starting in September.

## 18th June

* I finally implemented support of static components in coercions. Now, module interfaces can be fully constrained (not only a subset consisting only of runtime values).

* As a necessary condition for that change, the code duplication between `Translmod` and `Translstatic` was reduced to a minimum. Now, all `Translstatic` does is create the necessary lambda code to run splices.

* When trying to use external static code in REPL, I realized that the it couldn't work because of the coexistence of ambiguous identifiers in the symbol table (e.g. `Expr` may be bound to the runtime part of the `Expr` module used in runtime code, or the static part of that module used in static code, a problem that doesn't arise in `ocamlc` since only the static parts are run). I am currently working on adding phase information to the symbol table to resolve these ambiguities.

## 10th June

This week:

* The integration of Leo White's quoting library, as well as the implementation of top-level splicing, were completed. As a consequence, it is now possible to compile programs containing macros as long as CSP is not needed (except CSP for global identifiers which comes for free), for example:
```

  open ^Pervasives

​

  static rec power' n x =

    if n = 0 then

      << 1 >>

    else if n mod 2 = 0 then

      let y = power' (n/2) x in

      << let z = $y in Pervasives.( * ) z z >>

    else

      << Pervasives.( * ) $x $(power' (pred n) x) >>

  (* val power' : int -> int expr -> int expr = <fun> *)
 

  static power n =

    << fun x -> $(power' n <<x>>) >>

  (* val power : int -> (int -> int) expr = <fun> *)

​

  let power_five = $(power 5)

  (* val power_five : int -> int = <fun> *)
```

* Execution of static bindings and splices was implemented in the REPL. Declaring modules with static components in the REPL is not supported for now.

* The `Expr` module, for phase-invariant `'a -> 'a expr` conversions, was added. Using this module it is for instance possible to write the following function:
```

  static rec range = function

    | 0 -> << [] >>

    | n -> << $(^Expr.of_int n) :: $(range (^Pervasives.pred n)) >>
```

* The tracking of stage (defined as the number of surrounding quotes, minus the number of non-top-level splices) was implemented. It makes it possible to tell whether a identifier in a quote will be usable at the splicing point or whether some form of CSP is needed. Since CSP is not implemented at the moment, when encountering a (non-global) identifier of the wrong stage a type error is thrown. (Type errors don't abruptly stop the program but show pretty-printed errors with the location of the problem).

## 4th June

This week:

* Phase mismatch is now detected in signatures (i.e. the compiler will complain if you try to match a `static val` and a `val`).

* We are now focusing on quoting and splicing. The splicing part involved quite a lot of refactoring in `Translstatic`: `Translstatic` used to translate an implementation file into a lambda creating the module and adding a reference to it in the symtable. Now the lambda generated by `Translstatic` not only creates the module but also returns an array of untyped ASTs, corresponding to all the splicings of code into phase zero (i.e. splicings that are not inside a quotation).

* In a new module `Runstatic`, this static lambda code is run and the splicings are actually reified. They are then used by `Translcore` to "fill" phase-zero splicings every time it encounters one. This approach is implemented and compiles, but not yet thoroughly tested, since to test splicing something has to be quoted, and the quoting library is not integrated into the compiler yet.

* Finally, I started working on integrating the quoting library written by Leo White. The main function `Translquote.quote_expression`, takes a typed tree and returns the lambda code that will generate the isomorphic *untyped* tree at run-time (well, at static run-time). This work is still going on.

Limitations:

* As stated above splicing is untested for now.
* Because I didn't know whether I should reimplement some parts of `Translmod` in `Translstatic`, module coercions are still not handled by `Translstatic`. So for now, coercing static components of a `.ml` using a `.mli` won't work — the fix is easy but I'm focusing on quoting for now.

## 27th May

This week:

* Support for loading static components of external modules was added. This implied compiling the static part of modules to `.cmm` files.

* When using lifted versions of standard modules (e.g. `Printf`), the compiler would load the corresponding `.cmo` file. The problem is that standard modules are already present in the bytecode of `ocamlc` itself, so lifted standard modules were, in a way, loaded twice. In addition of being useless, this second loading would cause problems with side effects implying
buffering (e.g. when using `Printf.printf`, the ordering of outputs was wrong). This
was fixed by adding a function `Symtable.init_static ()` that simply calls `init_toplevel ()` and then adds the lifted version of every global identifier (pointing to the same position in the bytecode) directly into the
symtable. This way, standard modules are not loaded twice, and their use no longer involves reading an external `.cmo` file.

* At that point the produced lambda code was highly unsafe to use because it pointed to runtime and static fields of external modules as though they were in a same record, which could lead to wrong indexes and segfaults. This was fixed for now by adding 0 as a placeholder for non-static (resp.non-runtime) components in `.cmm` (resp. `.cmo`) files. A more sophisticated way might be necessary in the long term.

Limitations:

* Constrained internal modules (i.e. `module M : sig ... end = struct...`) is not supported by `Translstatic` yet. Nor are functors. These constructions are translated as the unit lambda.
* `Includemod` is still phase-agnostic, so interface mismatches involving values with the right name and the wrong phase will not be detected.

## 20th May

This week:

* Module lifting was implemented, i.e. external modules may now be used in static code by simply adding a caret (`^`) to their names, e.g.:

  ```
  file a.ml:
  static stat_msg = "static message in A"
  static () =
    ^Printf.printf "static code in A prints: %s\n" stat_msg

  let rt_msg = "rt message in A"
  let () = Printf.printf "rt code in A prints: %s\n" rt_msg
  ----
  file b.ml:
  static () =
  ^Printf.printf "static code in B prints: %s\n" ^A.rt_msg

  let () = Printf.printf "rt code in B prints: %s\n" A.rt_msg
  ```
  The compilation and execution of these codes will print the following:
  ```
  $ ./ocamlc a.ml b.ml
  static code in A prints: static message in A
  rt code in A prints: rt message in A
  static code in B prints: rt message in A
  $ ./a.out
  rt code in A prints: rt message in A
  rt code in B prints: rt message in A
  ``` 
Lifting of module defined inside the compilation unit (via `module M =
struct... end`) is not supported, as the definition of such modules may
depend on values that are only known at runtime. For this reason, only external, compiled modules can be lifted.

* Support for accessing static values of internal modules was added, i.e. the following compiles and prints what is expected:

  ```
  module M = struct
    open ^Pervasives

    static rec take n = function
      | [] -> []
      | x :: xs -> if n > 0 then x :: take (n-1) xs else []

    module N = struct
      static rec l = "0" :: l'
             and l' = "1" :: l
    end
  end

  open ^Pervasives

  static () =
    print_endline @@ ^String.concat "" @@ M.take 10 M.N.l
  ```

Limitations:

* Static value description in signatures (i.e. `static val x :
some_type`) are supported by the parser, but not handled by the typechecker for now, as it implies modifying `Includemod`. Handling static components in signatures will be necessary for the next step, that is, saving and loading static code from/to external files.

## 13th May

* I implemented the `static` keyword; all right-hand sides of static bindings will be executed during compilation. So:

  ```
  static msg = "Hello"
  static () = print_endline msg
  let () = print_endline "runtime!"
  ```
  will print "Hello" during compilation and "runtime!" when it's run.
  I only implemented this feature in the bytecode compiler as we decided
  to focus on it for now.

  At that point though, sharing static and runtime values is not
  explicitely forbidden. So the following program:
  ```
  let msg = "let-bound"
  static () = print_endline msg
  ```
would make the compiler crash with a non-informative error message.

* To address that, I split the environment into a static and a runtime part. So the above program would now be rejected with an "Unbound variable" message. That's not very informative either, but a more explicit staging error should be easy to implement later.

* Currently, static bindings cannot refer to other modules than the one being compiled. So the program:

  ```
  static () = print_endline A.msg
  ```
  fails with the error "Undefined global A", even if the files `a.cmi`
  and `a.cmo` are in the include path.  The only exception to this are
  the stdlib modules (such as `Printf` and `Pervasives`), because their
  bytecode is contained in the ocamlc program. So there needs to be a
  way to use non-standard modules in static code.

  It appears that this triggers not only implementation question, but
  design issues. For example values from non-static modules should not
  be usable in static code, but the types exported by these modules
  should, otherwise lots of useful macros would be ill-formed. For
  example, when performing a quote:
  ```
  module M = struct
    type t = T
    let x = T
  end

  macro m () = (<< M.x >> : M.t expr)
  ```
This very simple macro would be rejected if types weren't shared across stages. So there needs to be a distinct treatment between types and values.

* Finally, the use of lifted modules (i.e. modules exporting non-static values that are used in static code of another module) raises lots of questions, as there can be two versions of a module in the same code: a lifted version and a non-lifted version, as in:

  ```
  static module M = struct
    type t = T
    let x = T
  end

  module M = struct
    type t = S
    let x = S
  end

  static foo = (M.x : M.t)
  ```
In `M.x : M.t`, `M.x` refers to the static module, but to which module does `M.t` refer? Since types are shared across stages, this is ambiguous. There are lot of examples where referring to lifted and non-lifted modules using the same name is a problem. I don't fully understand all these examples yet. ^^

That's why Leo White came up with the proposition to make lifting syntactically explicit. For example, the lifted version of a module `Foo` would be `^Foo`.

On the implementation level, this implies to come back on a few changes made previously to the compiler, but it should eventually make implementation easier.