<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Consumer Shopping Behavior & Preference Study</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Consumer Shopping Behavior & Preference Study (2026)</h1>
        <p>Exploring trends in e-commerce, physical stores, and hybrid shopping approaches.</p>
    </header>

    <nav>
        <ul>
            <li><a href="#overview">Overview</a></li>
            <li><a href="#eda">Exploratory Data Analysis</a></li>
            <li><a href="#clustering">K-Means Clustering</a></li>
            <li><a href="#regression">Regression Models</a></li>
            <li><a href="#conclusion">Conclusion & Recommendations</a></li>
        </ul>
    </nav>

    <main>
        <section id="overview">
            <h2>1. Dataset Overview</h2>
            <p>This study analyzes consumer behavior with a dataset of 11,789 records and 25 features, encompassing demographic information, digital habits, and shopping patterns. The goal is to understand what drives consumer choices across online, physical, and hybrid shopping channels.</p>
            <p>The dataset was loaded and preprocessed, including one-hot encoding for categorical features like gender, city tier, and shopping preference.</p>
        </section>

        <section id="eda">
            <h2>2. Exploratory Data Analysis (EDA)</h2>
            <h3>Key Findings:</h3>
            <ul>
                <li><b>Consumer Characteristics by Shopping Preference:</b> "Store" shoppers form the largest group. "Online" shoppers are generally more tech-savvy, have higher online payment trust, and greater online spending. "Store" shoppers prioritize physical interaction. Age and income showed minor variations across groups.</li>
                <li><b>Influence of Demographics on Spending:</b> Age, monthly income, and city tier had only minor impacts on average online or in-store spending, suggesting they are not primary predictors.</li>
                <li><b>Digital Engagement & Buying Behaviors:</b> Negligible linear correlations were found between digital engagement metrics (daily internet/social media hours) and impulse buying scores or online payment trust scores.</li>
                <li><b>Key Factor Variation:</b> Online shoppers exhibited less sensitivity to discounts and returns, but higher sensitivity to delivery fees. Variations across city tiers were minor.</li>
                <li><b>Behavioral Scores & Demographics:</b> Younger consumers (18-24) scored higher in tech-savviness, impulsivity, and environmental awareness. Brand loyalty peaked in middle-aged groups.</li>
            </ul>
            
            <h3>Visualizations:</h3>
            <div class="visualization-gallery">
                <figure>
                    <img src="images/histograms.png" alt="Histograms of Key Numerical Features">
                    <figcaption>Histograms of Key Numerical Features</figcaption>
                </figure>
                <figure>
                    <img src="images/monthly_income_online_spend_scatter.png" alt="Monthly Income vs. Average Online Spend">
                    <figcaption>Monthly Income vs. Average Online Spend by Shopping Preference</figcaption>
                </figure>
                <figure>
                    <img src="images/daily_internet_hours_online_spend_scatter.png" alt="Daily Internet Hours vs. Average Online Spend">
                    <figcaption>Daily Internet Hours vs. Average Online Spend by Shopping Preference</figcaption>
                </figure>
                <figure>
                    <img src="images/correlation_heatmap.png" alt="Correlation Heatmap of Numerical Features">
                    <figcaption>Correlation Heatmap of Numerical Features</figcaption>
                </figure>
                <figure>
                    <img src="images/age_group_spending.png" alt="Average Spending by Age Group">
                    <figcaption>Average Spending by Age Group</figcaption>
                </figure>
                <figure>
                    <img src="images/income_group_spending.png" alt="Average Spending by Income Group">
                    <figcaption>Average Spending by Income Group</figcaption>
                </figure>
                <figure>
                    <img src="images/city_tier_spending.png" alt="Average Spending by City Tier">
                    <figcaption>Average Spending by City Tier</figcaption>
                </figure>
                <figure>
                    <img src="images/age_behavioral_scores.png" alt="Average Behavioral Scores by Age Group">
                    <figcaption>Average Behavioral Scores by Age Group</figcaption>
                </figure>
            </div>
        </section>

        <section id="clustering">
            <h2>3. K-Means Clustering for Consumer Segmentation</h2>
            <p>K-Means clustering was applied to identify natural groupings among consumers. After scaling features, the Elbow Method suggested <code>k=3</code> or <code>k=4</code> as potential optimal cluster numbers.</p>
            <p>However, evaluation metrics revealed low Silhouette Scores (around 0.028) and high Davies-Bouldin Indices for both <code>k=3</code> and <code>k=4</code>. This indicates poor cluster separation and significant overlap, reinforced by PCA visualizations. While some average characteristics were observable per cluster, the segments were not distinctly separated, suggesting the current features may not be sufficient for robust segmentation.</p>
            <h3>Cluster Visualizations (PCA):</h3>
            <div class="visualization-gallery">
                <figure>
                    <img src="images/pca_clusters_3.png" alt="K-Means Clusters (k=3) visualized with PCA">
                    <figcaption>K-Means Clusters (k=3) with PCA</figcaption>
                </figure>
                <figure>
                    <img src="images/pca_clusters_4.png" alt="K-Means Clusters (k=4) visualized with PCA">
                    <figcaption>K-Means Clusters (k=4) with PCA</figcaption>
                </figure>
            </div>
        </section>

        <section id="regression">
            <h2>4. Regression Models</h2>
            <p>Regression models were built to predict various spending and frequency metrics. Both Linear Regression and Random Forest Regressor were employed.</p>

            <h3>4.1. Predicting Average Online Spend</h3>
            <p>Initial models to predict <code>avg_online_spend</code> performed poorly, exhibiting negative R-squared values, indicating they were worse than simply predicting the mean. While <code>monthly_income</code> and <code>avg_store_spend</code> were identified as important features by Random Forest, they were insufficient for accurate predictions.</p>
            <figure>
                <img src="images/online_spend_feature_importance.png" alt="Feature Importance for Average Online Spend">
                <figcaption>Top 15 Most Important Features for Predicting Online Spend</figcaption>
            </figure>

            <h3>4.2. Predicting Total Monthly Spend</h3>
            <p>A new target variable, <code>total_monthly_spend</code> (<code>avg_online_spend + avg_store_spend</code>), was created. Linear Regression yielded an R-squared of 0.1277, and Random Forest a slightly lower 0.1129. This indicates a modest predictive capability, but still leaves much unexplained variance.</p>
            <figure>
                <img src="images/total_spend_feature_importance.png" alt="Feature Importance for Total Monthly Spend">
                <figcaption>Top 15 Most Important Features for Predicting Total Monthly Spend</figcaption>
            </figure>

            <h3>4.3. Predicting Total Monthly Purchase Frequency</h3>
            <p>The target <code>total_purchase_frequency</code> (<code>monthly_online_orders + monthly_store_visits</code>) was introduced. Both Linear Regression and Random Forest models performed very poorly, with R-squared values near zero or negative, suggesting they could not predict purchase frequency effectively with the given features.</p>
            <figure>
                <img src="images/purchase_frequency_feature_importance.png" alt="Feature Importance for Total Monthly Purchase Frequency">
                <figcaption>Top 15 Most Important Features for Predicting Total Monthly Purchase Frequency</figcaption>
            </figure>

            <h3>4.4. Predicting Customer Lifetime Value (CLTV) Proxy</h3>
            <p>A simplified CLTV proxy was defined as <code>total_monthly_spend * total_purchase_frequency</code>. Regression models again showed very poor performance, with negative R-squared values, indicating that this proxy cannot be reliably predicted by the current feature set.</p>
            <figure>
                <img src="images/cltv_feature_importance.png" alt="Feature Importance for CLTV Proxy">
                <figcaption>Top 15 Most Important Features for Predicting CLTV Proxy</figcaption>
            </figure>
        </section>

        <section id="conclusion">
            <h2>5. Conclusion & Recommendations</h2>
            <p>The dataset is valuable for **descriptive analysis** and **hypothesis generation**, offering insights into consumer segments and their characteristics. However, its current features are **insufficient for robust predictive modeling** or distinct customer segmentation using K-Means clustering.</p>
            
            <h3>Potential Missing Features:</h3>
            <ul>
                <li>Granular purchase history (items bought, categories, timestamps)</li>
                <li>Psychographic data (values, attitudes, interests, lifestyles)</li>
                <li>Behavioral data (website clicks, app usage, browsing patterns)</li>
                <li>External factors (economic conditions, seasonal trends, marketing campaigns)</li>
            </ul>
            
            <h3>Actionable Recommendations:</h3>
            <ol>
                <li><b>Marketing Strategy:</b> Target "Online" shoppers with personalized digital campaigns focusing on convenience and product availability, and "Store" shoppers with in-store experiences and personalized recommendations based on their need for physical interaction.</li>
                <li><b>Product Development:</b> Use insights into tech-savviness, impulse buying, and environmental awareness across age groups to tailor product features and messaging.</li>
                <li><b>Data Strategy:</b> Enhance data collection to include more granular purchase data, psychographic profiles, and detailed digital behavioral metrics to improve predictive modeling capabilities and segmentation accuracy.</li>
            </ol>
        </section>
    </main>

    <footer>
        <p>&copy; 2024 Consumer Shopping Behavior Analysis. All rights reserved.</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 0;
    background: #f4f4f4;
    color: #333;
}

