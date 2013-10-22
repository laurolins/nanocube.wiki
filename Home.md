Note: Nanocubes only works on 64-bit architectures
==================================================

Suppose we want to create a nanocube for the following [table in csv](wiki/example.csv "example.csv") format:

<pre>
latitude,longitude,time,device
44.00124456,-73.74023438,2013-02-21T12:49,android
42.0090331,-74.79492188,2013-04-11T13:58,iphone
45.68366959,-94.04296875,2013-02-28T17:33,iphone
37.97076194,-85.69335938,2013-04-17T05:04,android
...
</pre>

Imagine for instance that this table stores check-in reports of a
social website like foursquare or the defunct brightkite. In addition
to location and time we have a categorical variable indicating which
device was used to report the check-in. The goal we have in mind is to
create a nanocube back-end for this dataset that will respond (at
interactive rates) the queries needed on a front-end that has pannable
and zoomable map map to visualize a heatmap of counts of reports in
the different regions and different times. We also want the user to
filter these count report by device.

To load this csv file into a nanocube we first need to convert it into
a file that is compatible with the nanocube tool called `ncdmp`. We call
these files "dump" files and they use the extension ".dmp".  A dump
file has always a text header followed by the end-of-header marker
(i.e. two line feeds: 0x0a, 0x0a) followed by data records.  When we
have a nanocube ready .dmp file this is how we start a nanocube:

<pre>
cat datafile.dmp | ncserve
</pre>

Unfortunately not all .dmp files are ready to be streamed into a
nanocube. Only a subset of the possible .dmp files are compatible with
a nanocube. The tool `ncdmp` is used to filter a general .dmp file
into one that is compatible with a nanocube. So the more common
way of starting a nanocube takes the general form of:

<pre>
cat datafile.dmp | ncdmp (config parameters) | ncserve
</pre>

In the `ncdmp` command above is where we commit to the final aspect of
the nanocube we want to build. For example, latitude and longitude
floating-point values can be stored into a .dmp file, but are not
ready to be streamed to a nanocube. We need to define a binning
structure for space in, for example, the form of a k-levels
quadtree. In the `(config parameters)` above is where we can
declare such binning schema and k.

So, let's see how to load a nanocube from the .csv file. We 
first generate a general .dmp file (not ncserve compatible)
with the [python script](wiki/csv2dmp.py "csv2dmp.py") below.

```python
import time
import struct

# dictionary to map device names to numeric values 
# (<255 means we can fit it into a 1-byte categorical variable)
device_map = { "iphone":0, "android":1, "windows":2 }

# write header
output_file = open("example.dmp","w")
output_file.write("name: example\n")
output_file.write("encoding: binary\n")
output_file.write("field: latitude,float\n")
output_file.write("field: longitude,float\n")
output_file.write("field: checkin_time,uint64\n")
output_file.write("field: checkin_device,uint8\n")
for (k,v) in device_map.iteritems():
    output_file.write("valname: checkin_device," + str(v) + "," + str(k) +"\n")
output_file.write("\n")

# write records based on the csv lines
input_file = open("example.csv","r")
line_no = 0
while True:
    line_no += 1
    line = input_file.readline().strip()
    if not line:
        break
    if line_no == 1:
        continue
    tokens = line.split(",")
    latitude       = float(tokens[0])
    longitude      = float(tokens[1])
    checkin_time   = int(time.mktime(time.strptime(tokens[2],"%Y-%m-%dT%H:%M")))
    checkin_device = int(device_map[tokens[3]])
    # print latitude, longitude, checkin_time, checkin_device
    # little endian: 4 bytes float, 4 bytes float, 8 bytes unix time, 1 byte device
    data = struct.pack("<ffQB", latitude, longitude, checkin_time, checkin_device)
    output_file.write(data)

input_file.close()
output_file.close()
```

Now we have a binary .dmp file. To start a nanocube with 25-levels quadtree 
with hourly resolution to count the number of checkins we run the command.

```
cat example.dmp |                    \
ncdmp --encoding=b                   \
dim-dmq=pos,latitude,longitude,25    \
dim-cat=device,checkin_device        \
dim-tbin=time,checkin_time,2013_1h,2 \
var-one=count,4 | ncserve
```

Note that for this command to work there needs to be a file named
`nc_q25_c1_u2_u4` in the folder pointed by the environment variable
`NANOCUBE_BIN`. This folder is where all the specific nanocube
programs are stored. If such a file doesn't exist one can set the
environment variable and run the script `ncbuild`

```
export NANOCUBE_BIN=$HOME/local/bin
ncbuild q25 c1 u2 u4
```

Once the nanocube start to get new data it also starts listening to
some port which should be reported on the console. Through that
port we can query the nanocube right away. For example if you 
open a browser and put the url (for port 29512)

```
http://localhost:29512/query
```

you get a json answer

```
{ "levels":[  ], "root":{ "addr":"0", "value":50.000000 } }
```

and the number 50.0 corresponds to the total number of records we have
in the nanocube. If we want to drill down in device we can query

```
http://localhost:29512/query/@device=255+1
```

and get a json answer

```
{ "levels":[ "device" ], "root":{ "addr":"0", "children":[ { "addr":"0", "value":26.000000 }, { "addr":"1", "value":22.000000 }, { "addr":"2", "value":2.000000 } ] } }
```

The numbers 26, 22 and 2 are respectively the number of iphone,
android and windows checkins.
