# Patient Data Terminal

## Basic information

This is a simple data project that gives the user a Python terminal where they can import a medical CSV data file, clean it and visualise the data. It features:

Loading a CSV file by typing its file name. The program keeps asking until it finds a valid file.

View the data frame with every row and column printed in the terminal.

Clean the data, which, in one step:
- Removes rows with missing values
- Removes duplicate rows
- Removes honorifics from names (Dr., Mr., Mrs., Miss., DVM, DDS) so names are consistent
- Replaces invalid ages (non-numeric values) with `-1` so they are easy to spot

View a data summary

Visualises the data with two bar charts: patients by gender and patients by age. Each chart is also saved as a PNG (`Gender.png` and `Age.png`).

## Requirements

This was made on Visual Studio using Python 3.9.13, this is the recommended version to be used when using the project. It is also recommended you use Windows. This project requires Matplotlib and Pandas to operate.
Ensure you install these. One way of doing so is opening a Visual Studio terminal and typing "py -m pip install pandas" and "py -m pip install matplotlib" to install these. You must also have the CSV file in the same folder
as the project.

## Instructions

Running the program:
To start, run the Python program with Matplotlib and Pandas installed. If done correctly, on starting up, you are asked for a file name. When this happens, type "healthcare_patient_data.csv". The program will inform
you if this is done successfully and upon doing so it will open the main menu. Upon the start of the menu, you can input "1" to "6" to choose an option. To exit, input 6. It is recommended you view the data frame and summary,
clean it, view the data frame again and then visualise the data.
