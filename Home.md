# This is a Wiki for assignment #FP2 in CS822
## Weekly Progress
## Week 1 (September 10 - 16, 2017)
* Installed Mercurial and Git on our systems.
* Created a GitHub repository for this project.
* Pushed ns-3.26 source files on the repository and did an initial commit.
* Added the course instructor as a collaborator.

## Week 2 (September 24 - 30, 2017)
* Installed the offline network simulator NetAnim for ns-3.
* Learnt the basics of Git and GitHub.
* Brushed up the knowledge of other RED queuing disciplines.
* Started reading the paper on DualQ Coupled AQM.

## Week 3 (October 1 - 7, 2017)
* Consulted the course instructor about the project.
* Got an insight into Curvy RED algorithm.

## Week 4 (October 8 - 14, 2017)
* Started reading the red-queue-disc.cc code.
* Tried running the codes in tutorial e.g. first.cc, second.cc etc
    
## Week 5 (October 15 - 21, 2017)
* Created red-vs-curvy example file.
* Modified red-queue-disc(.cc/.h) files.

## Week 6 (October 22 - 28, 2017)
* Discussed the issues of implementation with TAs.
* Added the logic to classify L4S and classical packets.

## Week 7 (October 29 - 4, 2017)
* Added dual-q-coupled-curvy-red-queue-disc.h file.
* Added and modified dual-q-coupled-curvy-red-queue-disc.cc file.

## Week 8 (October 5 - 11, 2017)
* Completed writing the code for dual-q-coupled-curvy-red.
* Added the ns-3-tcp-prague source files into the GitHub repository.
* Created an example file and executed it.
* Added the documentation for dual-q-coupled-curvy-red in src/traffic-control/doc. 

## Week 9 (October 12 - 18, 2017)
* Resolved issues raised by the TA.

#### List of files modified:
* `src/traffic-control/wscript`
* `examples/traffic-control/wscript`

#### List of files added:
* `src/traffic-control/model/dual-q-coupled-curvy-red-queue-disc.cc`
* `src/traffic-control/model/dual-q-coupled-curvy-red-queue-disc.h`
* `src/traffic-control/doc/dual-q-coupled-curvy-red.rst`
* `src/traffic-control/test/dual-q-coupled-curvy-red-queue-disc-test-suite.cc`
* `examples/traffic-control/dual-q-coupled-curvy-red-example.cc`