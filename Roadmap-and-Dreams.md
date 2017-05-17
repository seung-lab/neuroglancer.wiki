# Pipeline history
We first develop an ingest.py and digest.py, the former would upload chunks to google cloud and the second one would downsample them. We would run ingest.py from our laptop and many copies of digest on the titans.
Later on, we wanted to add meshing to digest.py, but we needed a 1 pixel overlap for marching cubes, so the scripts became really ugly.That's why we made the abstraction of a task.

When we wanted to ingest s1 using the titan was taking forever, we had to bundle digest.py into a docker container and used kubernetes to run them.

After that, we were trying to help on watershed, so we created a watershed tasks, and we had to add support for storing data and running computation on AWS.

We now have a dozen tasks, the most complex being Jonathan's stage 3. Which iteratively runs two covnets and acquires locks for modifying adjacent chunk's region graphs.

# Dreams
* Support for dependencies between tasks
* Most tasks fetches data, do some processing, and saves data. Let a processor fetch next task data while doing processing.
* Task composition, reduce IO operations by composing tasks which depends on same data. for example, run chunk watershed 
* Better profiling to see RAM,CPU, network usage per task.
* Workers that scale with the number of tasks in the queue, making all of them run in an hour or less.

# human intervention
Splitting and merging of supervoxels works for small volumes.
For large volumes we need to scale the graph server and the meshes.
The graph server could be scale using a graph for every chunk, as it was done
for jonanthan's stage 3 task.</br>
Meshes might require simultaneous use of to layers, one of the raw supervoxels and
one of the merged ones. Tasks can be used to do real time remeshing.
Level of details for meshes, when the last once is just skeletons
is likely to be necessary as well.



