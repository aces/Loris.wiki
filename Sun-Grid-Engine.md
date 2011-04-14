Here is what I did to install SGE on my Ubuntu desktop.

my desktop computer is named is named : **nddesk-01.chibi.ubc.ca**

I installed everything in on my local computer. Master Host and Execution Host are on the same computer.

Using sypnatic package installed : gridengine-client, gridengine-qmon, gridengine-master, gridengine-exec, gridengine-common

I choose Configure gridengine-common automatically, SGE cell name: default, SGE master hostname: nddesk-01.chibi.ubc.ca


![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE1.png?raw=true)
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE2.png?raw=true)
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE3.png?raw=true)

then on the command line enter master host :

`sudo qmon`

Tab - Host Configuration -- Tab Submit Host

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE4.png?raw=true)
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE5.png?raw=true)

Tab - User Configuration -- Tab Userset

added nicolas to group arusers

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE6.png?raw=true)
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE7.png?raw=true)
![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE8.png?raw=true)


Tab - Queue Control --  Tab Cluster Queues

add a queue : I named it myQueue

*** added the in the Hostlist : nddesk-01.chibi.ubc.ca

Add users that can use the queue

![form](https://github.com/stgeorgn/Loris-Trunk/blob/master/docs/wikiImages/SGE9.png?raw=true)

You can now run your jobs !!!

to run PERL jobs use :

`qsub -S /usr/bin/perl your_perl_script.pl`

If the problem is that the job goes in running state and comes back to pending, to solve this problem I needed to reboot my desktop and remake a queue.

If you want to check a status of a job that is not working use

`qstat -j <jobid>`


