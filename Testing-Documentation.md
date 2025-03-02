# Prerequisites  
### Supporting programs
- [Python 3.x](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads/)

### File(s)
- [test_break_even_plots.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/test_break_even_plots.py)
- [test_calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/test_calculator.py)
- [test_compare_cities.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/test_compare_cities.py)
- [Test Data](https://github.com/AAlbashir/Rent-or-Buy/blob/main/data/test_data.csv) for [compare_cities.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/compare_cities.py) testing

For detailed instructions, visit our [Installation Instructions](https://github.com/AAlbashir/Rent-or-Buy/wiki/Installation-Instructions).

# Running the Test(s)
## [*test_break_even_plots.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/test_break_even_plots.py) -- Unit tests for [break_even_plots.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/break_even_plots.py)

### Step 1: Execute the program

For example, in git bash you can type:  
`$ python test_break_even_plots.py`  
### *or*  
`$ python test_break_even_plots.py -v` for more detailed descriptions.

### Step 2: Review, Save (if desired), and Close plots  
+__+ *Important*: ***Plots should generate as each test case is executed and will need to be closed for the test(s) to continue.***  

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


***Expected Output:***  
Displays 120 plots illustrating tests for:  
- *Valid inputs*  
- *Factors that are not multiples of the defined increments*  
- *Very small positive values near zero*  
- *Very large values*  

as well as how many tests were run, the length of time to run the test(s), and the outcome of the test(s).  

![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/test_result_image1.png)  

## [*test_calculator.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/test_calculator.py) -- Unit tests for [calculator.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/calculator.py)  

### Step 1: Execute the program

For example, in git bash you can type:  
`$ python test_calculator.py`  
### *or*  
`$ python test_calculator.py -v` for more detailed descriptions.  

***Expected Output:***  
Displays how many tests were run, the length of time to run the test(s), and the outcome of the test(s).  

![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/test_result_image2.png)  

## [*test_compare_cities.py*](https://github.com/AAlbashir/Rent-or-Buy/blob/main/test_compare_cities.py) -- Unit tests for [compare_cities.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/compare_cities.py)  

### Step 1: Execute the program

For example, in git bash you can type:  
`$ python test_compare_cities.py`  
### *or*  
`$ python test_compare_cities.py -v` for more detailed descriptions.

### Step 2: Review, Save (if desired), and Close plots  
+__+ *Important*: ***Plots should generate for the "test_plot_function" and will need to be closed for the test(s) to continue.***  

1. Save the plot (*optional*)  
At the bottom of the window, select the disk icon titled "Save the figure"  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/save_plot_images.png)  

2. Close the plot
- For Windows OS  
select the "X" in the top-right corner  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/test_result_image3.png)  
### *or*  
right-click and select close or 'Alt' + F4  
![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/test_result_image4.png)  

***Expected Output:***  
Displays two (2) plots illustrating:  
- The charts from [compare_cities.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/compare_cities.py)
- An empty plot frame with chart and axes titles, and evenly spaced tick marks from 0.0 to 1.0 on each axis that would be used in [compare_cities.py](https://github.com/AAlbashir/Rent-or-Buy/blob/main/compare_cities.py)

as well as how many tests were run, the length of time to run the test(s), and the outcome of the test(s).  

![Screenshot of a chart](https://github.com/AAlbashir/Rent-or-Buy/blob/main/images/test_result_image5.png)