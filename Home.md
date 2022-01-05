
## Introduction

1-3-2022  second draft - in process
<br>12-29-2021  FIRST DRAFT 

This basic tutorial shows how to **store live robot data** in a dedicated log file on the RC device, ready for **spreadsheet** evaluation and charting.

A similar feature has long been available in the Education version of LEGO Mindstorms software, used by FIRST LEGO League teams.

Advanced FTC teams sometimes develop custom data solutions with Android Studio.  This tutorial aims to make basic Datalogging available to less experienced teams using **OnBot Java** and **FTC Blocks**.  It may also inspire a development effort to incorporate broader Datalogging capability into the FTC SDK.

## Data Sources

An FTC robot can generate data from many sources:

- digital sensors (e.g. touch sensor)
- analog sensors (e.g. potentiometer)
- standalone I2C sensors (e.g. color sensor)
- built-in I2C Inertial Measurement Unit (IMU)
- encoders (DC motor, odometry)
- camera/navigation data from Vuforia
- camera/recognition data from TensorFlow Object Detection (TFOD)
- SDK/controller methods (e.g. motor current)
- user input (gamepad data)
- OpMode variables and index values
- Android/device data
- programmed timers
- etc.

Data can accumulate and change rapidly, often too fast for detailed evaluation from telemetry or human observation.  Also, it can be hard to determine the linked relationships among various data sources.

**Spreadsheets and graphing** are common tools for evaluating data.  This tutorial describes three steps:
- Write the data to a file, during the OpMode
- Transfer the completed log file to a computer
- Import and evaluate the data in a spreadsheet

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Writing a log file, Part 1

To prepare, we create a Java program or <i>class</i>, containing commands or <i>methods</i> to be used by any OpMode for writing data to a log file.  Create this program in OnBot Java (OBJ), to use it later in an OBJ OpMode or to support custom Blocks called **myBlocks**.  MyBlocks are described in a [separate tutorial](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Custom-FTC-Blocks-(myBlocks)) at the FTC wiki.

Creating such a 'utility' class allows each OpMode to use simple commands, or <i>methods</i>, to implement Datalogging.  Most of the preparation and work is done by the methods of this utility class, called Datalogger.

Ultimately the log file will contain multiple lines of text, where each line is a set of Comma Separated Values (CSV).  To build this file, the OpMode uses one Datalogger method to append, or add, each data value to a single line of text.  The OpMode uses another method to write that line to the log file, with an automatically included timestamp. This process is repeated to build up a record over time, then the OpMode uses a final method to close the datalog.

The Datalogger class' key lines of code are described here in six sections.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Constructor

A Java constructor runs once, when the class is set up or **instantiated** in the user's OpMode.  This constructor's only parameter is the user-specified name of the target datalog file.

```java
public Datalogger (String fileName) {

     // Build the path with the filename provided by the calling OpMode.
     String directoryPath    = "/sdcard/FIRST/Datalogs";
     String filePath         = directoryPath + "/" + fileName + ".csv";
   
     new File(directoryPath).mkdir();  // create the directory if needed
   
      // Set up the file and first line (will contain column headings).
      writer = new FileWriter(filePath);
      lineBuffer = new StringBuffer(128);
      timeBase = System.currentTimeMillis();
      addField("Time");                // first/default column heading

}     // end constructor
```

<i>Note: the FileWriter() and StringBuffer() tasks need exception handling, omitted here for clarity.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### NewLine method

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

     // Divide milliseconds by 1,000 to log seconds, in field named Time.
     // The math expression has Java type "long", hence the 1000.0 decimal.
     addField(String.format("%.3f",(milliTime - timeBase) / 1000.0));

}    // end newLine() method
```

<i>Note: the writer.write() task needs exception handling, omitted here for clarity.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### AddField methods, for text

The Datalogger utility class builds a datalog file containing **only text**, separated by commas.  Text can be of Java type `String` or `char`, handled by these two methods.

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

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### AddField method, for Booleans

Each non-text data type needs its own method to accept the data, and convert it into Java type `String` or `char`.  That method, in turn, uses one of the above text-only methods to **append the field** to the end of the current line.

Here is the method to accept Boolean (true/false) data.

```java
// The following (overloaded) method converts Boolean to text 
// (Java type char) and adds it to the current line (row).
    
