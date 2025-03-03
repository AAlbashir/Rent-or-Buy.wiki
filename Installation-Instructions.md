# Installation Instructions

## Prerequisites
Ensure you have the following installed before proceeding:
- [Python 3.x](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads/)
- Virtual environment tool (optional)

## Step 1: Clone the Repository
Open a terminal and run:
```
git clone https://github.com/AAlbashir/Rent-or-Buy.git
```

## Step 2: Navigate to the Project Directory
Move into the project folder:
```
cd Rent-or-Buy
```

## Step 3: Install Dependencies
Run the following command to install required packages:
```
pip install -r requirements.txt
```

## Step 4: Run One of the Functionalities or Run them All Integrated
There are four standalone code files, each handling a different functionality. Additionally, there is an integrated code file. To execute a specific functionality, run one of the following commands in the terminal:
```
# Run the Outcome of Rent or Buy Functionality
python calculator.py

# Run the Break-even Analysis Functionality
python break_even_plots.py

# Run the City-specific Housing Availability Functionality
python compare_cities.py

# Run the Quality of Life Metrics Functionality
python quality_of_life.py

# Run All Functionalities Integrated
python Rent_or_Buy_Integrated.py
```

## Step 5 (Optional): Run One of the Test Files
There are test files for each functionality from their respective standalone implementations, as well as test files for the integrated code. To run a test, use one of the following commands in the terminal:
```
# Run the test for Outcome of Rent or Buy Functionality
python test_calculator.py

# Run the test for Break-even Analysis Functionality
python test_break_even_plots.py

# Run the test for City-specific Housing Availability Functionality
python test_compare_cities.py

# Run the test for Quality of Life Metrics Functionality
python test_quality_of_life.py

# Run the test for Functionalities for the Integrated code
python test_calculator_in_Integrated.py
python test_break_even_plots_in_Integrated.py
python test_compare_cities_in_Integrated.py
python test_quality_of_life_in_Integrated.py
```