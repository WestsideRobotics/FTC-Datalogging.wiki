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
- camera/recogniton data from TensorFlow Object Detection (TFOD)
- SDK methods (e.g. motor current)
- user input (gamepad data)
- OpMode variables
- Android/device data
- etc.

Data can change rapidly, often too fast for detailed evaluation from telemetry or human observation.  Also, it can be hard to determine the inter-relationships among various data sources.

Spreadsheets and graphing are common tools for evaluating data.  This tutorial describes three steps:
- Write the data to a file, during the OpMode
- Transfer the completed log file to a computer
- Import and evaluate the data in a spreadsheet

## Writing a log file, Part 1

First we create a Java program or class to be used by any OpMode for writing data to a log file.  This code can be typed or copied into OnBot Java (OBJ), to be used later by an OBJ OpMode or a custom Block called a **myBlock**.  MyBlocks are covered in a [separate tutorial](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Custom-FTC-Blocks-(myBlocks)).

Creating such a 'utility' class allows each OpMode to use only minimal commands to implement Datalogging.  Most of the preparation and work is done by this utility class, called Datalogger.  Its code is described here in six sections.

### Constructor

A Java constructor runs once, when the class is set up or instantiated in the user's OpMode.

```java
 public W_Datalogger_v01 (String fileName) {
        // Build the path with the filename provided by the calling OpMode.
        String directoryPath    = "/sdcard/FIRST/DataLogger";
        String filePath         = directoryPath + "/" + fileName + ".csv";
        new File(directoryPath).mkdir();  // create the directory if needed
        // Set up the file and first line (will contain column headings).
            writer = new FileWriter(filePath);
            lineBuffer = new StringBuffer(128);
        timeBase = System.currentTimeMillis();
        addField("time");                // first/default column heading
    }   // end constructor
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
    }
```

### Add-data methods, for text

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

```java
    // The following (overloaded) methods convert Boolean and numeric data
    // to text (type char or String) and add it to the current line (row).
    
    public void addField(boolean b) {
        addField(b ? '1' : '0');
    }
```

### Add-data methods, for numbers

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

Putting these 6 pieces together, with the required import statements and member/variable declarations, gives the basic Java class posted [here](  ).
This class can be made somewhat more robust, and made to conform with proper Java programming guidelines.  The improved version is posted [here]( ).

Another improvement is to add a second default column: the time (in milliseconds) between data readings.  This avoids the need to later calculate the "delta" between chronological time readings.  This version, used for spreadsheets displayed below, is posted [here] (  ).

## Writing a log file, Part 2

Now we describe the OpMode that operates the robot and specifies the data to be logged.

For maximum simplicity, this example uses a REV Control Hub with no connected devices (motors, servos or external sensors).  It logs data only from the Inertial Measurement Unit (IMU) contained in the Hub.  The key lines code for Datalogging are described here.

### Set up or instantiate Datalogger

```java
 // Instantiate Datalogger class.
        imuDL = new W_Datalogger_v01(logFilename);
```

### Name the data fields

```java
  // Name the fields (column headings) generated by this OpMode.
        imuDL.addField("Count");
        imuDL.addField("IMU Heading Angle");
        imuDL.newLine();                        // end first line (row)
```

### Collect the data

The following code appears inside a loop, such as `while (opModeIsActive())`.
        
```java
            if (dataTimer.time() > logInterval)  {
            
                angles = imu.getAngularOrientation(AxesReference.INTRINSIC, AxesOrder.ZYX, AngleUnit.DEGREES);
                myHeading = angles.firstAngle;      // store Z-angle or heading
                readCount ++;
```

### Add data to log file

```java
 // Populate the fields to be logged.  Must appear in the same order
                // as the column headings, to ensure data is logged to the intended
                // field name.
                imuDL.addField(readCount);
                imuDL.addField(myHeading);
                imuDL.newLine();                // end the current set of readings
```

### Optional: add telemetry

This allows the user to see the Hub's Z-angle while rotating it.

```java
   // Show live telemetry on the Driver Station screen.
                telemetry.addData("Count", readCount);
                telemetry.addData("myHeading", "%.1f", myHeading);
            
                telemetry.addData("IMU status", imu.getSystemStatus().toShortString());
                telemetry.addData("IMU calibration status", imu.getCalibrationStatus().toString());
            
                telemetry.update();
```

### Close Datalogging

	This housekeeping step should be performed when Datalogging is complete.

```java
        imuDL.closeDataLogger();            // close Datalogger when finished
```


Putting these pieces together, with the required import statements and member/variable declarations, gives the basic Java OpMode posted [here](  ).

A slightly improved version uses a timer to log data on a regular time interval, rather than 'as fast as the while() loop can cycle'.  It also adds some IMU status telemetry.   This version, used for spreadsheets displayed below, is posted [here] (  ).

## Transfer log file

After being closed, the log file can be copied from the RC phone or Control Hub.

The simplest way is to plug the RC device into a computer via USB cable.  With the device set to connect for file transfer (Media Transfer Protocol or MTP), use the computer's file manager to locate the RC folder called FIRST/Datalogs.  Copy the log file to the computer.

Note: use the Control Hub's USB-C port, not the the Mini USB port.

For users without Android Studio, skip directly to the [spreadsheet section](#import-to-spreadsheet).

## Optional: wireless transfer

It's also possible to connect the RC device wirelessly to a computer, using Android Studio.

The device must allow USB debugging, which can be turned on in Developer Settings.  Control Hubs allow this by default.

And the computer must have Android Debug Bridge or "adb" installed.  This process is described in the FTC wiki at [this page] (https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Managing-a-Control-Hub#connecting-to-the-control-hub-using-wireless-adb).

A simple test of adb installation can be done in the Windows Command Prompt, which can be opened by typing "cmd" (without quotes) at the search bar -- click the Windows 7 or Windows 10 icon at bottom left corner.  At the command prompt, type "adb connect 192.168.43.1:5555" for Control Hub.  The prompt should acknowledge the connection.

Connecting an RC phone via adb is a longer process.  Briefly, test for wired adb with "adb devices" (blank result OK).  With laptop and phone on same Wi-Fi network, airplane mode off, get phone IP address (e.g. 192.16.81.15).  Plug phone to laptop, MTP mode, open in Windows Explorer.  At command prompt, "adb tcpip 5555", repeat as needed until confirmed.  Unplug USB.

With the Control Hub or RC phone connected via adb, open Android Studio and click "Device Explorer" at right edge.  Navigate to device folder FIRST/Datalogs.  Right-click log file, choose "Save As...", navigate to laptop target folder, click OK.  This copies the log file to the laptop target folder.

## Import to spreadsheet

Now the CSV file is stored on the computer.  Double-clicking the filename will open it in the default application, typically a spreadsheet program.
This tutorial covers Microsoft Excel and Google Sheets, two popular spreadsheet programs with built-in charting and graphing.
## Charting with Excel

## Charting with Google Sheets







