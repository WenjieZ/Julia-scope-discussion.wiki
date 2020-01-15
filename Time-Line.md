| Date | Event |
|:----:|:------|
|**2017-10-26**|**[RFC: deprecate hard/soft scope distinction #19324](https://github.com/JuliaLang/julia/pull/19324) was merged**|
|**2018-01-30**|**[Sepand Meenu: Explicit denotation of variability and immutability](https://discourse.julialang.org/t/explicit-denotation-of-variability-and-immutability/8686)**|
|2018-05-29|0.6.3|
|2018-05-31|0.7.0-alpha|
|2018-06-24|0.7.0-beta|
|2018-07-10|0.6.4|
|2018-07-14|0.7.0-beta2|
|2018-08-01|0.7.0-rc1|
|2018-08-03|0.7.0-rc2|
|2018-08-07|0.7.0-rc3|
|2018-08-08|1.0.0-rc1|
|2018-08-08|0.7.0|
|2018-08-09|1.0.0|
|**2018-08-16**|**[The first discourse post complaining the scope behavior appeared](https://discourse.julialang.org/t/repl-and-for-loops-scope-behavior-change/13514)**|
|2018-08-20|[Stefan Karpinski made the first reply](https://discourse.julialang.org/t/repl-and-for-loops-scope-behavior-change/13514/9)|
|2018-08-20|[The first StackOverflow post complaining appeared](https://stackoverflow.com/questions/51930537/scope-of-variables-in-julia)|
|**2018-08-21**|**[Global variable scope rules lead to unintuitive behavior at the REPL/notebook #28789](https://github.com/JuliaLang/julia/issues/28789)**|
|2018-08-23|[Steven G. Johnson announced the package `SoftGlobalScope`](https://github.com/stevengj/SoftGlobalScope.jl)|
|2018-08-27|[Steven G. Johnson registered the package `SoftGlobalScope`](https://github.com/stevengj/SoftGlobalScope.jl)|
|2018-08-28|[Tim Holy stated that `Rebugger` is only possible in v1.x and that `SoftGlobalScope` will not break it](https://github.com/JuliaLang/julia/issues/28789#issuecomment-416589794)|
|2018-09-21|[Jeff Bezanson stated that `var x = 0` can fix the whole problem](https://github.com/JuliaLang/julia/issues/28789#issuecomment-423346801)|
|**2018-10-05**|**[Jeff: Another possible solution to the global scope debacle](https://discourse.julialang.org/t/another-possible-solution-to-the-global-scope-debacle/15894)**|
|2018-10-06|[Stefan Karpinski summarized the different behavior between 0.6, 1.0, and Jeff's proposal](https://discourse.julialang.org/t/another-possible-solution-to-the-global-scope-debacle/15894/104)|
|2018-10-06|[Tim Holy expressed concerns for `Rebugger`](https://discourse.julialang.org/t/another-possible-solution-to-the-global-scope-debacle/15894/152)|
|2018-10-06|[Multiple users mentioned `global for`, `local for`, `global let`, `local let`](https://discourse.julialang.org/t/another-possible-solution-to-the-global-scope-debacle/15894/154)|
|2018-10-06|[Multiple users mentioned doubly nested scopes](https://discourse.julialang.org/t/another-possible-solution-to-the-global-scope-debacle/15894/158)|
|2018-10-09|[Joshua Ballanco referred to Ruby's scope design for lambda functions](https://discourse.julialang.org/t/another-possible-solution-to-the-global-scope-debacle/15894/191)|
|2018-10-10|[Sergei Lopatin proposed to separate declaration, initialization and reassignment](https://discourse.julialang.org/t/another-possible-solution-to-the-global-scope-debacle/15894/201)|
|**2018-10-24**|**[Stefan Karpinski: New scope solution](https://discourse.julialang.org/t/new-scope-solution/16707)**|
|**2018-11-09**|**[Victorel Petrovich: Eventual potential scoping rules – 2 variants](https://discourse.julialang.org/t/eventual-potential-scoping-rules-2-variants/17324)**|
|2019-01-20|1.1.0|
|2019-01-29|[Stefan Karpinski stated the tradeoff between four properties of scopes](https://discourse.julialang.org/t/new-scope-solution/16707/172)|
|2019-01-30|[Matt Bauman: `let` as a hard scope enables `Rebugger`](https://discourse.julialang.org/t/new-scope-solution/16707/207)|
|2019-01-30|[Jeff Besanson: loop is the issue, `let` can pass](https://discourse.julialang.org/t/new-scope-solution/16707/223?)|
|**2019-06-19**|**[Helios De Rosario: Tips to cope with scoping rules of top level `for` loops etc](https://discourse.julialang.org/t/tips-to-cope-with-scoping-rules-of-top-level-for-loops-etc/24902)**|
|2019-08-20|1.2.0|
|**2019-10-16**|**[RFC: bring back v0.6 scope rules in the REPL #33864](https://github.com/JuliaLang/julia/pull/33864)**|
|2019-10-16|Multiple people wanted the same behavior in REPL and scripts|
|2019-11-22|[Stefan Karpinski compared the local scope and the soft scope heuristic](https://github.com/JuliaLang/julia/pull/33864#issuecomment-557414354)|
|2019-11-22|[Stefan Karpinski: for loop and comprehension should introduce scopes](https://github.com/JuliaLang/julia/pull/33864#issuecomment-557429668)|
|2019-11-26|1.3.0|
|2019-12-04|[Stefan Karpinski thought that this PR won't break doc-tests](https://github.com/JuliaLang/julia/pull/33864#issuecomment-561646500)|
|**2020-01-15**|**[WIP: warn when an implicit local at the toplevel shadows a global #34383](https://github.com/JuliaLang/julia/pull/34383)**|





