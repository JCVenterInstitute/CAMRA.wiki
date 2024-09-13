|TASK.WDL|TASK|DOCKER IMAGE|TOOL|DATABASE VERSION|
|:--:|:--:|:--:|:--:|:--:|
|task_amrfinder.wdl|run_AMRfinderPlus|staphb/ncbi-amrfinderplus:3.12.8-2024-01-31.1|amrfinderplus = 3.12.8|2024-01-31.1|
|task_amrfinder.wdl|run_Query_Blastn|staphb/ncbi-amrfinderplus:3.12.8-2024-01-31.1|blastn = |N/A|
|task_abricate.wdl|run_Abricate|staphb/abricate:1.0.1-insaflu-220727|abricate = 1.0.1|DB are updated each time Abricate is ran <ul><li>ncbi</li><li>card</li><li>resfinder</li><li>vfdb</li><li>argannot</li></ul>|
|task_resfinder.wdl|run_ResFinder|danylmb/resfinder:v4.5.0|<ul><li>resfinder = 4.5.0</li><li>KMA = 1.4.14</li></ul>|<ul><li>resfinder_db = 2.3.1</li><li>pointfinder_db = 4.1.0</li><li>disinfinder_db = 2.0.1</li></ul>|
|task_hamronization.wdl|run_hAMRonize|danylmb/hamronize:v1.1.4-build10|<ul><li>hAMRonization = 1.1.4-build10</li><li>AMR-Term_Consolidation = 1.0.0|N/A|
