# Porting Sensors

This guide is a step-by-step tutorial on porting sensors. 

## Steps to Port Sensors:
1. Study the Sensor
2. Divide the Sensor into Blocks 
3. Code those Blocks
4. Write Simple API Wrappers and Advance API Wrappers 

[TODO: Improve the Doc below]()

# Convert programs/libraries to code Blocks

What will you learn from this document

1. How to capture important data from the programs and libraries required for coding sensors.

## Step 1 : Search for existing libraries for a particular sensor.

### Parameters to look while finding the library
1. Library should be written in C
2. Best case scenario you find a library for Wiring Pi, next best case is Arduino and worst case scenario is you don't find any code examples of the sensor.
3. Is all information covered in the code examples.

## Step 2 : Search for Setup information 
Setup information is typically 2 steps.
1. Initialization of the sensor
2. Configuration of the sensor 

#### Initialization 
This is mostly Interfaces initialization.

#### Configuration 
For sensors with built-in registers the configuration may contain 
1. Writing registers with initial/default values to make them ready for reading data.
2. Configuring **sensor parameters** like Accuracy, resolution, data-rate, speed and many more.

## Step 3: Search for Sensor Data information 
The Data information contains typically 2 steps.
1. Reading data from the sensor
2. Converting the RAW data from the sensor to human readable format.

#### Reading the data from the sensor
Typically consists of reading data from the memory inside the sensors. 
This needs 2 parameters, where to read from ? (the memory address) and How much bits/bytes to read from ? (typically the length of data to be read)

#### Converting the RAW data from the sensor to human readable format
Typically contains these points
1. Re-arrangement of data (Shifting of MSB and LSB) if the data is more than 1 byte or 8 bits.
2. Calculating the actual sensor value from the RAW data using math equations.

## Step 4 : Write pseudo code for the blocks 
1. pseudo code must be specific and must contain all the register addresses and values being used. 

For Example :
Lets take an sensor example MAX31865

Step 1 : Search for Libraries/code 

1. Datasheet - https://www.mouser.com/datasheet/2/737/adafruit-max31865-rtd-pt100-amplifier-1396508.pdf
2. Wiring Pi - library - https://github.com/MarkMarine/MAX31865/blob/master/ 

Since I found the Wiring Pi library I will study the library and gather information from it.

Step 2 : Search for Setup information 

1. Interfaces initialization
SPI is setup in function `MAX31865::MAX31865(int _channel, int _speed)`

2. Configuration block
All the configuration information is given in the function `MAX31865::begin(max31865_numwires_t wires)`

For configuring the sensor we have 4 parameters
1. PTD wires - 2 wire or 3 wire or 4 wire.
2. Enable bias
3. Start auto convert
4. Clear Fault 

I looked into the data-sheet to find more info on Bias, auto-convert and faults.


Step 3 : Search for Sensor Data information 
For Reading Raw data from the sensor the library contains function 
`MAX31865::readRTD()`

And for calculating the data from the RTD the library has this function
`MAX31865::temperature(float RTDnominal, float refResistor)`

For more info on the calculating equations check this link
 http://www.analog.com/media/en/technical-documentation/application-notes/AN709_0.pdf

Step 4 : Write pseudo code for the blocks

#### Setup Block 
1. Initialize the SPI interface
2. Ask the user for number of PTD wires
3. Set the number of PTD wires 
4. Disable the bias for now
5. Disable auto convert 
6. Clear all Faults

#### Data Block 
1. Read RAW Data
    a. Clear Faults
    b. Enable bias
    c. delay for 10 msecs
    d. Set configuration for oneshot
    e. delay for 65 msecs
    f. Read 16 bits of Data from the reg 0x01.
2. Convert the RAW RTD value to temperature
    a. Get the RTD Resistance at 0 deg C and the Reference resistor from the user
    b. Use 2 equations for various temperature ranges.
    c. Return temperature.


# Writing Sensor code 

The Sensor code needs to be written in Blocks 
1. Setup Block 
2. Data Block 
3. Simulation Block
4. Integration Block
5. Testing Block

## Setup Block 
The pseudo code written by the previous process needs to be converted into the 
actual Shunya Interfaces code.

## Data Block 
The pseudo code written by the previous process needs to be converted into the 
actual Shunya Interfaces code.

## Simulation Block
It is a function which returns a random value between min and max sensor range.

## Integration Block
The Integration Block is a function which uses the Setup and Data Block to get 
the sensor output.

## Testing Block
The Testing Block is a test code which uses the Integration Block to get final sensor values.


# Final Checklist 

Before you submit a Pull Request, Please check the Checklist.

- [X] Ensure Sensor ID's are assigned, check by doing a diff for `include/sensor_ids.h` file.  
- [X] Ensure the Sensor code is present in the `peripherals/` folder
- [X] Ensure Simple API's and Advance API's are written in the `include/simple_functions.h` & `include/adv_functions.h`

When you do a diff you should basically see these changes in the file.
