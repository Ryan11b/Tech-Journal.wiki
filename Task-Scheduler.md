# Task Scheduler

Task scheduler is a useful tool to automate tasks on windows. It was easy to set up and use. In the lab we did today we used it to run a powershell script we had made to ping our network and email us if any hosts were down. We set it up in task scheduler to run every 5min, but there were a lot of rules you could set for whatever task you are trying to automate.

I basically just followed this tutorial online that had a good walkthrough. I looked at other sources as well to compare them, they were basically all the same, this one was just the easiest to follow along with.

https://o365reports.com/2019/08/02/schedule-powershell-script-task-scheduler/

* One thing to remember is that the program used to execute the script goes in the "start program/scripts" box in the actions tab, not the script itself (so in this case Powershell). The script file is put into the "add arguments" box.