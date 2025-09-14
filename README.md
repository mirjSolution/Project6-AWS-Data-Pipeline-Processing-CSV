# Data Pipeline for Processing CSV Files Using AWS S3, Lambda, Glue, and QuickSight

## Table of Contents

1. [Project Overview](#project-overview)
2. [Setup and Configuration](#setup-and-configuration)
3. [Data Ingestion and Preprocessing](#data-ingestion-and-preprocessing)
4. [Data Transformation with AWS Glue](#data-transformation-with-aws-glue)
5. [Data Visualization with Amazon QuickSight](#data-visualization-with-amazon-quicksight)
6. [Project Cleanup](#project-cleanup)

---

## Project Overview

### Overview of Project ☁️

This project involves building a serverless data pipeline on AWS for processing CSV files. The pipeline automates the ingestion, transformation, and visualization of data. CSV files are uploaded to a raw data S3 bucket (`csv-raw-data`), triggering an AWS Lambda function to preprocess the data and store it in the processed data bucket (`csv-processed-data`).

AWS Glue is then used for further ETL (Extract, Transform, Load) operations, and the final data is stored in final data bucket (`csv-final-data`). Finally, Amazon QuickSight is used to create interactive dashboards and reports for visualizing the final data.

**Key Components:**

- **Data Ingestion:** CSV files are uploaded to an Amazon S3 bucket, which serves as the central storage for raw and processed data.
- **Trigger and Transformation:** An AWS Lambda function is automatically triggered to preprocess the data, such as filtering or formatting, and pass it to AWS Glue for detailed ETL operations.
- **Data Storage:** Processed data is stored in Amazon S3 for scalable storage.
- **Visualization:** Amazon QuickSight connects to the data source to create dynamic and interactive dashboards for visualization and reporting.

### Services Used 🛠

1. **Amazon S3**: Used for scalable storage of raw and processed data, providing event-driven architecture capabilities with S3 event notifications. **[Storage]**
2. **AWS Lambda**: Acts as a serverless compute layer, automatically triggered to preprocess and clean CSV files upon upload to S3. **[Compute]**
3. **AWS Glue**: Provides ETL capabilities to extract, transform, and load data into a usable format for analysis. **[ETL/Big Data]**
4. **Amazon QuickSight**: Offers interactive dashboards and reports for real-time data visualization. **[Analytics]**
5. **IAM Roles and Policies**: Ensures secure access to S3, Lambda, Glue, and QuickSight. **[Permissions]**

### Project Steps 👩‍💻

In this guide, we'll be going through the following steps:

1. Setup and configuration
2. Data ingestion and preprocessing
3. Data transformation with AWS Glue
4. Data visualization with Amazon QuickSight

### Estimated Time & Cost ⚙️

- **Time:** This project is estimated to take about 3-4 hours
- **Cost:** $0.50-$1

### Architecture Diagram ✍️

![Diagram](Images/diagram.png)

---

## Setup and Configuration

### Steps to be Performed 👩‍💻

1. Create S3 Buckets
2. Configure IAM Roles and Policies
3. Setup Amazon QuickSight

### #1 Create S3 Buckets

Amazon S3 will be the backbone of our pipeline, acting as storage for raw, processed and final data. Here we will be creating three S3 buckets for storing raw, processed and final data respectively.

**Steps:**

1. Log in to AWS Console and navigate to the S3 service.

![1](Images/1.png)

2. Click on **"Create bucket"**.
3. Fill out the following details:
   - **Bucket Name:** Use descriptive names like `csv-raw-data` for raw data, `csv-processed-data` for processed data and `csv-final-data` for final data.
   - **Region:** Choose the same region for all resources in this project (e.g., `us-east-1`).

![2](Images/2.png)

4. Leave the rest of the options at default and click **Create bucket**.
5. Repeat this process to create the other two buckets for processed data and final data.

![3](Images/3.png)
![4](Images/4.png)

In the end, you should have 3 buckets for raw, processed and final data.

💡 **Tip:** Keep your bucket names unique across all AWS accounts. Use a naming convention like your-project-name-raw.

### #2 Configure IAM Roles and Policies

IAM (Identity and Access Management) ensures our services can securely communicate and operate. We will ensure proper permissions are given to AWS Lambda and AWS Glue.

**Create an IAM Role for Lambda:**

1. Go to the **IAM Console** → **Roles** → **Create role**.
2. Select **AWS Service** as the trusted entity and choose **Lambda**.

![5](Images/5.png)

3. Click **Next** and attach the following policies:
   - **AmazonS3FullAccess** (to read/write S3 buckets).
   - **AWSGlueServiceRole** (for Glue operations).
4. Name the role `Lambda-S3-Glue-Role` and click **Create Role**.

![6](Images/6.png)

**Create an IAM Role for Glue:**

1. Go to **Roles** → **Create role**.
2. Select **AWS Service** and choose **Glue**.

![7](Images/7.png)

3. Attach these policies:
   - **AWSGlueServiceRole**
   - **AmazonS3FullAccess**
4. Name the role `Glue-Service-Role` and click **Create Role**.

![8](Images/8.png)

🔒 **Security Note:** Attach only the permissions necessary for your pipeline to reduce security risks.

### #3 Set Up Amazon QuickSight

Amazon QuickSight helps you visualize your processed data. Let's setup your QuickSight account:

**Open QuickSight:**

1. In the AWS Console, search for **QuickSight** and open the service.
2. If you don't have an account yet, click **Sign up for QuickSight**.

![9](Images/9.png)

3. Add your email. For the Authentication Method, check `Use IAM federated identities & QuickSight-managed users`. Choose the US-East region (Same region as your buckets).
4. Add a QuickSight Account Name.

![10](Images/10.png)

5. For the IAM role, check the `Use QuickSight-managed role (default)`.

![11](Images/11-a.png)

**Configure QuickSight Settings:**

1. In the Allow Access, Click on Select S3 Buckets.

![11](Images/11.png)

2. Select the previously created three S3 buckets. Click on Finish.

![12](Images/12.png)

3. Uncheck the option- Add Pixel Perfect Reports and click on Finish.

![13](Images/13.png)

Now QuickSight is ready to access and visualize data from S3!

### Final Check

You should now have:

- Three S3 buckets created (`csv-raw-data`, `csv-processed-data` and `csv-final-data`).
- IAM roles for Lambda and Glue with the necessary permissions.
- A QuickSight account linked to your processed data bucket.

With the foundational setup in place, you're ready to move to the next section where we'll handle data ingestion and preprocessing.

---

## Data Ingestion and Preprocessing

### Steps to be Performed 👩‍💻

1. Create a Lambda Function
2. Write the Lambda Function Code
3. Setup S3 Event Trigger for Lambda
4. Test the Data Ingestion and Preprocessing

### #1 Create a Lambda Function

Now that we have the foundational setup, it's time to automate the ingestion and preprocessing of CSV files. In this step, we'll deploy a Lambda function that triggers automatically when a file is uploaded to the raw data S3 bucket.

The function will clean and transform the data before saving it back to the processed data bucket. AWS Lambda allows us to execute code in response to events without managing servers.

**Steps:**

1. Navigate to the AWS Lambda Console and click **Create Function**.

![14](Images/14.png)

2. Choose **Author from scratch** and fill in the following:
   - **Function Name:** `CSVPreprocessorFunction`
   - **Runtime:** Select Python 3.13
   - **Role:** Choose **Use an existing role** and select the `Lambda-S3-Glue-Role` created earlier.

![15](Images/15.png)

3. Click **Create Function**.

### #2 Write the Lambda Function Code

Let's write a basic preprocessing Lambda function to clean and filter CSV files.

**Steps:**

1. Scroll down to the Code section and replace the default code with the following:

```python
import boto3
import csv
import io

# Initialize S3 client
s3 = boto3.client('s3')

def lambda_handler(event, context):
    # Get the bucket name and file key from the event
    bucket_name = event['Records'][0]['s3']['bucket']['name']
    file_key = event['Records'][0]['s3']['object']['key']

    try:
        # Read the CSV file from S3
        response = s3.get_object(Bucket=bucket_name, Key=file_key)
        csv_content = response['Body'].read().decode('utf-8')

        # Process the CSV content
        processed_rows = []
        reader = csv.reader(io.StringIO(csv_content))
        header = next(reader)  # Extract the header row

        for row in reader:
            # Example preprocessing: filter out rows with missing values
            if all(row):
                processed_rows.append(row)

        # Write processed data back to a new CSV in memory
        output_csv = io.StringIO()
        writer = csv.writer(output_csv)
        writer.writerow(header)  # Write the header row
        writer.writerows(processed_rows)

        # Upload the processed file to the processed data bucket
        processed_file_key = file_key.replace('raw/', 'processed/')
        s3.put_object(
            Bucket='<YOUR_PROCESSED_BUCKET_NAME>',
            Key=processed_file_key,
            Body=output_csv.getvalue()
        )

        print(f"Processed file uploaded to: {processed_file_key}")

    except Exception as e:
        print(f"Error processing file: {str(e)}")
        raise
```

💡 **Important:** Make sure to change the Bucket name `<YOUR_PROCESSED_BUCKET_NAME>` to your actual processed data bucket name.

**How the Lambda Function Works:**

- **Triggered by S3 Upload** – Whenever a file is uploaded to a specific S3 bucket (csv-raw-data), this function runs automatically.
- **Reads the File** – It fetches the CSV file from S3 and reads its content.
- **Cleans the Data** – The function removes rows that contain missing values, keeping only complete rows.
- **Creates a New CSV** – It writes the cleaned data into a new CSV file in memory.
- **Uploads the Processed File** – Finally, the function saves the cleaned file into a different S3 bucket (csv-processed-data).

2. Click **Deploy** to save the code.

![16](Images/16.png)

💡 **Note:** You can enhance this function based on your specific data transformation requirements.

### #3 Setup S3 Event Trigger for Lambda

Now that our Lambda function is setup, we need to configure the raw data S3 bucket to automatically trigger the Lambda function whenever a new file is uploaded in the bucket.

**Steps:**

1. Go to the S3 Console and select your `csv-raw-data` bucket.
2. Navigate to the **Properties** tab and scroll down to **Event notifications**.

![17](Images/17.png)

3. Click **Create event notification** and configure the following:
   - **Name:** `CSVUploadTrigger`
   - **Event types:** Select **PUT** (for new file uploads).
   - **Prefix:** `raw/` (All raw files are uploaded to this folder).
   - **Destination:** Choose **Lambda Function** and select `CSVPreprocessorFunction`.

![18](Images/18.png)
![19](Images/19.png)
![20](Images/20.png)

4. Click **Save changes**.

### #4 Test the Data Ingestion and Preprocessing

Now let's test if the Lambda function is getting triggered when we upload a file in the raw data bucket and if it is getting preprocessed and stored in the processed bucket.

**Upload a Sample CSV File:**

1. Go to the S3 Console and navigate to your `csv-raw-data` bucket.
2. Create a folder named `raw` and upload a sample CSV file (weather-data.csv) to this folder.
3. Download the weather-data.csv from here: https://github.com/mirjSolution/weather-csv

![21](Images/21.png)
![22](Images/22.png)

**Check Processed Data:**

1. Since you added a new csv, this will trigger the Lambda function and store the processed CSV in the processed bucket.
2. Navigate to your `csv-processed-data` bucket and verify that the processed CSV file is present in the correct folder.

![23](Images/23.png)

### Final Check

- Lambda function deployed and configured.
- S3 event trigger set up and tested.
- Processed CSV file verified in the processed bucket.

With data ingestion and preprocessing automated, you're all set for the next section where we'll learn about data transformation using AWS Glue!

---

## Data Transformation with AWS Glue

### Steps to be Performed 👩‍💻

1. Setup an AWS Glue Data Catalog
2. Create a Crawler to Discover Data Schema
3. Create and Configure an AWS Glue Job using Visual ETL
4. Verify and Prepare Transformed Data for Visualization

### #1 Setup an AWS Glue Data Catalog

Now that we've automated the data ingestion and preprocessing steps, it's time to perform more advanced transformations using AWS Glue. AWS Glue is a fully managed ETL (Extract, Transform, Load) service that helps transform and move data between different storage layers.

In this section, we'll set up a Glue job, define a data catalog, and execute transformations on the preprocessed CSV files stored in S3.

💡 **What is AWS Glue?** AWS Glue is a fully managed ETL (Extract, Transform, Load) service that helps automate data preparation and transformation.

💡 **What is AWS Glue Data Catalog?** AWS Glue Data Catalog is a centralized metadata repository that stores information about datasets, making them easily searchable and accessible for analytics.

💡 **How is preprocessing through Lambda and Glue ETL different?** Lambda is ideal for lightweight, real-time preprocessing of small files, while Glue ETL is better suited for large-scale, complex transformations on big data with built-in schema discovery and job orchestration. In this hands-on, we are trying to learn to use both ways.

**Steps to create Glue Data Catalog:**

1. Navigate to the AWS Glue Console.

![24](Images/24.png)

2. Click **Data Catalogs** → **Databases** → **Add Database**.

![25](Images/25.png)

3. Provide the following details:
   - **Database Name:** `csv_data_pipeline_catalog`
4. Click **Create**.

📚 The database serves as a logical container to organize your tables and metadata.

### #2 Create a Crawler to Discover Data Schema

A crawler automatically scans the data and creates metadata tables.

**Steps:**

1. Go to **Crawlers** and click **Add Crawler**.

![26](Images/26.png)

2. Fill in the following details:
   - **Name:** `ProcessedCSVDataCrawler`
   - **Data Source:** Choose S3 and provide the location of the `csv-processed-data` bucket.

![27](Images/27.png)

![28](Images/28.png)

3. Click **Next** and configure:
   - **IAM Role:** Choose `Glue-Service-Role`
   - **Database:** Select the `csv_data_pipeline_catalog` created earlier.
   - **Schedule:** Select **Run on demand**.

![29](Images/29.png)
![30](Images/30.png)

4. Click **Create Crawler**.
5. Select the created Crawler and click on **Run**.

![31](Images/31.png)

Once the crawler completes, a new table schema will be available in your Glue Data Catalog.

![32](Images/32.png)

### #3 Create and Configure an AWS Glue Job Using Visual ETL

Now let's proceed with creating the AWS Glue Job ETL pipeline using Visual ETL.

**Access AWS Glue Studio:**

1. Navigate to the AWS Glue Console, then click **AWS Glue Studio** from the left menu.

**Create a New Job:**

1. Click **Jobs** → **Create ETL Job**.
2. Select **Visual ETL**.

**Define the Source:**

1. In the visual canvas, click on the add button and go to **Data Source**.
2. Choose the **AWS Glue Data Catalog**. Under the database, choose the created `csv_data_pipeline_catalog` database.
3. Under the table, choose the `csv_processed_data` table created by the Crawler job.

![33](Images/33.png)

**Add Transformations:**

1. Click the + button after the source block and choose **Change Schema** for basic transformations.
2. Here I am going to drop the icon column so I will choose the checkbox for icon column.

![34](Images/34.png)

**Define the Target:**

1. Click the + button after the transformation and select **Data Target**.
2. Choose **S3** as the target.
3. Enter the S3 path where the transformed CSV file should be stored (e.g., `s3://csv-final-data/`).
4. **Format:** Select **CSV** as the output format.
5. **Compression:** Choose **GZIP** as the compression type.

![35](Images/35.png)

**Configure Job Properties:**

1. Click the **Job Details** tab on the right panel and provide the following details:
   - **Name:** `CSVDataTransformation`
   - **IAM Role:** Select an existing Glue role with access to S3 or create a new one.
2. Leave other advanced settings as default.

![36](Images/36.png)

**Save and Run the Job:**

1. Click **Save** and then **Run**.
2. Monitor the job status in the **Runs** tab. It may take a few minutes to complete.

### #4 Verify and Prepare Transformed Data for Visualization

After the Glue pipeline execution, the transformed data will be stored as a ZIP file in the target S3 bucket. Since the file inside may not have an extension, follow these steps to convert it to a proper .csv format.

**Navigate to the S3 Bucket:**

1. Open the AWS S3 Console.
2. Locate and select the bucket where the transformed data is stored (e.g., `csv-final-data`).

**Download the ZIP File:**

1. Click on the folder where the output is stored.

![37](Images/37.png)

2. Select the compressed ZIP file and click **Download**.

**Extract and Rename the File:**

1. On your computer, extract the contents of the ZIP file.
2. Locate the extracted file (it may not have an extension).
3. Rename the file to include a `.csv` extension at the end.

**Re-upload the CSV to S3:**

1. Go back to the AWS S3 Console.
2. Click on **Upload** and select the renamed .csv file.

![38](Images/38.png)

3. Click **Upload**.

**Verify the Upload:**

1. Confirm that the file now appears in the `csv-final-data` bucket with a .csv extension.

![39](Images/39.png)

2. You can click on the csv file and copy the **Object URL** to use it for the further steps.

![40](Images/40.png)

It is now ready for visualization and analytics tasks.

### Final Check

- Data Catalog created and configured.
- Crawler set up and successfully discovered schema.
- Glue job created and executed with data transformations.
- Transformed data verified in S3.

Your data is now fully processed and ready for visualization in Amazon QuickSight! In the next section, we'll set up QuickSight dashboards to visualize these insights.

---

## Data Visualization with Amazon QuickSight

### Steps to be Performed 👩‍💻

1. Connect to the Data Source
2. Build a QuickSight Dashboard
3. Share and Publish the Dashboard

### #1 Connect to the Data Source

We've successfully automated the ingestion and transformation of CSV data using S3, Lambda, and AWS Glue. The final step is to visualize this processed data using Amazon QuickSight, which will help turn processed data into actionable insights.

We need to connect QuickSight to the processed data stored in S3.

**Steps:**

1. In the QuickSight console, go to the **Datasets** section and click **New Dataset**.
2. Select **S3** as the data source.

![41](Images/41.png)

3. Provide the following details:
   - **Data Source Name:** `ProcessedCSV`
   - **Manifest File:** Create a manifest file in your local machine with the following content and upload it from your local machine. **Add the Object URL you copied earlier and replace it in the placeholder.**

```json
{
  "fileLocations": [
    {
      "URIs": ["ENTER YOUR OBJECT URL HERE"]
    }
  ],
  "globalUploadSettings": {
    "textqualifier": "\""
  }
}
```

![42](Images/42.png)

4. Upload the manifest file and click **Connect**.

![43](Images/43.png)

5. Click **Visualize** to load the data into QuickSight.

![44](Images/44.png)

### #2 Build a QuickSight Dashboard

Let's create a dashboard to visualize the insights from the transformed CSV data.

**Steps:**

1. Click **Add** to create a new analysis.
2. Select the `ProcessedCSVData` dataset.

![45](Images/45.png)

3. Build the following visualizations:
   - **Bar Chart:** Compare values from different columns.
   - **Line Chart:** Analyze trends over time.

![46](Images/46.png)

![47](Images/47.png)

4. You can try out different charts by using the columns available in the dataset.

### #3 Share and Publish the Dashboard

1. Select **Publish Dashboard** to make it accessible to other users.

![48](Images/48.png)

2. And here we go!!

![49](Images/49.png)

### Final Check

- QuickSight account set up and configured.
- Data source connected and loaded into QuickSight.
- Dashboard created with meaningful visualizations.
- Pipeline tested with new data, ensuring dynamic updates.

**Congratulations!** You've successfully completed the hands-on for building a data pipeline and visualization for CSV files using S3, Lambda, Glue, and QuickSight.

---

## Project Cleanup

### Clean Up 🗑️

**1. Delete Amazon QuickSight Resources**

- Go to **Amazon QuickSight** and remove any dashboards, datasets, and analyses created for this project.
- If QuickSight is no longer needed, unsubscribe to avoid charges.

**2. Delete Raw, Processed and Final Data S3 Buckets**

- Navigate to the S3 console. Empty and delete the three S3 buckets used for storing raw, processed and final CSV files.

**3. Delete AWS Glue Resources**

- Go to **AWS Glue** in the AWS console. Delete the **Glue Job** created for ETL processing.
- Remove the **Glue Data Catalog table** and crawler configured.

**4. Delete AWS Lambda Functions**

- Navigate to **AWS Lambda**. Delete the Lambda function that was used for preprocessing CSV files.

**5. Remove IAM Roles and Policies**

- Delete the IAM roles - `Lambda-S3-Glue-Role` and `Glue-Service-Role` created for this project.
