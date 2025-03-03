# Prerequisites  
### Supporting programs
- [Python 3.x](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads/)

### File(s)
- [calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/calculator.py)
- [break_even_plots.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/break_even_plots.py)
- [compare_cities.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/compare_cities.py)
- [quality_of_life.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/quality_of_life.py)
- [Rent_or_Buy_Integrated.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/Rent_or_Buy_Integrated.py)
- [Data](https://github.com/AAlbashir/Rent-or-Buy/blob/main/data/USA%20DP04%20vacancy%20value%20cost.csv) for city comparison
- [Data](https://github.com/AAlbashir/Rent-or-Buy/blob/main/data/Random%20Cities%20in%20USA%20(Quality%20of%20Life%20Index).xlsx) for quality of life
- [Data](https://github.com/AAlbashir/Rent-or-Buy/blob/main/data/Random%20Cities%20in%20USA%20(Rent%20%26%20Buy).xlsx) for Rent or Buy Integrated

For detailed instructions, visit our [Installation Instructions](https://github.com/AAlbashir/Rent-or-Buy/wiki/Installation-Instructions).

# Running the Program(s)
## Main program: [*calculator.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/calculator.py)

### Step 1: Open file for editing
Use a text editor to open the file. For example, in git bash on Windows you can type:  
`$ nano calculator.py`

### Step 2: Edit inputs
1. Adjust input variables to desired values:  

![Screenshot of inputs section in Calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/Calculator_inputs.png)  

2. Save file
   * For example, by using 'ctrl' + 's'  
3. Exit the text editor  
   * For example, by using 'ctrl' + 'x'

### Step 3: Execute the program
For example, in git bash you can type:  
`$ python calculator.py`

***

***Expected Output:***  
Displays computations of renting cost and buying cost, as well as a recommendation based on those values   
- *Rent Cost*:  
- *Buy Cost*:  
- *Recommendation*:  

![Screenshot of inputs section in Calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/calculator_result.png)


## Analysis program (*primary*): [*break_even_plots.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/break_even_plots.py)

### Step 1: Adjust variable values in [calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/calculator.py)
For detailed instructions, visit [Main program](https://github.com/AAlbashir/Rent-or-Buy/wiki/_new#main-program-calculatorpy)

### Step 2: Execute the program
For example, in git bash you can type:  
`$ python break_even_plots.py`

### Step 3: Engage with plot images  

+__+ *Important*: ***Plots should generate for each variable and will need to be closed to continue.***  

1. Save the plot (*optional*)  
At the bottom of the window, select the disk icon titled "Save the figure"  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/save_plot_images.png)

2. Close the plot  
- For Windows OS  
select the "X" in the top-right corner  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/close_plot_images.png)  
### *or*  
right-click and select close or 'Alt' + F4  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/close_plot_images2.png)

***

***Expected Output:***  
Displays six (6) charts illustrating how the variables influence the costs of renting or buying
- *Impact of Length of Stay on Rent vs. Buy Cost*
- *Impact of Monthly Rent on Rent vs. Buy Cost*
- *Impact of Home Price on Rent vs. Buy Cost*
- *Impact of Down Payment on Rent vs. Buy Cost*
- *Impact of Mortgage Rate on Rent vs. Buy Cost*
- *Impact of Investment Interest Rate on Rent vs. Buy Cost*


## Analysis program (*secondary*): [*compare_cities.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/compare_cities.py)

### Step 1: Execute the program
For example, in git bash you can type:  
`$ python compare_cities.py`

### Step 2: Engage with the plot image  

+__+ *Important*: ***Plot should generate and will need to be closed to continue.***

1. Resize display window (*if desired*)
2. Configure subplots (*if needed*)
   * At the bottom of the window, select the sliders icon title "Configure subplots"  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/configure_subplots_icon.png)  
   * Adjust subplot parameters to fit the display window, then close the Subplot configuration tool window  
![Screenshot of the Subplot configuration tool](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/adjust_subplot_sliders.png)  

3. Save the plot (*optional*)  
At the bottom of the window, select the disk icon titled "Save the figure"  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/save_plot_image.png)  

4. Close the plot  
- For Windows OS  
select the "X" in the top-right corner  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/close_plot_image.png)  
### *or*  
right-click and select close or 'Alt' + F4  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/close_plot_image2.png)

***

***Expected Output:***  
Displays two (2) charts, side-by-side, visualizing how housing availability (Vacant housing units) and Median home value relate to the Median buy cost and Median rent cost in selected cities.
- *Vacancy & Cost*
- *Home Value & Cost*  


## Analysis program (*tertiary*): [*quality_of_life.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/quality_of_life.py)

### Step 1: Open file for editing
Use a text editor to open the file. For example, in git bash on Windows you can type:  
`$ nano qaulity_of_life.py`

### Step 2: Edit inputs
Adjust city name for which to compute the Quality of Life Index:  

![Screenshot of city name in quality_of_life.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/Quality_of_Life_city_name.png)  

2. Save file
   * For example, by using 'ctrl' + 's'  
3. Exit the text editor  
   * For example, by using 'ctrl' + 'x'

### Step 3: Execute the program
For example, in git bash you can type:  
`$ python quality_of_life.py`

***

***Expected Output:***  
Computes Quality of Life Index for the specified city, evaluate the relative level of all indices, and displays the city name and the values and levels of the following: 
- *City*:
- *Purchasing Power Index*:
- *Safety Index*:
- *Health Care Index*:
- *Climate Index*:
- *Cost Of Living Index*:
- *Property Price to Income Ratio*:
- *Traffic Commute Time Index*:
- *Pollution Index*: 
- *Quality of Life Index*:     

![Screenshot of results of quality_of_life.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/Quality_of_Life_results.png)


## Integrated program: [*Rent_or_Buy_Integrated.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/Rent_or_Buy_Integrated)

### Step 1: Execute the program
For example, in git bash you can type:  
`$ python Rent_or_Buy_Integrated.py`

### Step 2: Edit inputs
1. Enter the city from the list of available cities.
   * For example, Tulsa, OK
2. Enter location, either City Centre or Outside City Centre.
   * For example, City Centre 
3. Enter number of bedrooms, either 1 or 3.  
   * For example, 1
2. Enter location, either City Centre or Outside City Centre.
   * For example, City Centre 
3. Enter number of bedrooms, either 1 or 3.  
   * For example, 1

### Step 2: Enter inputs
1. Adjust input variables to desired values:  

![Screenshot of inputs section in Calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/Calculator_inputs.png)  

2. Save file
   * For example, by using 'ctrl' + 's'  
3. Exit the text editor  
   * For example, by using 'ctrl' + 'x'

### Step 3: Execute the program
For example, in git bash you can type:  
`$ python calculator.py`

***

***Expected Output:***  
Displays computations of renting cost and buying cost, as well as a recommendation based on those values   
- *Rent Cost*:  
- *Buy Cost*:  
- *Recommendation*:  

![Screenshot of inputs section in Calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/calculator_result.png)
