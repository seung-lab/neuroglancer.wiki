Watershed
=========

Stage1: Chunk wise watershed<br>
```
It only handles the case
ws.affinity_bitsize == 32 and ws.id_bitsize == 32
```
Stage2: Gets all the chunks and decides how to connect.<br>
Stage3: Relabels based on the output of Stage1 and Stage2 to apply the actual merging.<br>

Using  "--high=0.999996 --low=0.006821 --dust=100 --dust_low=0.3 --merge=800" on snemi3d 
with border::none
![none](http://i.imgur.com/hnQ3flq.png)
with border::all
![all](http://i.imgur.com/TpceI8W.png)
