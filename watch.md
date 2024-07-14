# Why it exists?

I was always frustrated that I am not able to get the logs of all tasks of a Nomad job on startup.
The navigation in the UI to get to the jobs was also hard, and there is split between stderr and stdtout logs with no timestamp information.
I also wanted to run the job in the terminal, get all the logs of this job, and exit with the exit status of the task in the job.

This tool exists to do that.

# How to use it?

There are basically two modes of operation.


![](static/nomad-watch-start-listen.gif)

aa

![](static/nomad-watch-start-listen.gif)