
## Issues with Plotly
matplotlib's 3d plots don't look great and are a little tricky to rotate when they have a lot of points. Plotly looked nice so I tried it. Getting it working at all required some tricky downgrading of some packages. In the end it wasn't what I was looking for because Plotly should be used in a Jupyter notebook, not a standalone script, because:
* It doesn't have a native OS X (or other?) widget, unlike matplotlib.  
* Its HTML rendering is limited to 1000 points.  (The fact that you can call pio.write_html(my_plotly_fig, file="my_scatter3d_plot.html", auto_open=True) is pretty nifty, however.)

## Datashader
Datashader would be great, but it doesn't work with any 3D points plotting options AFAIKT.

