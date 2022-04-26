The viztools module features various tools that will help prepare figures for any stage in the process of exploration-research-writing-publication. 

# How to create a fancy, multi-panel plot
The panel_plot class is the star of this visualization module. It manages the intricacies of arranging various plots in panels of various sizes, aspect ratios, and orientations. It's meant to minimize the effort spent formatting figures so that you can focus on obtaining and processing the data rather than spend hours battling matplotlib. 

## 1) Make a dictionary with your figure settings
To get started, you will need to create a dictionary and fill in settings under the keys **figsize, widths, heights**, and **panels**. 

`figure_settings = {'figsize':[8,5], 'widths':[1,1,0.05], 'heights':[1,0.3], 
                   'panels':([0,0], [0,1], [1,slice(0,2)], [0,2])}`

These are the minimum pieces of information necessary to create an instance of panel_plot. Before we move on to look at higher-level settings you can prepare your figures with, let's see what this does and what it all means. Let us then instantiate panel_plot using the dictionary "figure_settings":

`figure = viztools.panel_plot( figure_settings ); # creates new panel_plot instance`

`figure.draw() # creates figure and draws axes  `

In this case, output from the draw() looks like this:

![](https://cataclysmix.files.wordpress.com/2022/04/example_draw.png)

How do our outputs produce this, and how can we use the result to make our own figures? 

First, the "widths" and "heights" keys in figure_settings define a grid in our canvas. Each element in the sequence "panels" (tuple or list) then defines axes by specifying the members of that grid over which a given axes will be drawn. All these newly created axes will then be saved into the list figure.axes, where they can be accessed and modified. 

![](https://cataclysmix.files.wordpress.com/2022/04/example_fig-2.png)


