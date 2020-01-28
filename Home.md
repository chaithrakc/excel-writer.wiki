# Excel Writer - Java Library
We often require the data in the excel files (preferred format), which is used by the Managers, Business Analysts, and others for viewing and manipulating the data to gain more insight. Excel files make the data helpful for effective decision making and to conclude. This Excel Writer Java library eliminates boilerplate code, written in automation tools that generate reports. It reduces approximately _100-150 lines_ of boilerplate code. Developers can concentrate more on the implementation of business logic rather than coding for report generation.


**TECHNOLOGIES**
***
* Java Features: Generics, Reflection APIs and Streams
* Apache POI


**APPLICATION**
***
we can add this Java library as a maven dependency in the automation, which has the requirement for report generation.


**SCALABILITY (FUTURE SCOPE)**
***
* Pagination in case of application wants to write data in parts
* Writing the data present in nested classes and data structures (such as Map, List and Set) into the report file
* Generating multiple excel files if data exceeds the maximum limit of excel file size


**SAMPLE CODE FOR USING THE LIBRARY**
***
` List<CategoryVO> categories= categorisation.getCategories(messageBody);ExcelWriter<CategoryVO> excelWriter = new ExcelWriter<>("C:\Report.xlsx",CategoryVO.class); excelWriter.renderData(categories);
excelWriter.generateExcelFile();`