public void addField(boolean b) {
     addField(b ? '1' : '0');
}
```

If the parameter b is true, the character '1' is logged.  Otherwise the character '0' is logged.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### AddField methods, for numbers

These (overloaded) methods accept various **numeric types**, all converted to type `String` for the method listed above.  Not to worry!  Spreadsheet programs typically interpret these correctly as numbers.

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

Note that `int` values will be processed as `long`, through Java's implicit type casting or type promotion.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Closing method

```java
// The OpMode must call this method when finished logging data.
public void closeDataLogger() {
     writer.close();             // close the file
}
```

<i>Note: the writer.close() task needs exception handling, omitted here for clarity.</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Full Datalogger class

The above 6 code sections are put together with their required import statements, member/variable declarations and exception handling.  This gives a complete, basic Java class posted here as [W_Datalogger_v01.java](https://github.com/WestsideRobotics/FTC-Datalogging/blob/main/Examples/W_Datalogger_v01.java).

Connect your programming laptop to a Control Hub, or to an RC phone with Expansion Hub.  The robot's active Configuration must include the built-in IMU, with its default name "imu".  (This should already be present.)

In OnBot Java, click the large plus-sign to create a new file named Datalogger.java.  Empty its contents, then copy-and-paste the posted Example code into that file. Click the wrench icon "Build Everything" and wait for the acknowledgement "Build Successful".

Study the Java code and its comments.  Add any comments you think will help you and your teammates later.

This simple class can be improved to meet Java programming guidelines for encapsulation, and to improve exception handling.  The improved version is posted here as [W_Datalogger_v02.java](https://github.com/WestsideRobotics/FTC-Datalogging/blob/main/Examples/W_Datalogger_v02.java).

Another improvement is to add a second default column: the time (in milliseconds) **between** data readings.  This avoids the need to later calculate the "delta" between chronological time readings.  This version, used for spreadsheets displayed below, is posted here as [W_Datalogger_v03.java](https://github.com/WestsideRobotics/FTC-Datalogging/blob/main/Examples/W_Datalogger_v03.java).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Writing a log file, Part 2

Now we describe a **user's OpMode** that could operate the robot and log the specified data.

For simplicity, this example uses a REV Control Hub or Expansion Hub with no connected devices (motors, servos or external sensors).  It logs data only from the **Inertial Measurement Unit (IMU)** contained in the Hub.  The key lines of code for Datalogging are described here.

For **FTC Blocks** users, myBlocks can be created with the following Java code sections, in various arrangements.  The FTC wiki contains a [tutorial on myBlocks](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Custom-FTC-Blocks-(myBlocks)).

At a minimum, myBlocks should be provided for the Datalogger **instantiation** and its **methods** addField(), newLine() and closeDataLogger().  Use annotations with detailed comments/documentation describing how to use these myBlocks.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Set up Datalogger

```java
String datalogFilename = "myDatalog_001";   // modify name for each run

