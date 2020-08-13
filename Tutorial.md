Welcome to the STEP tutorial! Here we give some examples of how to use the package to help users get started. Please see the [Implementation Details](https://github.com/relttira/STEP/wiki/Implementation-Details) for more on function specifics and some general usage tips.


First, let's go ahead and import STEP. (Obviously update below)
```python
import copy
import identification as idf
import matplotlib.pyplot as plt
import netCDF4 as nc
import numpy as np
import visualization as viz
from examples import plot_with_map as map_plot
import quantification as qu
from skimage import draw
import tracking as tr`
```

Now, let's set a precipitation threshold constant.
```python
THRESHOLD = 0.6 
```

Next, move the tutorial's precipitation data to our project's directory. Once we've done this, we can load it as shown below. We may of course want to read-in some data from a .nc file. This will be covered later in the tutorial!
```python
precip_data = np.load('tutorial_data/precip_1996.npy', allow_pickle=True)
```

# With our previously defined precipitation threshold, we can use Numpy to help us remove the data we don't wish to use in our calculations.
```python
data_with_threshold = np.where(precip_data < THRESHOLD, 0, precip_data)
```

If we want, we can see and save a plot of the precipitation intensities using the visualization function `intensities`. But first, we need to give decide on a colormap for our intensity plot.

Let's go with this one!
```python
cmap = plt.get_cmap('gnuplot').reversed()
```

Now that we're all set to plot, let's specify a title, unit, and start time. In addition, let's just show the image for now.
```python
viz.intensities(precip_data, cmap, 'Precipitation Intensities 1996',
                           'mm (3h\N{SUPERSCRIPT MINUS}\N{SUPERSCRIPT ONE})', start_time=1, show_save='show')
```

Now, to identify storms we first need to construct a custom structural set (most likely a disk). We can use Nummpy and scikit-image to do this. For more information on creating such a disk, check out the [scikit-image docs](https://scikit-image.org/docs/dev/api/skimage.draw.html#skimage.draw.disk).
```python
struct = np.zeros((16, 16))
rr, cc = draw.disk((7.5, 7.5), radius=8.5)
struct[rr, cc] = 1
# https://stackoverflow.com/a/41495033
```

# if we need to find an appropriate precipitation threshold, we can create a histogram from the tutorial_data to aid in finding a
# precipitation threshold
viz.histogram(filled_data, 3, (0, 2))

# the algorithms take 3d (Time x Rows x Cols) arrays, so if we have a 2d array, we need to reshape it to include a phony
# third dimension
if binary_data.ndim == 2:
    binary_data = binary_data.reshape(1, binary_data.shape[0], binary_data.shape[1])

# to compute the identification algorithm, we simply supply the tutorial_data and our morphological structure
labeled_maps = idf.identify(binary_data, struct)

# to see the results of our work, we can use show_save_storms, but first let's try a different colormap
cmap = plt.get_cmap('hsv')
viz.storms(labeled_maps, cmap, 'Identified Storms 1996', 1, show_save='show')

# to save the result, we can use np save
np.save('labeled_maps.npy', labeled_maps)

# and to load it, we can use np load
# labeled_maps = np.load('labeled_maps.npy', allow_pickle=True)

# we might want to keep a copy of labeled_maps if we haven't saved it before tracking storms since it will be passed by
# reference
id_result = copy.deepcopy(labeled_maps)

# and we can now track storms by supplying the necessary tutorial_data and user-specified values - see the README and docstring
# information for more on this
# if we're still figuring out the optimal values for our tutorial_data, we can turn 'test' on, which prints information about the
# decisions the algorithm is making, which can then help us tune our parameters
# NOTE: the result of this calculation is provided below, so the user does not have to wait if they wish
# tracked_storms = tr.track(labeled_maps, precip_data, 0.7, 0.003, 18.6, test=True)

# and once again we can save this if we're happy with the result - this is probably a good idea since storm tracking is
# very computationally expensive
# np.save('tracked_storms_1996.npy', tracked_storms)

# let's load the result of the calculation above to save time
tracked_storms = np.load('tutorial_data/tracked_storms_1996.npy', allow_pickle=True)

# now we can use show_save_storms again for a sample plot of our results
viz.storms(tracked_storms, cmap, 'Tracked Storms 1996', 1, show_save='show')

# if latitudes and longitudes haven't been provided as variables in the original nc file, we can read those in similarly
file = 'tutorial_data/lat_long_1996.nc'
data = nc.Dataset(file)
lat_data = data['XLAT'][:]
long_data = data['XLONG'][:]

If we wish to plot over a map, we can do so in a similar fashion to the example function given by the following. Note, this precipitation tutorial_data and corresponding lat/long tutorial_data are provided south to north, so when plotted on a map with this orientation, the y axis must be inverted.

```python
map_plot.storms_with_map(tracked_storms, 'Tracked Storms with Map 1996', lat_data, long_data, 1)
```

# now we can also compute characteristics of these storms by supplying some additional information about the tutorial_data
# since the central location also depends on lat/long tutorial_data, we must interpret these results with the orientation of our
# plot over a map in mind
storm_chars = qu.quantify(tracked_storms, precip_data, lat_data, long_data, 3, 16)
