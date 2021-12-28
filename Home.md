## Introduction

This basic tutorial shows how to store live robot data in a dedicated log file on the RC device, ready for spreadsheet evaluation and charting.

A similar feature has long been available in the Education version of LEGO Mindstorms software, used by FIRST LEGO League teams.

Advanced FTC teams sometimes develop custom data solutions with Android Studio.  This tutorial aims to make basic Datalogging available to less experienced teams using OnBot Java and Blocks.  It may also inspire a development effort to incorporate broader Datalogging capability into the FTC SDK.

## Data Sources

An FTC robot can generate data from many sources:

- analog sensors (e.g. distance sensor)
- digital sensors (e.g. touch sensor)
- standalone I2C sensors (e.g. color sensor)
- built-in I2C Inertial Measurement Unit (IMU)
- encoders (DC motor, odometry)
- camera/navigation data from Vuforia
- camera/recognition data from TensorFlow Object Detection (TFOD)
- SDK/controller methods (e.g. motor current)
- user input (gamepad data)
- OpMode variables and index values
- Android/device data
- etc.

Data can accumulate and change rapidly, often too fast for detailed evaluation from telemetry or human observation.  Also, it can be hard to determine the linked relationships among various data sources.

**Spreadsheets and graphing** are common tools for evaluating data.  This tutorial describes three steps:
- Write the data to a file, during the OpMode
- Transfer the completed log file to a computer
- Import and evaluate the data in a spreadsheet

## Writing a log file, Part 1

First we create a Java program or class to be used by any OpMode for writing data to a log file.  This code can be typed or copied into OnBot Java (OBJ), to be used later by an OBJ OpMode or a custom Block called a **myBlock**.  MyBlocks are covered in a [separate tutorial](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Custom-FTC-Blocks-(myBlocks)).

Creating such a 'utility' class allows each OpMode to use only minimal commands to implement Datalogging.  Most of the preparation and work is done by this utility class, called Datalogger.  Its code is described here in six sections.

### Constructor

A Java constructor runs once, when the class is set up or **instantiated** in the user's OpMode.  This constructor takes one parameter, the user-determined name of the target datalog file.

```java
public Datalogger (String fileName) {

     // Build the path with the filename provided by the calling OpMode.
     String directoryPath    = "/sdcard/FIRST/DataLogger";
     String filePath         = directoryPath + "/" + fileName + ".csv";
   
     new File(directoryPath).mkdir();  // create the directory if needed
   
      // Set up the file and first line (will contain column headings).
      writer = new FileWriter(filePath);
      lineBuffer = new StringBuffer(128);
      timeBase = System.currentTimeMillis();
      addField("time");                // first/default column heading

}     // end constructor
```

### New-line method

```java
// The OpMode calls this method to complete the current line (row) of data
// and prepare for another.
public void newLine(){

     long milliTime;
     lineBuffer.append('\n');                // end-of-line character
     writer.write(lineBuffer.toString());    // add line (row) to file
     lineBuffer.setLength(0);                // clear the line (row)
        
     // Update and log the default first column (time of reading).
     milliTime   = System.currentTimeMillis();

     // Divide milliseconds by 1,000 to log seconds.
     addField(String.format("%.3f",(milliTime - msBase) / 1.0E3));

}    // end newLine() method
```

### Add-data methods, for text

This utility class builds a datalog file containing **only text**, separated by commas.
Text can be of Java type `String` or `char`, handled by these two methods.

```java
// These two (overloaded) methods add a text field to the line (row),
// preceded by a comma.  This creates the comma-separated values (CSV).
    
public void addField(String s) {
     if (lineBuffer.length()>0) {
         lineBuffer.append(',');
      }
      lineBuffer.append(s);
}

public void addField(char c) {
     if (lineBuffer.length()>0) {
         lineBuffer.append(',');
     }
     lineBuffer.append(c);
}
```

### Add-data method, for Booleans

Each non-text data type needs its own method to accept the data.  That method, in turn, uses one of the above text-only methods to add the field to the current line.  Here is the method to accept Boolean data.

```java
// The following (overloaded) method converts Boolean to text 
// (Java type char) and adds it to the current line (row).
    
public void addField(boolean b) {
     addField(b ? '1' : '0');
}
```

### Add-data methods, for numbers

These (overloaded) methods accept various **numeric types**, all converted to type **String** by the method listed above.  Not to worry!  Spreadsheet programs typically interpret these correctly as numbers.

```java
public void addField(byte b) {
     addField(Byte.toString(b));
}

public void addField(short s) {
     addField(Short.toString(s));
}

public void addField(long l) {
     addField(Long.toString(l));
}

public void addField(float f) {
     addField(Float.toString(f));
}

public void addField(double d) {
     addField(Double.toString(d));
}
```

### Closing method

```java
// The OpMode calls this method when finished logging data.
public void closeDataLogger() {
     writer.close();             // close the file
}
```

### Full Datalogger class

