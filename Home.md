# Welcome to the SetDateTaken wiki!
A Windows command line program to set the **"Date Taken"** metadata in image file(s). The program will default to recursing through sub-directories, but this can be overridden through the use of wildcards in the given pathname parameter.

The pathname to be processed is supplied by the first command line parameter.

The date information is supplied as command line parameters: year, month, and day, where:

* second parameter--is a 4 digit year, 
* third parameter--is the month of the year (1..12), and 
* fourth parameter--is the day of the month (1..31). 

> **NOTE:** The program will error out if the date is invalid, for example day 31 in the month of September, or day 29 of February in a non-leap year.

***
## Usage
Executing the program with no parameters will display usage information:

![Displaying usage information](http://www.wtblock.org/images/save/SetDateTakenUsage1.jpg)

***
## Scenarios
There are several scenarios where "Date Taken" is either missing or incorrect:

* Older digital cameras required the user to set the date and time correctly.
* Downloading photographs from a web site will typically strip off metadata.

***
## Example
The following is an example of missing "Date Taken" due to downloading photographs from Facebook.

***
### Change "Date Taken" in the Whole Tree
Here is an example of the case where the photographs are downloaded from Facebook:

![Download from Facebook](http://www.wtblock.org/images/save/SetDateTakenExample.jpg)

The sub-directory **"2018.09.18"** looks like this:

![Download from Facebook sub-directoryh](http://www.wtblock.org/images/save/SetDateTakenExample2.jpg)

Running the command line without a wildcard will create a "Corrected" sub-directory for both of the above directories with the corrected files (original files are untouched). Here is the output illustrating the command line parameters and the output of the program:

![Running without a wild card](http://www.wtblock.org/images/save/SetDateTakenRun1.jpg)

All four files have been processed and the "Date Taken" for each is displayed. The pathname is a period (".") which indicates the current folder of the console is to be used (C:\temp\Camera Roll).

The folder now looks like this:

![Root folder data](http://www.wtblock.org/images/save/SetDateTakenResult0.jpg)

As you can see, a new folder is created called "Corrected" and the original files are not changed.

Here is the content of the "Corrected" folder:

![Folder results](http://www.wtblock.org/images/save/SetDateTakenResult1.jpg)

The files in the "Corrected" folder now have their "Date Taken" set.

The sub-directory "2018.09.18" also has a "Corrected" sub-directory that looks like this:

![The sub-directory's corrected folder](http://www.wtblock.org/images/save/SetDateTakenResult2.jpg)

These files also have the "Date Taken" set.

> **NOTE:** Since running the program without wild cards will recursively modify sub-directories, changing metadata is not committed to the original filename. In my case, I have about 30,000 files in my family album and making a simple mistake in folder name could be a disaster by changing the "Date Taken" in an entire tree of photographs. That actually happened to me, but I closed the command prompt quickly enough to avoid a major setback. In this example, since the "Date Taken" was changed to the expected value, I will move it to the original folder.

***
### Using a Wildcard to set "Date Taken"
If we reset the state back to the original state by deleting the two new "Corrected" folders and run the program again, only the root of the tree will be modified:

![Changing "Date Taken" with a wildcard](http://www.wtblock.org/images/save/SetDateTakenRun2.jpg)

The output illustrates the pathname with a wildcard **(.\FB_IMG_1533*.*)** which will block the recursion into the sub-directory **"2018.09.18"** because it does not match the wildcard and even if it did, the files in the sub-directory do not match the wildcard and would not be processed as a result. 


***
## Conclusion
Mitigating "Date Taken" issues can be assisted by these other programs on my GitHub site:

* [RenameByDate](https://github.com/wtblock/RenameByDate)...sets the "Date Taken" and renames the file to match the date.
* [DeltaDateTaken](https://github.com/wtblock/DeltaDateTaken)...finds the difference in hours between two image's "Date Taken" metadata.
* [OffsetHours](https://github.com/wtblock/OffsetHours)...will use the value found above to correct the "Date Taken" of image files.
* [ReadDateTaken](https://github.com/wtblock/ReadDateTaken)...will set the "Date Taken" by reading encoded date and time from the image filename.
* [FindMissingDateTaken](https://github.com/wtblock/FindMissingDateTaken)...will search given directory tree for images with missing "Date Taken" metadata.

***