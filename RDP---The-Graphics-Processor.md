# Command Interface
TODO: Complete documentation on the DPC registers

The RDP status register defines bits 9 and 10 as start valid and end value.

I believe 0 represents valid, and 1 represents invalid according the way the graphics ucode uses the start valid bit.

It seems that the RDP would turn on these bits when it starts reading a display list into the internal command buffer, when it finishes, they get cleared.  The graphics ucode running on the RSP waits till the RDP is done reading a display list so it can start building the next display list for the RDP.  No one seems to check the end valid bit maybe due to predictability.  


There is a command busy flag, which is an indication flag that the RDP is currently executing a RDP command.

The RDP can signal this status: "Start GCLK", I believe this indicates when RDP profiling can be started.  A RDP profilee would likely wait till the bit gets set, after the wait, it can write the begin timestamp, then when the profiled command finishes its execution, the profiler must wait on pipe busy to be cleared.

The freeze status: If set, does this mean RDP gets frozen before it starts executing the pipeline?.  Based on an official RCP header, they changed a status flag named "FROZEN" to "START_GCLK", no doubt they mean the same thing but probably was too confusing to developers.  Either way the profile waits on this flag till it has been set.  I wonder if the debugger clears freeze to allow the RDP continue its operation.