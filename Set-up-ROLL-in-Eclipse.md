This tutorial has been tested on the following distributions:
- Ubuntu 16.04 LTS, 64-bits
## Prerequisites

- Java Development Kit (only tested with JDK 8.0)
- [Eclipse Oxygen](https://eclipse.org/oxygen/)
- Javacc plugin in Eclipse
- Maven Integration for Eclipse
- [SPOT](https://spot.lrde.epita.fr) (only if you want to run some JUnit tests via autfilt in SPOT)

## Set up ROLL in Eclipse

1. Use following command to clone the repository to your local file system.

    `git clone https://github.com/ISCAS-PMC/roll-library`

2. Import roll-library as Maven Existing Projects.

Now you should be able to run ROLL as a java application by choosing run.main.ROLL as the main class.