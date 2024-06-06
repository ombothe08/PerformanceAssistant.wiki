# Project Folder Structure

## PerformanceAssistant

- **src**
  - **server**
    - `tsconfig.json`: Configuration file for TypeScript compiler settings.
    - `package-lock.json`: Automatically generated file that locks the version of dependencies installed.
    - `package.json`: Manifest file for Node.js project, includes metadata and dependencies.
    - **src**
      - `index.ts`  
        The code sets up an Express.js server with endpoints for user authentication, data evaluation, and database operations. 
        - **Endpoints:**
          1. **Authentication ("/login"):** Handles user authentication.
          2. **Evaluation ("/evaluate"):** Evaluates data and saves it along with insights to a MongoDB database.
          3. **Retrieval ("/getSelectedRecord" and "/getAllRecords"):** Retrieves specific records or all records from the database.
          4. **Deletion ("/delete/:id"):** Deletes a specific record from the database based on ID.
      - `OpenAIService.ts`  
        The OpenAIService class provides methods for interacting with the OpenAI API to evaluate batch data and generate insights based on strength analysis. It utilizes the GPT-3.5 model for text generation.
        - **Methods:**
          1. `evaluate(batchData: BatchDataModel)`: This method takes a `BatchDataModel` object as input, sends it to the OpenAI API, and returns a detailed analysis and recommendation in JSON format.
          2. `insights(strengthData: StrengthAnalysisModel[])`: This method takes an array of `StrengthAnalysisModel` objects as input, sends to the OpenAI API, and returns insights comparing strengths of candidates and suggesting roles for each candidate.
      - **Authenticator**
        - `Authenticator.ts`: The Authenticator class provides a method for authenticating user credentials by verifying them against a database. The method takes a UserCredentials object as input, verifies the credentials against a MongoDB database, and returns a boolean indicating the authentication result.
      - **Database**
        - `Database.ts`: The Database class provides methods for interacting with a MongoDB database. It includes functionalities for verifying user credentials, adding reports, retrieving reports by ID or all records, and deleting reports.
        - **Methods:**
          1. `verifyUserCredentials(userCredentials: UserCredentials)`: Verifies user credentials against a MongoDB collection named users and returns a boolean indicating authentication status.
          2. `addReport(batchAnalysis: BatchAnalysisModel)`: Adds a batch analysis report to a MongoDB collection named reports and returns the ID of the added report.
          3. `getReportById(reportId: string)`: Retrieves a report by its ID from the reports collection and returns a BatchReportDbModel object or null if not found.
          4. `getAllRecords(collectionName: string)`: Retrieves all records from a specified collection and returns an array of formatted BatchReportDbModel objects.
          5. `deleteReportById(reportId: string)`: Deletes a report by its ID from the reports collection and returns the delete operation result.
      - **Interfaces**
        - `Interfaces.ts`: The provided interfaces define various data models used within the application.
          - **Data Models:**
            1. UserCredentials
            2. dbuser
            3. BatchDbModel
            4. BatchReportDbModel
            5. BatchInsightDbModel
            6. CandidateAnalysisModel
            7. BatchAnalysisModel
            8. CandidateDataModel
            9. StrengthAnalysisModel
            10. InsightModel
