# \# Polanji Performance Test - JMeter

# 

# \## Project Overview

# This project simulates a \*\*performance test\*\* for Polanji's platform. It includes actions such as logging in, navigating to a course, completing a quiz, and reporting performance metrics.

# 

# \## Test Plan Details

# The test plan simulates the following steps for each user:

# 1\. \*\*Login\*\* using provided credentials.

# 2\. \*\*Navigate to Course\*\* (e.g., Python).

# 3\. \*\*Attempt the Quiz\*\*.

# 4\. \*\*Complete 10 questions\*\*.

# 5\. \*\*Finish and go to Homepage\*\*.

# 

# \### Test Types

# \- \*\*Smoke Test\*\*: 1 user, 1-minute duration.

# \- \*\*Load Test\*\*: 10 users, 5-minute duration.

# \- \*\*Stress Test\*\*: 50 users, 1-minute ramp-up.

# \- \*\*Spike Test\*\*: 100 users in 30 seconds.

# \- \*\*Soak Test\*\*: 5 users over 24 hours.

# 

# \## Instructions to Run the Test

# 

# \### 1. Prerequisites

# \- \*\*JMeter\*\*: Version 5.5 or higher.

# \- \*\*Java 11 or higher\*\*.

# \- Download \*\*JMeter\*\* from \[Apache JMeter](https://jmeter.apache.org/download\_jmeter.cgi).

# 

# \### 2. Load the Test Plan

# 1\. Open \*\*JMeter\*\*.

# 2\. Go to \*\*File → Open\*\* and select \*\*polanji\_performance.jmx\*\*.

# 

# \### 3. Execute the Test

# \- Click the \*\*Start\*\* button (green play) in JMeter to execute the test.

# 

# \### 4. Generate HTML Report

# After execution, generate the HTML report:

# ```bash

# jmeter -g results.jtl -o report/