// Instantiate Datalogger class.
imuDL = new Datalogger(datalogFilename);
```

Edit the logfile name for each run.  A repeated name will over-write the previous datalog.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Name the data fields

In this example, we gather only the **Z-angle** or "heading" from the IMU.  We also create another piece of data, a simple index that **counts** each reading.
 
```java
// Name the fields (column labels) generated by this OpMode.
imuDL.addField("Count");
imuDL.addField("IMU Heading Angle");
imuDL.newLine();                        // end first line (row)
```

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Collect the data

The following code appears inside a loop, such as `while (opModeIsActive())`.  The IMU provides angular orientation data in the order specified; here, the Z-angle is the **first** angle of "ZYX".
        
```java
angles = imu.getAngularOrientation(AxesReference.INTRINSIC, AxesOrder.ZYX, AngleUnit.DEGREES);
myHeading = angles.firstAngle;      // store Z-angle or heading
readCount ++;                       // increment the counter
```

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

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

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Optional: add DS telemetry

Driver Station (DS) telemetry allows the user to monitor the Z-angle (heading) while manually rotating the Control Hub or Expansion Hub.

```java
// Show live telemetry on the Driver Station screen.
telemetry.addData("Count", readCount);
telemetry.addData("myHeading", "%.1f", myHeading);
telemetry.update();
```

These optional telemetry commands send data only to the Driver Station (DS) screen, not to the datalog file.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Looping for time

Instead of looping 'forever', you could collect data for a specific amount of time by using a **custom timer** for the `while()` loop.

In a linear OpMode, the corresponding Java code can look like this:

```java
// Put these 2 lines before waitForStart().
ElapsedTime logTimer = new ElapsedTime(ElapsedTime.Resolution.SECONDS);
double logDuration = 5;	   // time limit in seconds

logTimer.reset();	   // put this immediately before the while() loop
while (logTimer.time() < logDuration && opModeIsActive()) {

     // collect and log data here, optional to show DS telemetry 

}
```

Blocks programmers can refer to this [loop timer example](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers-in-FTC-Blocks#1-loop-for-time).  It's part of an FTC Wiki tutorial on [FTC Timers](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Timers-in-FTC-Blocks), useful for Blocks and Java programmers.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Close Datalogging

This housekeeping step must be performed when Datalogging is complete.

```java
imuDL.closeDataLogger();            // close Datalogger when finished
```

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

### Full OpMode

Putting these pieces together, with the required import statements and member/variable declarations, gives the complete, basic Java OpMode posted here as [W_DL_OpMode_IMU_v01.java](https://github.com/WestsideRobotics/FTC-Datalogging/blob/main/Examples/W_DL_OpMode_IMU_v01.java).

In OnBot Java, click the large plus-sign to create a new Autonomous OpMode named DL_OpMode_IMU_v01.java or your own preferred filename.  Empty its contents, then copy-and-paste the posted Java code into your OpMode file. Click the wrench icon "Build Everything" and wait for the acknowledgement "Build Successful".

Study the Java code and its comments.  Add any comments you think will help you and your teammates later.

If you copied all three versions of the Datalogger class, select the desired version in two places:

```java
W_Datalogger_v01 imuDL;             // can update to v02 or v03
    
