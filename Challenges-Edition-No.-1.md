# Challenges Edition No.1


## Correlation Application

The requirement was to create a scatter plot, therefore I opt for using the library `plotly`, this library allows to set up the 
max length for axis x and y by setting ranges which receives a vector as input:

```{r}   
output$plot <- renderPlotly({ 
    x <- list(
      title = "X",
      range = c(0, 8),
      constrain='domain'
    )
    y <- list(
      title = "Y",
      range = c(0, 8),
      scaleanchor = "x",
      scaleratio = 1
    )
.
.
.
```
However, the problem was that depending on the screen resolution the scatter plot would use all the space on the width to fit the range of 8, and therefore since this is a square, also make use of all the necessary space for the height. On some resolutions the graph was cut off:

_Resolution (1280x720):_

<img src="https://i.ibb.co/t3J5G1w/image002.jpg" alt="MarineGEO circle logo" style="height: 100px; width:100px;"/>

After inspecting the official documentation of [Ploty](https://plotly.com/python/axes/) there was a way to scale the x axis in relation to the y axis meaning that while one had a value let's say of 100px you could double the size for the y axis, a relation of 1:2. Check the Plotly documentation at [Fixed Ratio Axes](https://plotly.com/python/axes/#fixed-ratio-axes).

Using this handy tool I was able to fix the problem by forcing the ploty to use a ratio of 1:1. You can have a quick look into the final application [here](https://rconnect.f3.htw-berlin.de/connect/#/apps/52/access).

## Effect of outliers on mean

The intention for this application was to display a histogram with salaries distributions where there is a 5% with high salaries affecting the median and mean values. The user will have an slider input, in order to choose whether he or she wants to include up to 5% the richest salaries or not, by doing so, the histogram of course changes so do the mean and median. 

Since the dataset was not provided, I downloaded some datasets of example at [this webpage Kaggle](https://www.kaggle.com/datasets). It is a website for DataScientist it has several purposes but one of them is that it provides with free Datasets. More specifically we used the [San Francisco city employee salaries data](https://www.kaggle.com/kaggle/sf-salaries) and artificially removed some datapoints with little to no salary and added some datapoints with very high salary to make the tail heavyer (and the effect on the mean stronger). 

The problem with the particular dataset I used was that it has a lot of rows, and whenever the user changed the slider it was taking a lot of time to recalculate the histogram with the new percentage of richest salaries.
Here's a preview of the application:

<img src="https://i.ibb.co/kBBgBZJ/Screen-Shot-2021-08-21-at-12-46-45-PM.png" alt="MarineGEO circle logo" style="height: 100px; width:100px;"/>

At first I thought having such amount of rows roughly 156k, was representing a problem to include or exclude up to 5% of richest salaries depending on user input. Since I was using `rbind` function:

```{r}
filteredData <- rbind(incomes, tail(upIncomes, rowsToKeep))
```

According to this interesting book, [The R Inferno](https://www.burns-stat.com/pages/Tutor/R_inferno.pdf) that depicts some of the most common performance issues, using this function affects performance depending on how it is used. It should not being used with a huge amount of data, instead is better to preprocess everything and perhaps save it in smalls chucks of Data (.RData, .csv) that could be loaded later.

However after performing several tests, and commenting in and out the code, I realized `rbind` was not the problem. The lines for the mean and the median where the problem. :open_mouth: , which was surprising for me did not expected this to take that much time. It turns out it was the way I was implementing it

_Before_

```{r}
#median line
      geom_vline(
        aes(xintercept = medianValue, colour = "median"),
        linetype = "longdash", 
        size = 1
      ) +
```
_After_
```{r}
#median line
      geom_vline(
        aes(xintercept = medianValue, colour = "median"),
        data.frame(),
        linetype = "longdash", 
        size = 1
      ) +
```
Did you spot the difference? According to this useful answer on [StackOverflow](https://stackoverflow.com/questions/54904797/geom-vline-legend-and-performance) If we pass a data.frame() as argument, geom_vline won't try to plot the line for each row of the dataset, instead it will do it only once. After implementing this small change the application was pretty much faster.

Additionally, I decided to cache calculations, since every time the user changed the slider I was doing some processing with the data to filter it. caching the result made a lot of sense, in the end same input will output same dataset or result, in order to do so I used bindCache which will catch every output depending on the inputs.

```{r}
%>% 
    bindCache(input$percentage)
```
You can find the documentation for this [here](https://shiny.rstudio.com/app-stories/weather-lookup-caching.html), and of course the final application [here](https://rconnect.f3.htw-berlin.de/connect/#/apps/51/access)


