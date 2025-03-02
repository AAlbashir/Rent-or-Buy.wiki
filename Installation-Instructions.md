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

## Step 4: Run One of the Functionalities
There are three separate code files, each handling a different functionality. To execute the required functionality, run one of the following commands in the terminal:
```
# Run the Outcome of Rent or Buy Functionality
python calculator.py

# Run the Break-even Analysis Functionality
python break_even_plots.py

# Run the City-specific Housing Availability Functionality
python compare_cities.py
```

## Step 5 (Optional): Run One of the Test Files
There are two test files, each testing a different functionality. To run a test, use one of the following commands in the terminal:
```
# Run the test for Outcome of Rent or Buy Functionality
python test_calculator.py

# Run the test for Break-even Analysis Functionality
python test_break_even_plots.py

# Run the test for City-specific Housing Availability Functionality
python test_compare_cities.py
```