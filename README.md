TTB Label Compliance Analyzer
Overview
The TTB Label Compliance Analyzer is a prototype web application developed to assist Alcohol and Tobacco Tax and Trade Bureau (TTB) compliance agents in reviewing alcohol beverage label applications.
The application uses AI-powered image analysis to extract information from beverage labels and automatically compares the extracted values against application data entered by the reviewer.
The goal is to reduce manual verification work by identifying matching and mismatching label attributes, allowing compliance agents to focus on more complex review tasks.
________________________________________
Features
Label Image Upload
Upload alcohol beverage label images in supported formats:
•	JPG 
•	JPEG 
•	PNG 
AI-Powered Label Analysis
The application uses OpenAI Vision capabilities to extract:
•	Brand Name 
•	Class / Type Designation 
•	Alcohol Content
•	Net Contents 
•	Bottler / Producer Information 
•	Country of Origin (when available) 
•	Government Warning Presence 
Compliance Comparison
The system compares application values against values extracted from the label.
Supported comparisons include:
•	Brand Name 
•	Class / Type 
•	Alcohol Content 
•	Net Contents 
Fuzzy Matching
The comparison engine normalizes text values to reduce false mismatches caused by:
•	Uppercase vs lowercase differences 
•	Apostrophes 
•	Minor formatting differences 
Example:
STONE'S THROW
Stone's Throw
Evaluates as:
MATCH
Compliance Results
The application displays:
•	Match / Mismatch status for each field 
•	Extracted label values 
•	Government Warning detection status 
Logging
Application activity is logged using a custom .NET logging utility.
Log types:
•	Information 
•	Warning 
•	Error 
________________________________________
Technology Stack
Front-End
•	ASP.NET MVC 5 
•	Razor Views 
•	Bootstrap 5 
•	jQuery 
Back-End
•	C# 
•	.NET Framework 4.8 
•	ASP.NET MVC 
Database
•	Microsoft SQL Server 
AI Services
•	OpenAI Vision API 
Data Access
•	ADO.NET 
________________________________________
Project Structure
Controllers
│
├── HomeController
├── LabelController

Models
│
├── ReviewRequestModel
├── LabelAnalysisModel
├── ComparisonResult

Services
│
├── OpenAIService
├── OCRService (optional)
├── ComparisonService

Data
│
├── LabelRepository

Views
│
├── Home
├── Label

├── Logger
________________________________________
Setup Instructions
Prerequisites
Install the following:
•	Visual Studio 2022 
•	.NET Framework 4.8 Developer Pack 
•	SQL Server 2019 or later 
•	IIS Express (included with Visual Studio) 
________________________________________
Database Setup
Create a database named:
TTBLabelAnalyzer
Execute the provided SQL scripts:
CreateTables.sql
________________________________________
Configure Connection String
Update Web.config:
<connectionStrings>
  <add name="DefaultConnection"
       connectionString="Server=YOURSERVER;
                         Database=TTBLabelAnalyzer;
                         Trusted_Connection=True;"
       providerName="System.Data.SqlClient"/>
</connectionStrings>
________________________________________
Configure OpenAI API Key
Update Web.config:
<appSettings>

  <add key="OpenAIApiKey"
       value="YOUR_OPENAI_API_KEY"/>

  <add key="OpenAIModel"
       value="gpt-4.1"/>

</appSettings>
Logging
Update Web.config:
<appSettings>
<add key="LogPath" value="C:\Temp\Weblog\" />
</appSettings>
________________________________________
Build and Run
Open the solution:
Take-Home Project.slnx
Build:
Build → Build Solution
Run:
F5
Application launches at:
https://localhost:xxxx
________________________________________
User Instructions
Step 1
Navigate to:
TTB Label Compliance Analyzer
________________________________________
Step 2
Enter application information:
•	Brand Name 
•	Class Type 
•	Alcohol Content 
•	Net Contents 
________________________________________
Step 3
Upload a label image.
________________________________________
Step 4
Click:
Analyze Label
________________________________________
Step 5
Review results.
Example:
Field	Application	Label	Status
Brand Name	OLD TOM DISTILLERY	OLD TOM DISTILLERY	Match
ABV	40%	45%	Mismatch
________________________________________
Assumptions
The following assumptions were made during development:
1. Prototype Scope
This application is intended as a proof-of-concept and does not integrate directly with the COLA system.
2. Manual Data Entry
Application data is entered manually by the reviewer.
3. Label Images
Submitted label images are reasonably legible and contain the required information.
4. OpenAI Availability
The application assumes network access to OpenAI services.
5. Government Warning Validation
Current implementation verifies presence of the Government Warning statement.
Exact legal wording validation is identified as a future enhancement.
________________________________________
Design Approach
Problem Being Solved
Based on stakeholder interviews, compliance agents spend significant time manually comparing application data against label artwork.
The prototype focuses on automating repetitive verification tasks while keeping the compliance agent responsible for the final decision.
________________________________________
Workflow
Application Data
       +
Label Image

        ↓

OpenAI Vision Extraction

        ↓

Field Comparison Engine

        ↓

Compliance Review Results
________________________________________
Comparison Strategy
The comparison service:
1.	Extracts values from the label. 
2.	Normalizes text. 
3.	Performs field-by-field comparisons. 
4.	Highlights mismatches. 
This reduces false positives caused by capitalization and punctuation differences.
________________________________________
User Experience Considerations
Stakeholder interviews highlighted varying levels of technical proficiency among compliance agents.
The interface was designed to be:
•	Simple 
•	Minimal-click workflow 
•	Clear status indicators 
•	Easy-to-read comparison results 
________________________________________
Future Enhancements
Potential future improvements include:
Batch Processing
Support for multiple labels in a single submission.
Exact Government Warning Validation
Word-for-word validation of warning text.
Confidence Scoring
Display AI confidence levels for extracted fields.
Image Enhancement
Automatic correction of:
•	Rotation 
•	Glare 
•	Low contrast 
PDF Reporting
Export compliance review results.
COLA Integration
Direct integration with existing TTB workflows.
________________________________________
Trade-Offs
Due to prototype time constraints:
•	Focus was placed on core comparison functionality. 
•	COLA integration was intentionally excluded. 
•	Security hardening and enterprise authentication were not implemented. 
•	Exact warning text validation was deferred to a future enhancement. 
The primary objective was to demonstrate how AI can reduce manual label review effort while preserving human oversight for compliance decisions.


