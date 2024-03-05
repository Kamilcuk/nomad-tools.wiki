I am not happy with how nomad-cp references specific task and allocation.

     :ALLOCATION:SRC_PATH
     :ALLOCATION:TASK:SRC_PATH
     :ALLOCATION:GROUP:TASK:SRC_PATH
     JOB:SRC_PATH
     JOB:TASK:SRC_PATH
     JOB:GROUP:TASK:SRC_PATH
     SRC_PATH
     -

I think it would be nice to add an option to choose a task running on a specific host name. There should be more filtering options.

The hard part is coming up with the syntax.