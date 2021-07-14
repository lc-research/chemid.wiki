# Installation Instructions

1. Clone github repository of chemid

`git clone https://github.com/lc-research/chemid.git`

2. Change directory to chemid folder

`cd chemid`

3. Build the API with Maven 3

`mvn clean install`

4. Execute the following command to run “structure” module

`java -jar .\structure\target\structure-1.0.jar`

5. Use a RESTful API client such as **PostMan** to test the API. Refer to RESTful API page for more information on POST parameters