header {
    background: #333;
    color: #fff;
    padding: 1rem 0;
    text-align: center;
}

header h1 {
    margin: 0;
}

nav {
    background: #e2e2e2;
    padding: 0.5rem 0;
    text-align: center;
}

nav ul {
    padding: 0;
    list-style: none;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav a {
    color: #333;
    text-decoration: none;
}

main {
    padding: 20px;
    max-width: 1200px;
    margin: auto;
    background: #fff;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

section {
    margin-bottom: 30px;
    padding: 20px;
    border-bottom: 1px solid #eee;
}

section:last-child {
    border-bottom: none;
}

h2, h3 {
    color: #0056b3;
}

.visualization-gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
    margin-top: 20px;
}

.visualization-gallery figure {
    background: #f9f9f9;
    padding: 10px;
    border: 1px solid #ddd;
    text-align: center;
}

.visualization-gallery img {
    max-width: 100%;
    height: auto;
    display: block;
    margin: 0 auto 10px auto;
}

figcaption {
    font-style: italic;
    color: #555;
    font-size: 0.9em;
}

footer {
    text-align: center;
    padding: 20px;
    background: #333;
    color: #fff;
    margin-top: 30px;
}

/* Responsive adjustments */
@media (max-width: 768px) {
    nav ul li {
        display: block;
        margin: 5px 0;
    }
    .visualization-gallery {
        grid-template-columns: 1fr;
    }
}
