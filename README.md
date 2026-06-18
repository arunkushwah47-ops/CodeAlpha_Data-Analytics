# CodeAlpha_Data-Analytics
# TASK 2: Exploratory Data Analysis (EDA)
import pandas as pd

def perform_eda():
    print("--- Starting Task 2: Exploratory Data Analysis ---")
    
    # Sample Amazon Reviews Dataset (Creating temporary data for demonstration)
    data = {
        'Review_ID': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
        'Product_Category': ['Electronics', 'Books', 'Electronics', 'Clothing', 'Books', 'Electronics', 'Clothing', 'Books', 'Clothing', 'Electronics'],
        'Review_Text': [
            "Awesome product, totally love it!",
            "Disappointed. The book arrived damaged and was a waste of money.",
            "It is okay, does the job but nothing special.",
            "Very comfortable material and fits perfectly.",
            "Worst read ever, completely boring.",
            "Excellent battery life and clear screen.",
            "Bad quality, the color faded after the first wash.",
            "Amazing story, highly recommended to everyone!",
            "Average product, neither good nor bad.",
            "Terrible customer service and defective item."
        ],
        'Rating': [5, 1, 3, 5, 1, 5, 2, 5, 3, 1]
    }
    
    df = pd.DataFrame(data)
    
    # 1. Explore data structure
    print("\n[1] Dataset Structure:")
    print(df.info())
    
    # 2. Check for missing values
    print("\n[2] Missing Values in each column:")
    print(df.isnull().sum())
    
    # 3. Statistical summary
    print("\n[3] Statistical Summary of Ratings:")
    print(df['Rating'].describe())
    
    # 4. Product Category distribution
    print("\n[4] Review Counts by Product Category:")
    print(df['Product_Category'].value_counts())
    
    # Save this data to a CSV file for the next tasks
    df.to_csv("amazon_reviews.csv", index=False)
    print("\nTask 2 Complete! Dataset saved as 'amazon_reviews.csv'")

if _name_ == "_main_":
    perform_eda()
