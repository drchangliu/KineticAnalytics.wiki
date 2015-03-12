# Welcome to Team Kinect's wiki! #

## Monetization ##

https://docs.google.com/presentation/d/1PhMZa7uaQJShX1ZXrurC_DULiixlffe_6wDHVkH0m1I/edit#slide=id.g8dddc91e3_0126
## About our Team ##
Team Kinect is a three man team comprised of Gary Grant, Sergio Gonzalez, and Trevor Bennett. The Kinect application we work with serves the ultimate goal of allowing users to record patients as they play a kinect game, in order to calculate an accurate lower bound on energy expended. This is already a process that has been put into practice using motion capture devices, however the Kinect has the advantage of costing around under $200 and requires little setup work on the part of the, whereas motion capture devices cost tens of thousands of dollars at the low end, and requires far more effort on the part of the patient.


### Members and Preferences ###

[Trevor Bennett](https://bitbucket.org/liuc/cs456/src/master/f14.hwa/tb684611-hwa.txt) - OAK-ID: tb684611 | Bitbucket: Trevor_Bennett

[Sergio Gonzalez](https://bitbucket.org/liuc/cs456/src/master/f14.hwa/sg108809-hwa.txt) - OAK-ID: sg108809 | Bitbucket: sgonzalez11

[Gary Grant](https://bitbucket.org/liuc/cs456/src/master/f14.hwa/gg209210.txt) - OAK-ID: gg209210 | Bitbucket: cdrgary

###Latest Build###
* [1/29/2015](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/KinecticAnalytics0129.exe)

####Older Builds####
* [Final sprint demo](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/outputmod.exe)

### Presentations ###

* [Using Visual Studio](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/kinect_presentation.pptx)
* [Sprint 2 Retrospective](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/Kinect_Sprint_1016.pptx)
* [SDK Presentation](http://1drv.ms/1wnhuWH)
* [Final Presentation](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/TeamKinectFinal.pptx)


### Meeting Times ###
* Monday 6:00pm in ARC
* Tuesday 6:00pm in ARC

### Client ###
* Dr. Chang Liu on behalf of Dr. Lee Hong

##Specializations ##
* UI functionality and application integration - Trevor Bennett
* Energy Expenditure and Bio-mechanics - Sergio Gonzalez
* Data Storage, Management, and Playback - Gary Grant

## Technologies Used ##
* Visual Studio: IDE used for developing in C++
* Kinect: Since our project is using the kinect to measure energy expenditure, it is a vital tool
* The Kinect SDK, which serves as the entire framework for which our development is built around
* DirectX SDK

## Technology Needs ##
* A Kinect
* Kinect SDK
* Visual Studio

## Considered Technologies ##

* JIRA as a sprint planning pool. Worth looking into as product backlog grows
	* Team has decided product backlog is not significant enough to warrant JIRA. 
* OpenKinect framework for kinect. Using this may be inevitiable as we continue deeper into development.
	* Update - Decision made to not use OpenKinect. Slightly better developed as of now, but considered buggy, and has largely been abandoned by the developers.

### Tentative sprint goals###
* Top Priority : Remove the data spikes caused by kinect mismeasurements - Trevor
* Fix out of bounds error - Sergio
* Major re-factoring of main interface file - Gary
* Reimplement height feature, use to better approximate user weight
* Fix bug causing lower bound energy expended value to be consistently off by some large constant factor

* [Sprint Goal Layout](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/Sprint%20Goals.docx)

### Project ###
* live demonstration of data input from kinect
* Record and Stop buttons from the data input visualization
* Ability for a user to be able to delete kinect recordings
* Ability to export input data to spreadsheet for analysis (note: team discussed on 9/30/14, this story may be too large and we may end up splitting this into multiple stories. Will discuss in further detail after start->stop implementation is completed)

## Releases ##

#### Build Instructions ####
* Build must be performed in Visual Studio due to the extensive project dependency on the Kinect SDK.
* Kinect SDK must be downloaded and the libraries must be added to project dependencies list in Visual Studio in order to build the application.

#### Downloads ####
* Initial "Hello World" app: https://bitbucket.org/liuc/capstone.f14.kinect/downloads/hello.exe
* Sprint 2 end of retro app (data points): https://bitbucket.org/liuc/capstone.f14.kinect/downloads/KinectMeasure.exe

#### Requirement Document ####
* [View](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/CS4560Technical.docx)
* [Part 2](https://bitbucket.org/liuc/capstone.f14.kinect/downloads/FinalReport.docx)

## Initial Client Questions (Updated with Responses)##
* First and foremost, what is our first use case that needs to be met?
	* Client response (Hong): Our most important goal is excel exportable joint-wise x, y, z data, as before we can do any work with energy expenditure, this needs to be implemented.
* What is a reasonable time frame for us to set up the initial code base and complete the first case?
	* Client Response (Liu): Needs to be complete by sprint 2 retrospective
* How many man hours do you think it will take for us to reach this goal?
	* Client Response (Liu): The progress will determine the scope of the project, not the other way around, but an MVP is expected by week 12 at the latest.

####full coverage scenario####
1. John, an end user, starts up a Kinect game for a patient to play.​

2. John then starts up the calorie expenditure application and waits for the application to detect the patient’s skeleton.​

3. After the application informs John that the skeleton is being tracked, he instructs the patient to begin playing the Kinect game.

4. After completing a round of the Kinect game, John instructs the patient to stop and John stops the recording. ​

5. John then opens the data file generated in excel, and verifies that the patient’s movements were recorded successfully. ​

6. John executes the playback feature of the app and selects the newly generated data file, and shows the patient his recorded joint movements.


## Real Usage ##

* Client testing and client-patient testing

* Contact Vis-Arts department and reach out to students who would like to use the application for its human motion cpature playback functionality.

## Analytics Goals ##

* Computer Memory usage over time - Top Priority as the application generates and dumps potentially gigabytes of data
* CPU usage % and idle % - Useful, although application is rather CPU efficient as its frame bound
* Frame Count - Important in context of Mem usage over time

 
## Meeting Minutes ##

[Minutes for 1/29/15](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/1-29-15)

[Minutes for 1/27/15](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/1-27-15)

[Minutes for 1/22/15](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/1-22-15)

[Minutes for 1/21/15](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/1-21-15)

[Minutes for 1/19/15](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/1-19-15)

[Minutes for 1/13/15](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/1-13-15)
________________________________________

[Minutes for 9/22/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/2-22-14)

[Minutes for 9/25/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/2-25-14)

[Minutes for 9/30/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/2-30-14)

[Minutes for 10/7/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/10-7-14)

[Minutes for 10/7/14 (After Class)](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/10-7-14%20after%20class)

[Minutes for 10/14/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/10-14-14)

[Minutes for 10/16/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/10-16-14)

[Minutes for 10/21/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/10-21-14)

[Minutes for 10/27/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/10-27-14)

[Minutes for 11/4/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/11-4-14)

[Minutes for 11/11/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/11-11-14)

[Minutes for 11/13/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/11-13-14)

[Minutes for 11/18/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/11-18-14)

[Minutes for 11/20/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/11-20-14)

[Minutes for 11/24/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/11-24-14)

[Minutes for 12/2/14](https://bitbucket.org/liuc/capstone.f14.kinect/wiki/minutes/12-2-14)

