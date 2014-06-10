| Pragmas          | Parsing/Sema (GitHub)   |CodeGen (GitHub)|Parsing/Sema (Trunk)   | CodeGen (Trunk)|
|:-----------------|:-----------------------:|:--------------:|:---------------------:|:--------------:|
|omp parallel      |          **Yes**            |            **Yes** | **Yes**                   | Partially      | 
|omp for           |          **Yes**            |            **Yes** | No                    | No             |
|omp sections      |          **Yes**            |            **Yes** | No                    | No             |
|omp section       |          **Yes**            |            **Yes** | No                    | No             |
|omp single        |          **Yes**            |            **Yes** | No                    | No             |
|omp simd          |          **Yes**            |            **Yes** | **Yes**                   | No             |
|omp declare simd  |          **Yes**            |            **Yes** | No                    | No             |
|omp for simd      |          **Yes**            |            **Yes** | No                    | No             |
|omp target        |          **Yes**            |            No  | No                    | No             |
|omp target data   |          **Yes**             |            No  | No                    | No             |
|omp target update  |          **Yes**             |            No  | No                    | No             |
|omp declare target |          **Yes**            |            No | No                    | No             |
|omp teams          |          **Yes**            |            **Yes**| No                    | No             |
|omp distribute |          **Yes**            |            **Yes**| No                    | No             |
|omp distribute simd|          **Yes**            |            **Yes**| No                    | No             |
|omp distribute parallel for|     **Yes**            |            **Yes**| No                    | No             |
|omp distribute parallel for simd| **Yes**       |            **Yes**| No                    | No             |
|omp parallel for|     **Yes**            |            **Yes**| No                    | No             |
|omp parallel sections|     **Yes**            |            **Yes**| No                    | No             |
|omp parallel for simd| **Yes**       |            **Yes**| No                    | No             |
|omp target teams     |          **Yes**            |            No| No                    | No             |
|omp teams distribute |          No            |            No| No                    | No             |
|omp teams distribute simd|          No            |        No| No                    | No             |
|omp target teams distribute |     No            |            No| No                    | No             |
|omp target teams distribute simd|    No            |        No| No                    | No             |
|omp teams distribute parallel for| No       |            No| No                    | No             |
|omp teams distribute parallel for simd| No  |            No| No                    | No             |
|omp target teams distribute parallel for| No       |     No| No                    | No             |
|omp target teams distribute parallel for simd| No  |     No| No                 | No             |
|omp task          |          **Yes**            |            **Yes**| No                    | No             |
|omp taskyield     |          **Yes**            |            **Yes**| No                    | No             |
|omp master     |          **Yes**            |            **Yes**| No                    | No             |
|omp critical     |          **Yes**            |            **Yes**| No                    | No             |
|omp barrier     |          **Yes**            |            **Yes**| No                    | No             |
|omp taskwait     |          **Yes**            |            **Yes**| No                    | No             |
|omp taskgroup     |          **Yes**            |            **Yes**| No                    | No             |
|omp atomic     |          **Yes**            |            **Yes**| No                    | No             |
|omp flush     |          **Yes**            |            **Yes**| No                    | No             |
|omp ordered     |          **Yes**            |            **Yes**| No                    | No             |
|omp cancel     |          **Yes**            |            **Yes**| No                    | No             |
|omp cancellation point   |    **Yes**            |            **Yes**| No                    | No             |
|omp threadprivate   |    **Yes**            |            **Yes**| No                    | No             |
|omp declare reduction   |    **Yes**            |            **Yes**| No                    | No             |
| **---Clauses---**|                         |                |                       |                |
| if               |          **Yes**            |            **Yes** | **Yes**                   | No             |
| num_threads      |          **Yes**            |            **Yes** | **Yes**                   | No             |
| default          |          **Yes**            |            **Yes** | **Yes**                   | No             |
| private          |          **Yes**            |            **Yes** | **Yes**                   | No             |
| firstprivate     |          **Yes**            |            **Yes** | **Yes**                   | No             |
| shared           |          **Yes**            |            **Yes** | **Yes**                   | No             |
| copyin           |          **Yes**            |            **Yes** | **Yes**                   | No             |
| reduction        |          **Yes**            |            **Yes** | No                    | No             |
| proc_bind        |          **Yes**            |            **Yes** | **Yes**                   | No             |
| lastprivate      |          **Yes**            |            **Yes** | No                    | No             |
| schedule         |          **Yes**            |            **Yes** | No                    | No             |
| collapse         |          **Yes**            |            **Yes** | No                    | No             |
| ordered          |          **Yes**            |            **Yes** | No                    | No             |
| nowait           |          **Yes**            |            **Yes** | No                    | No             |
| copyprivate      |          **Yes**            |            **Yes** | No                    | No             |
| safelen          |          **Yes**            |            **Yes** | **Yes**                   | No             |
| linear           |          **Yes**            |            **Yes** | **Yes**                   | No             |
| aligned          |          **Yes**            |            **Yes** | No                    | No             |
| simdlen          |          **Yes**            |            **Yes** | No                    | No             |
| uniform          |          **Yes**            |            **Yes** | No                    | No             |
| inbranch         |          **Yes**            |            **Yes** | No                    | No             |
| notinbranch      |          **Yes**            |            **Yes** | No                    | No             |
| device           |          **Yes**            |            No  | No                    | No             |
| map              |          **Yes**            |            No  | No                    | No             |
| to           |          **Yes**            |            No  | No                    | No             |
| from           |          **Yes**            |            No  | No                    | No             |
| num_teams        |          **Yes**            |            **Yes**  | No                    | No             |
| thread_limit        |          **Yes**            |            **Yes**  | No                    | No             |
| dist_schedule        |          **Yes**            |            **Yes**  | No                    | No            |
| final        |          **Yes**            |            **Yes**  | No                    | No            |
| untied        |          **Yes**            |            **Yes**  | No                    | No            |
| mergeable        |          **Yes**            |            **Yes**  | No                    | No            |
| depend        |          **Yes**            |            **Yes**  | No                    | No            |
