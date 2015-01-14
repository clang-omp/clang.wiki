| Pragmas          | Parsing/Sema (GitHub)   |CodeGen (GitHub)|Parsing/Sema (branch 3.5)   | CodeGen (branch 3.5)|
|:-----------------|:-----------------------:|:--------------:|:---------------------:|:--------------:|
|omp parallel      |          **Yes**            |            **Yes** | **Yes**       | _Partially_      | 
|omp for           |          **Yes**            |            **Yes** | **Yes**            | _Partially_        |
|omp sections      |          **Yes**            |            **Yes** | **Yes**            | No             |
|omp section       |          **Yes**            |            **Yes** | **Yes**            | No             |
|omp single        |          **Yes**            |            **Yes** | **Yes**            | No             |
|omp simd          |          **Yes**            |            **Yes** | **Yes**           | _Partially_      |
|omp declare simd  |          **Yes**            |            **Yes** | No                 | No             |
|omp for simd      |          **Yes**            |            **Yes** | **Yes**                 | No             |
|omp target        |          **Yes**            |            No  | **Yes**                    | No             |
|omp target data   |          **Yes**             |            No  | No                    | No             |
|omp target update  |          **Yes**             |            No  | No                    | No             |
|omp declare target |          **Yes**            |            No | No                    | No             |
|omp teams          |          **Yes**            |            **Yes**| **Yes**                 | No             |
|omp distribute |          **Yes**            |            **Yes**| No                    | No             |
|omp distribute simd|          **Yes**            |            **Yes**| No                 | No             |
|omp distribute parallel for|     **Yes**            |            **Yes**| No               | No             |
|omp distribute parallel for simd| **Yes**       |            **Yes**| No                 | No             |
|omp parallel for|     **Yes**            |            **Yes**| **Yes**               | No             |
|omp parallel sections|     **Yes**            |            **Yes**| **Yes**               | No             |
|omp parallel for simd| **Yes**       |            **Yes**| No                    | No             |
|omp target teams     |          **Yes**            | _Partially_| No                    | No             |
|omp teams distribute |          **Yes**            |      **Yes**| No                    | No             |
|omp teams distribute simd|          **Yes**            |  **Yes**| No                    | No             |
|omp target teams distribute |     **Yes**         |  _Partially_| No                    | No             |
|omp target teams distribute simd|    **Yes**   | _Partially_ | No                    | No             |
|omp teams distribute parallel for| **Yes**       |     **Yes**| No                    | No             |
|omp teams distribute parallel for simd| **Yes**  |     **Yes**| No                    | No             |
|omp target teams distribute parallel for| **Yes** | _Partially_| No                    | No             |
|omp target teams distribute parallel for simd| **Yes**  |_Partially_| No                 | No             |
|omp task          |          **Yes**            |            **Yes**| **Yes**           | No             |
|omp taskyield     |          **Yes**            |            **Yes**| **Yes**           | No             |
|omp master     |          **Yes**            |            **Yes**| **Yes**               | **Yes**           |
|omp critical     |          **Yes**            |            **Yes**| **Yes**               | **Yes**          |
|omp barrier     |          **Yes**            |            **Yes**| **Yes**               | **Yes**           |
|omp taskwait     |          **Yes**            |            **Yes**| **Yes**               | No             |
|omp taskgroup     |          **Yes**            |            **Yes**| **Yes**               | No             |
|omp atomic     |          **Yes**            |            **Yes**| **Yes**                    | No             |
|omp flush     |          **Yes**            |            **Yes**| **Yes**                | **Yes**           |
|omp ordered     |          **Yes**            |            **Yes**| **Yes**                | No             |
|omp cancel     |          **Yes**            |            **Yes**| No                    | No             |
|omp cancellation point   |    **Yes**            |            **Yes**| No             | **Yes**          |
|omp threadprivate   |    **Yes**            |            **Yes**| **Yes**                 | No             |
|omp declare reduction   |    **Yes**            |            **Yes**| No                | No             |
| **---Clauses---**|                         |                |                    |                |
| if               |          **Yes**            |            **Yes** | **Yes**             | **Yes**           |
| num_threads      |          **Yes**            |            **Yes** | **Yes**             | **Yes**         |
| default          |          **Yes**            |            **Yes** | **Yes**             | **Yes**         |
| private          |          **Yes**            |            **Yes** | **Yes**             | **Yes**         |
| firstprivate     |          **Yes**            |            **Yes** | **Yes**             | **Yes**         |
| shared           |          **Yes**            |            **Yes** | **Yes**             | **Yes**         |
| copyin           |          **Yes**            |            **Yes** | **Yes**             | No             |
| reduction        |          **Yes**            |            **Yes** | **Yes**             | No             |
| proc_bind        |          **Yes**            |            **Yes** | **Yes**             | No             |
| lastprivate      |          **Yes**            |            **Yes** | **Yes**          | No             |
| schedule         |          **Yes**            |            **Yes** | **Yes**           | **Yes**             |
| collapse         |          **Yes**            |            **Yes** | **Yes**            | **Yes**         |
| ordered          |          **Yes**            |            **Yes** | **Yes**          | No             |
| nowait           |          **Yes**            |            **Yes** | **Yes**           | No             |
| copyprivate      |          **Yes**            |            **Yes** | **Yes**            | No             |
| safelen          |          **Yes**            |            **Yes** | **Yes**             | **Yes**          |
| linear           |          **Yes**            |            **Yes** | **Yes**             | No             |
| aligned          |          **Yes**            |            **Yes** | **Yes**                | **Yes**        |
| simdlen          |          **Yes**            |            **Yes** | **Yes**                 | No             |
| uniform          |          **Yes**            |            **Yes** | **Yes**                 | No             |
| inbranch         |          **Yes**            |            **Yes** | No                 | No             |
| notinbranch      |          **Yes**            |            **Yes** | No                 | No             |
| device           |          **Yes**            |    _Partially_  | No                 | No             |
| map              |          **Yes**            |   _Partially_  | No                  | No             |
| to           |          **Yes**            |   _Partially_  | No                    | No             |
| from           |          **Yes**            |  _Partially_  | No                    | No             |
| num_teams        |          **Yes**            |            **Yes**  | No                | No             |
| thread_limit        |          **Yes**            |            **Yes**  | No              | No             |
| dist_schedule        |          **Yes**            |            **Yes**  | No             | No            |
| final        |          **Yes**            |            **Yes**  | **Yes**                 | No            |
| untied        |          **Yes**            |            **Yes**  | **Yes**               | No            |
| mergeable        |          **Yes**            |            **Yes**  | **Yes**           | No            |
| depend        |          **Yes**            |            **Yes**  | No                    | No            |