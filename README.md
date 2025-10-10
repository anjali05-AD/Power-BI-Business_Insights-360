
# 📊 Business Insights 360: A Comprehensive Power BI Dashboard

This project is a comprehensive Power BI dashboard designed to provide a 360-degree view of a business's performance across various dimensions. It empowers stakeholders from Finance, Sales, Marketing, and Supply Chain with actionable insights to make data-driven decisions.

[Live Dashboard Link](https://www.novypro.com/profile_about/anjali-?Popup=memberProject&Data=1760100385302x567503976900181300)

[LinkedIn Post](https://www.linkedin.com/feed/update/urn:li:activity:7375945569875357696/)

##  Problem Statement
AtliQ Hardware is a fast-growing company that sells computers and accessories globally through three primary channels: Retailers, Direct, and Distributors.
Despite its rapid growth, the company recently faced an unforeseen loss after expanding into the American market. This decision was based on traditional methods like surveys, intuition, and basic Excel analysis. In a competitive landscape where rivals leverage dedicated analytics teams, AtliQ Hardware recognized the urgent need to adopt a data-driven culture to ensure future success and industry survival.

##  Project Objective
The primary objective is to build a robust and interactive Power BI dashboard that provides deep insights into the company's Business Insights performance. This will empower management to move from intuitive decision-making to a strategy backed by solid data.

## Company’s back ground
AltiQ hardware is a company which has grown vastly in the recent years, and opened business all over the globe. It is a company which sells, computer and computer accessories through three mediums/channel
* Retailers
* Direct
* Distributors

Recently the company has faced a unforeseen loss by opening store in America based on the surveys, intuition and some excel analysis and also the company’s competitors has handful of analytics team to perform analysis and make data driven decision. So, the AltiQ hardware has no other option other than building their analytics team for data driven insights and decisions in the future to survive better in the industry.

## Project Kick-off & Requirements Gathering
Project kick off session, where you should get clear of for what and why this project 

Before development, a thorough kick-off session was held with stakeholders to ensure alignment and clarity. The discovery process was guided by key questions, including:
* **Objective:** What is the core purpose of building this Power BI dashboard?
* **Success Metrics:** How will the success of this project be measured?
* **Timeline:** What is the delivery deadline for the project?
* **Stakeholders & Audience:** Who will be the primary users of this dashboard and for what purpose?
* **Expectations & Fears:** What are the key hopes and concerns stakeholders have regarding this project?
* **Data & Resources:** What data sources and resources are required to build the dashboard?
* **Design Input:** Are there any specific design or visualization preferences from the stakeholders?

## Technical Stack & Tools 🛠️
* **Data Source:** MySQL Database
* **ETL Tool:** Power Query (within Power BI)
* **Data Modeling:** Power BI Data Model
* **DAX:** For creating calculated measures and columns
* **Dashboarding Tool:** Power BI Desktop


## **Dataset & Data Source Details**

A thorough understanding of the available data is the first step toward effective analysis. The project utilizes a data warehouse structure with two primary types of tables:

* **Dimension Tables:** Contain static, descriptive data about business entities like customers and products.
* **Fact Tables:** Contain quantitative, transactional data, such as sales figures and forecast quantities.

## **Database:**

This database contains the core operational data related to customers, markets, products, and sales.

* **`dim_customer`**
    * Contains details for 75 distinct customers across 27 markets (e.g., India, USA, Spain).
    * Features two platform types:
        * **Brick & Mortar:** Physical/offline stores.
        * **E-commerce:** Online stores (e.g., Amazon, Flipkart).
    * Includes three distinct sales channels:
        * Retailer
        * Direct
        * Distributors

* **`dim_market`**
    * Contains geographical data for 27 distinct markets.
    * Organized into 7 sub-zones and 4 primary regions (APAC, EU, LATAM, and `nan`).

* **`dim_product`**
    * Contains details for all product variants across 14 different categories (e.g., Internal HDD, Keyboard).
    * Products are grouped into three main divisions:
        * **P & A (Peripherals & Accessories):** Includes items like keyboards.
        * **PC (Personal Computer):** Includes Notebooks and Desktops.
        * **N & S (Networking & Storage):** Includes items like Internal HDDs.

* **`fact_forecast_monthly`**
    * This denormalized table provides future customer demand forecasts on a monthly basis.
    * **Purpose:** Helps improve customer satisfaction and reduce warehouse storage costs.
    * **Key Column:** Contains a `forecast_quantity` value for each customer-product combination.
    * **Note:** All dates are standardized to the first day of the month.

* **`fact_sales_monthly`**
    * Structurally similar to the forecast table but contains historical sales data.
    * **Key Column:** Contains the actual `sold_quantity` instead of a forecast value.


## **Importing data into PowerBi**

* The datasets were imported from the MySQL databases into Power BI using the standard database connector by providing the necessary server and access credentials.

## **Data Model**
* Data modeling plays a vital role and is considered as the basement of report. All the visuals will be build upon the data model.
* Poor data modeling affects the over all performance of the report.
* Following Good practices of data modeling is must. Refer this page to get to know the good practices Blog
* In this project, we have followed Snowfall data modeling method

<img width="720" height="450" alt="Image" src="https://github.com/user-attachments/assets/230e602d-3158-4d99-bd21-ccc7cd34d668" />

## **Dashboard designing**
 Based on the mock ups received as requirement, the team will start designing the visuals and create measure as and when required

## **Home view**
In Home view, all the views button will be available. User will land on specific view page by clicking the button

* Info
* Finance View
* Sales View
* Marketing View
* Supply chain View  
* Executive View
* Top Products

## **Overall Report**
[https://github.com/user-attachments/assets/34e63183-b360-4aab-ae53-1a232abdbc5e](https://github.com/user-attachments/assets/34e63183-b360-4aab-ae53-1a232abdbc5e)

## **Info**
<img width="1203" height="660" alt="Screenshot 2025-10-10 183742" src="https://github.com/user-attachments/assets/98a337f2-aaea-4283-8e48-57f7e3e17cb2" />

## **Finance View**
[https://github.com/user-attachments/assets/0104c9e2-21bd-4aa0-b1c4-23ab41aa6269](https://github.com/user-attachments/assets/0104c9e2-21bd-4aa0-b1c4-23ab41aa6269)

## **Sales View**
[https://github.com/user-attachments/assets/2bc4903d-789e-4517-9606-39812260daf8](https://github.com/user-attachments/assets/2bc4903d-789e-4517-9606-39812260daf8)

## **Marketing View**
[https://github.com/user-attachments/assets/af7ba5bc-e773-4a5d-b37e-030e5aa37b1e](https://github.com/user-attachments/assets/af7ba5bc-e773-4a5d-b37e-030e5aa37b1e)


## **Supply Chain View**
[https://github.com/user-attachments/assets/95627ebc-6ddf-42f4-9c94-70a1ba467f1e](https://github.com/user-attachments/assets/95627ebc-6ddf-42f4-9c94-70a1ba467f1e)


## **Executive View**
[https://github.com/user-attachments/assets/8d3b4d1c-8b81-4a4d-9204-cf7208414803](https://github.com/user-attachments/assets/8d3b4d1c-8b81-4a4d-9204-cf7208414803)


## **Top Products**
[https://github.com/user-attachments/assets/aff5371c-34ee-44f4-8410-6d26eea17f4b](https://github.com/user-attachments/assets/aff5371c-34ee-44f4-8410-6d26eea17f4b)