Putting these 6 pieces together, with the required import statements and member/variable declarations, gives the basic Java class posted [here](  ).
This class can be made somewhat more robust, and made to conform with proper Java programming guidelines.  The improved version is posted [here]( ).

Another improvement is to add a second default column: the time (in milliseconds) **between** data readings.  This avoids the need to later calculate the "delta" between chronological time readings.  This version, used for spreadsheets displayed below, is posted [here] (  ).

## Writing a log file, Part 2

Now we describe the OpMode that would operate the robot and specify the data to be logged.

For simplicity, this example uses a REV Control Hub with no connected devices (motors, servos or external sensors).  It logs data only from the Inertial Measurement Unit (IMU) contained in the Hub.  The key lines of code for Datalogging are described here.

### Set up Datalogger

```java
// Instantiate Datalogger class.  The parameter is the user-determined filename.
imuDL = new Datalogger(logFilename);
```

### Name the data fields

In this example, we gather only the **Z-angle** or "heading" from the IMU.  We also create another piece of data, a simple index that **counts** each reading.
 
```java
// Name the fields (column labels) generated by this OpMode.
imuDL.addField("Count");
imuDL.addField("IMU Heading Angle");
imuDL.newLine();                        // end first line (row)
```

### Collect the data

The following code appears inside a loop, such as `while (opModeIsActive())`.  The IMU provides angular orientation data in the order specified; here, the Z-angle is the **first** angle of "ZYX".
        
```java
angles = imu.getAngularOrientation(AxesReference.INTRINSIC, AxesOrder.ZYX, AngleUnit.DEGREES);
myHeading = angles.firstAngle;      // store Z-angle or heading
readCount ++;                       // increment the counter
```

### Add data to log file

These lines also appear in the same `while()` loop.

```java
// Populate the fields to be logged.  Must appear in the same order
// as the column labels, to ensure data is logged to the intended
// field name.
imuDL.addField(readCount);
imuDL.addField(myHeading);
imuDL.newLine();                // end the current set of readings
```

### Optional: add telemetry

This allows the user to monitor the Z-angle (heading) while the Control Hub rotates.

```java
// Show live telemetry on the Driver Station screen.
telemetry.addData("Count", readCount);
telemetry.addData("myHeading", "%.1f", myHeading);
telemetry.update();
```

### Close Datalogging

This housekeeping step should be performed when Datalogging is complete.

```java
imuDL.closeDataLogger();            // close Datalogger when finished
```

### Full OpMode

Putting these pieces together, with the required import statements and member/variable declarations, gives the basic Java OpMode posted [here](  ).

A slightly improved version uses a timer to log data on a regular interval, rather than 'as fast as the `while()` loop can cycle'.  It also adds some IMU status telemetry.   This version, used for spreadsheets displayed below, is posted [here] (  ).

## Transfer log file

After being closed (by the OpMode), the log file can be copied from the RC phone or Control Hub.

The simplest way is to plug the RC device into a computer via USB cable.  With the device connected for file transfer (Media Transfer Protocol or MTP mode), use the computer's file manager to locate the RC folder called FIRST/Datalogger.  Copy-and-paste the log file to the computer.

<i>Note: use the Control Hub's USB-C port, not the the Mini USB port.</i>

For users without Android Studio, skip directly to the [spreadsheet section](#import-to-spreadsheet).

## Optional: wireless transfer

It's also possible to connect the RC device wirelessly to a laptop (or desktop with Wi-Fi), using Android Studio.

The device must allow USB debugging, which can be turned on in Developer Settings.  Control Hubs allow this by default.

Also, the laptop must have Android Debug Bridge or "adb" installed.  This process is described in the FTC wiki at [this page] (https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Managing-a-Control-Hub#connecting-to-the-control-hub-using-wireless-adb).

A simple test of adb installation can be done in the Windows Command Prompt, opened by typing "cmd" (without quotes) at the search bar -- click the Windows 7 or Windows 10 icon at bottom left corner.  For **Control Hub**, type "adb connect 192.168.43.1:5555" at the command prompt, and wait for acknowledgement.

Connecting an **RC phone** via adb is a longer process.  Briefly, plug phone to laptop, and test for wired adb with "adb devices" (blank result OK).  With laptop and phone on same Wi-Fi network, airplane mode off, get phone IP address (e.g. 192.16.81.15).  With phone still plugged into laptop, MTP mode, open in Windows Explorer to verify.  At command prompt, type "adb tcpip 5555", repeat as needed until confirmed, unplug USB.

With the Control Hub or RC phone connected via adb, open Android Studio and click "Device Explorer" at right edge.  Navigate to device folder FIRST/Datalogger.  Right-click log file, choose "Save As...", navigate to laptop target folder, click Save or OK.  This copies the log file to the laptop target folder.

## Import to spreadsheet

Now the CSV file is stored on the computer.  Double-clicking the filename will open it in the default application, typically a spreadsheet program.
This tutorial covers Microsoft Excel and Google Sheets, two popular spreadsheet programs with built-in charting and graphing.

## Charting with Excel



## Charting with Google Sheets