// Instantiate Datalogger class.  Can update to v02 or v03.
imuDL = new W_Datalogger_v01(datalogFilename);
```        

A slightly improved version uses a timer to log data on a **regular interval**, rather than 'as fast as the main loop can cycle'.  It also adds some IMU status telemetry.  This version, used for spreadsheets displayed below, is posted here as [W_DL_OpMode_IMU_v02_timed.java](https://github.com/WestsideRobotics/FTC-Datalogging/blob/main/Examples/W_DL_OpMode_IMU_v02_timed.java).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Run the OpMode

On the paired Driver Station (DS) device, select the new Autonomous OpMode.

Touch INIT, wait for acknowledgement (ready for Start).

After touching the Start button, **slowly rotate** the Control Hub or Expansion Hub counter-clockwise (to the left), by hand.  When it has rotated about 90 degrees, touch the Stop button on the DS device.

The test is done!  At this point there should be a new log file on the RC device, in the folder FIRST/Datalogs.

Run only as long as needed.  At some point the RC device could "time out" and crash, possibly failing to close the datalog.

Do not run the OpMode while the RC device is connected via USB cable (in file transfer or MTP mode) to a Windows laptop.  The datalog file will be created, but no data will be logged to the file.

It's OK to run the OpMode while the RC device is (optionally) connected wirelessly via Android Debug Bridge (adb), described below.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Transfer log file

After being closed (by the OpMode), the log file can be copied from the RC phone or Control Hub.

The simplest way is to plug the RC device into a computer via USB cable.  With the device connected for file transfer (Media Transfer Protocol or MTP mode), use the computer's file manager to locate the RC folder called FIRST/Datalogs.  Copy-and-paste the log file to the computer.

<i>Note: use the Control Hub's USB-C port, not the the Mini USB port.</i>

If that's convenient enough for you, skip directly to the section called [Import to spreadsheet](#import-to-spreadsheet).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Optional: connect with adb

It's possible to connect the RC device wirelessly to a laptop (or desktop with Wi-Fi).  The RC device must allow **USB debugging**, which can be turned on in Developer Settings.  Control Hubs allow this by default.

Also, the laptop must have **Android Debug Bridge** or "adb" installed.  Installing adb is described many places online, and in the FTC wiki at [this page](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Managing-a-Control-Hub#connecting-to-the-control-hub-using-wireless-adb).

On the laptop, click the Windows 7 or Windows 10 icon at bottom left corner.  In its search bar, type `cmd` to open the Windows **Command Prompt** window.

To test whether adb is already installed, type `adb devices`.  An error message will appear if adb is not installed; otherwise a list of devices may appear (OK if blank, for now).

To connect a **Control Hub**, type `adb connect 192.168.43.1:5555` at the command prompt, and wait for acknowledgement.

Connecting an **RC phone** via adb can be done in two ways: with Wi-Fi Direct, or with standard Wi-Fi.

- For both methods, plug RC phone into laptop with USB cable; optional to set file transfer (MTP) mode.  If a pop-up appears, check the box to allow USB Debugging.

- At the command prompt, type `adb tcpip 5555`.  Wait for message "restarting in TCP mode port: 5555".  Optional to confirm wired connection with `adb devices`.  Unplug the USB cable.  

- **Wi-Fi Direct method:** open the FTC RC app.  Connect the laptop's Wi-Fi to the RC phone's network, as usual for Blocks/OnBot Java programming.  At the command prompt, type `adb connect 192.168.49.1:5555`; receive confirmation.

- **Standard Wi-Fi method:** with laptop and phone on the same standard Wi-Fi network, Airplane Mode off, get (from Settings) the phone's IP address (e.g. 192.168.1.15).  Type `adb connect 192.168.1.15:5555`, using the phone's actual IP address; receive confirmation.

- For both methods, optional to confirm wireless connection with `adb devices`.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Optional: wireless transfer with adb

With adb in place, copying a file from the connected device to your laptop can be done with a single "pull" command.  For example:

`adb pull /sdcard/FIRST/Datalogs/myDatalog_001.csv C:\Users\Chris\Documents`

The 'source' field is the datalog **filename** on the RC device.  The 'target' field is the desired destination **folder** on your laptop.  

And yes, it is really that easy.  (There's also a "push" command.)

Some notes:

- Uppercase/lowercase is optional, but pay attention to forward- and back-slashes.

- Datalog files with the same name will be overwritten in the target folder.  Use the sample OpMode's `datalogFilename` variable to uniquely name each CSV file.

- If a folder or file name contains a space (blank character), enclose the entire pathname in double-quotes.  For example, "C:\Users\Public\My Documents".

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Optional: wireless transfer with Android Studio

You could transfer the datalog file with Android Studio, used here for its file manager, not for programming.  These steps are not as fast as "adb pull", but the file manager allows you to see and navigate the source and target folders.

With the Control Hub or RC phone connected via adb, open Android Studio (any project) and click ["Device Explorer"](https://raw.githubusercontent.com/wiki/WestsideRobotics/FTC-Datalogging/images/AS-01-marked.png) at right edge.  

In Device Explorer, navigate to the device folder [FIRST/Datalogs](https://raw.githubusercontent.com/wiki/WestsideRobotics/FTC-Datalogging/images/AS-02-marked.png).

Right-click the log file, choose ["Save As..."](https://raw.githubusercontent.com/wiki/WestsideRobotics/FTC-Datalogging/images/AS-03-marked.png).  At the next window, navigate to the [laptop target folder](https://raw.githubusercontent.com/wiki/WestsideRobotics/FTC-Datalogging/images/AS-04-marked.png), click OK.

This [copies the log file](https://raw.githubusercontent.com/wiki/WestsideRobotics/FTC-Datalogging/images/AS-05-marked.png) to the laptop target folder, confirmed with [Windows Explorer](https://raw.githubusercontent.com/wiki/WestsideRobotics/FTC-Datalogging/images/AS-06-marked.png).

To **refresh** the directory listing, re-select the RC device from the top pull-down menu, just below the heading "Device File Explorer".

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Import to spreadsheet

Now the CSV file is stored on the computer.  The goal is to import this data to a **spreadsheet program** for evaluation.  This tutorial covers Microsoft Excel and Google Sheets, two popular spreadsheets with built-in charting and graphing.

For the following example datalog, the OpMode was started, then the REV Control Hub was manually (slowly) rotated past 90 degrees, then the OpMode was stopped.  This took about 15 seconds overall.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Charting with Excel

On the computer, double-clicking the CSV filename may automatically open it in the default application such as Microsoft Excel (if installed).  Or, right-click and choose "Open with...", then choose Excel.

The file will open, showing several columns and many rows of data.  Click on the column heading (letter C or D) over "IMU Heading Angle"; this is the data to be charted.

<p align="center">[[/images/Excel-01-marked.png|Excel-01-marked]]

Click the top menu item "Insert", circled above in yellow.  Then click on the icon for charts (see green arrow).  Then click the basic 2-D Line style, circled in yellow.

This will insert a simple line graph of the IMU heading data, as shown below.

<p align="center">[[/images/Excel-02-orig.png|Excel-02-orig]]

**That's it!**  You have successfully stored and charted data from an FTC robot.

If you "Save As" Excel format, your original CSV file will not be affected.

Excel locks any open file.  Close Excel, or the open CSV file, to allow an `adb pull` of another datalog with the same filename.  Or, use the sample OpMode's `datalogFilename` variable to uniquely name each CSV file.

Excel offers many more data evaluation features, beyond the scope of this tutorial.  You are encouraged to learn and explore those features, ultimately providing a better understanding of robot performance.  This may help you with troubleshooting, optimization and robot design.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Charting with Google Sheets

In the Chrome browser, type "sheets.google.com".  Then click the large **plus sign** in the lower right corner, as shown below.

<p align="center">[[/images/Sheets-01-marked.png|Sheets-01-marked]]

This creates and opens a new untitled spreadsheet.  As shown below in yellow, click "File", then "Import".  Then click "Upload".  

<p align="center">[[/images/Sheets-02-marked.png|Sheets-02-marked]]

Drag the CSV data file from Windows Explorer to the rectangle shown, or click the blue "Select a file.." box to manually find and select the CSV data file.

For this example, the default settings are good, as shown by the yellow check-marks below.  Click "Import data".
 
<p align="center">[[/images/Sheets-03-marked.png|Sheets-03-marked]]

The file will open, showing several columns and many rows of data.  Click on the column heading (letter C or D) over "IMU Heading Angle"; this is the data to be charted.

As shown below, click "Insert", then "Chart".  This will insert a simple line graph of the IMU heading data, as shown below.
  
<p align="center">[[/images/Sheets-04-marked.png|Sheets-04-marked]]

**That's it!**  You have successfully stored and charted data from an FTC robot.

At top left, type a filename to replace "Untitled spreadsheet".  There's no "save" button; Sheets changes are automatically saved online.

Google Sheets offers many more data evaluation features, beyond the scope of this tutorial.  You are encouraged to learn and explore those features, ultimately providing a better understanding of robot performance.  This may help you with troubleshooting, optimization and robot design.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

## Summary

Teams using FTC Blocks and OnBot Java can use Datalogging to solve problems and improve robot performance.  Teams using Android Studio can use all the same Java code described above.

FTC students will benefit from this valuable skill, widely used in professional fields such as engineering, scientific research, medicine, social media and marketing, business management, and many more.

You are encouraged to submit and describe other examples that worked for you.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Datalogging/wiki#introduction]]</i><p>

***

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>




