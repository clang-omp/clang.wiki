| Pragmas        | Parsing/Sema (GitHub)   |CodeGen (GitHub)|Parsing/Sema (Trunk)   | CodeGen (Trunk)|
|:---------------|:-----------------------:|:--------------:|:---------------------:|:--------------:|
| omp parallel   |          Yes            |            Yes | Yes                   | Partially      | 
| omp for        |          Yes            |            Yes | No                    | No             |
| omp sections   |          Yes            |            Yes | No                    | No             |
| omp section    |          Yes            |            Yes | No                    | No             |
| omp single     |          Yes            |            Yes | No                    | No             |
| omp simd       |          Yes            |            Yes | Yes                   | No             |
| ---Clauses---  |                         |                |                       |                |
| if             |          Yes            |            Yes | Yes                   | No             |
| num_threads    |          Yes            |            Yes | Yes                   | No             |
| default        |          Yes            |            Yes | Yes                   | No             |
| private        |          Yes            |            Yes | Yes                   | No             |
| firstprivate   |          Yes            |            Yes | Yes                   | No             |
| shared         |          Yes            |            Yes | Yes                   | No             |
| copyin         |          Yes            |            Yes | Yes                   | No             |
| reduction      |          Yes            |            Yes | No                    | No             |
| proc_bind      |          Yes            |            Yes | Yes                   | No             |
| lastprivate    |          Yes            |            Yes | No                    | No             |
| schedule       |          Yes            |            Yes | No                    | No             |
| collapse       |          Yes            |            Yes | No                    | No             |
| ordered        |          Yes            |            Yes | No                    | No             |
| nowait         |          Yes            |            Yes | No                    | No             |
| copyprivate    |          Yes            |            Yes | No                    | No             |
| safelen        |          Yes            |            Yes | Yes                   | No             |
