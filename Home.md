# Lab 10 Report
By Z Uruakpa
23 April 2025

## Summary
In this lab, I worked with my preffered chosen AI (Gemini) to develop an app software that recalls given data in a provided database using python programming language. The lab was divided into three parts. 

In Part 1: As per following lab instructions, I asked Gemini to generate a python function that crated a mapped illustration of certain locations based on given data. This data was in the form of a tabular databased saved on an excel file and each location was grouped into different attributes like water quality measurement sites and longitude and Latitude
In part 2: I asked my AI to generate a function that filters specified attributes of another data set and plots specified data into a graph
Part 3: I creted an app that reacalls both databases from part 1 and 2 and display specified values and dates 

The AI generated my requested functions in a modifiable manner

## Methods and Results
### Part 1
In the first part of the lab, I was required to request my AI to develop a code that accessed a given downloaded file of water quality measurement sites and their locations. I asked Gemini to do this and uploaded the given file as specified. Gemini did not disappoint and displayed my requested code

#### My Gemini prompt: "generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition."

Given Data: 
[station (1).csv](https://github.com/user-attachments/files/19901317/station.1.csv)


### Part 2
The second part of the lab required me to ask Gemini to generate a code that accessed a different database of different materials and elements grouped into different properties. I asked Gemini to access the given data file and create a code that allowed me to map specified attributes of any two selected elements

#### Gemini Prompt: "Please generate a Python function that accesses a database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.
Please modify the code such that you can ask for two characteristics at the same time"

Given data: 
[narrowresult (1).csv](https://github.com/user-attachments/files/19901320/narrowresult.1.csv)



### Part 3
Part 3 required to create an app using the streamlit software and had me request gemini to create a function that accesed the two previous databases and call up any requested range of values and locations


#### AI prompt:
"Please generate a code using streamlit library, that allows the user to upload two databases in CSV format. The first database is called station.csv and the other is called narrowresult.csv
I need a app that would show a map and a trend for a selected characteristic, the map should access the station.csv database, the characteristics are located in the narrowresult.csv database"

## App Link:
http://lab-10-final-zuruakpa.streamlit.app

## Discussion:
In this lab, I was able to understand how to make use of AI to generate code for app creation and modification. I ran into a few issues with the error code, and had to go back and forth with my AI a few time, but was able to get my app running. 
The code had to be modified to read the given header columns in the Excel file and plotly and other libraries had to be installed to run the code successfully.

## Conclusion
This lab really helped me understand the usefulness of AI and how it can help in programming and code error correction. I learnt how to ask AI to generate codes and troubleshoot them, and how to program apps to access given codes and databases

