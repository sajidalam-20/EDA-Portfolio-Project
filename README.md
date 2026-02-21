import pandas as pd

property= pd.read_excel("/content/Property.xlsx")

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import re

sns.set(style="whitegrid")
pd.set_option("display.max_columns", 200)

# Load Excel (your provided dataset)
df_excel = pd.read_excel("Property.xlsx")

# Convert to semicolon CSV (to prove delimiter handling)
df_excel.to_csv("zameen_semicolon.csv", sep=";", index=False)

# Reload as CSV using semicolon delimiter
df = pd.read_csv("zameen_semicolon.csv", sep=";", low_memory=False)

df.head()

Explanation:
The boxplot shows that property prices are highly right-skewed, with many extreme high-value outliers. This indicates the presence of luxury or premium properties in the dataset. A small number of listings significantly drive up the average price.

display(df.head())
display(df.tail())

print("Rows, Columns:", df.shape)
print("Number of columns:", len(df.columns))
print("Column names:\n", df.columns.tolist())

df.info()
display(df.describe(include="all"))

Explanation:
The area distribution also contains extreme values, suggesting unusually large properties (possibly farmhouses or commercial land). These outliers may distort statistical averages and should be interpreted carefully in analysis.

missing = df.isna().sum().sort_values(ascending=False)
missing_nonzero = missing[missing > 0]
display(missing_nonzero)

plt.figure(figsize=(10,4))
missing_nonzero.head(15).plot(kind="bar")
plt.title("Missing values by column (Top 15)")
plt.ylabel("Missing Count")
plt.show()

Explanation:
The scatter plot shows a positive relationship between area and price, meaning larger properties generally cost more. However, some small-area properties have very high prices, which may indicate premium locations or possible data anomalies.

drop_cols = [c for c in ["page_url", "location_id"] if c in df.columns]
df = df.drop(columns=drop_cols)
print("Dropped columns:", drop_cols)

Explanation:
The price distribution is highly right-skewed, meaning most properties fall in lower-to-mid price ranges while a few luxury properties dominate the upper end. The log transformation normalizes the distribution and reveals a clearer pricing pattern.

cat_cols = df.select_dtypes(include=["object"]).columns
num_cols = df.select_dtypes(include=[np.number]).columns

df[cat_cols] = df[cat_cols].fillna("Unknown")
for c in num_cols:
    df[c] = df[c].fillna(df[c].mean())

print("Total missing after imputation:", df.isna().sum().sum())

Explanation:
Houses appear to be the most frequently listed property type on Zameen.com, followed by flats. This suggests that residential housing dominates the market compared to farmhouses or commercial properties.

def area_to_marla(x):
    if pd.isna(x):
        return np.nan
    s = str(x).strip().lower()
    nums = re.findall(r"[\d.]+", s)
    if not nums:
        return np.nan
    val = float(nums[0])
    if "kanal" in s:
        return val * 20
    if "marla" in s:
        return val
    return np.nan

df["area_in_marla"] = df["area"].apply(area_to_marla)
df["area_in_marla"] = df["area_in_marla"].fillna(df["area_in_marla"].mean())

df[["area", "area_in_marla"]].head(10)

Explanation:
Lahore, Karachi, and Islamabad dominate listing volume, indicating that major metropolitan cities have the highest market activity and supply concentration.

# Ensure numeric price
df["price"] = pd.to_numeric(df["price"], errors="coerce")
df["price"] = df["price"].fillna(df["price"].mean())

# sqft conversion (common assumption)
df["area_in_sqft"] = df["area_in_marla"] * 272.25
df["price_per_sqft"] = df["price"] / df["area_in_sqft"]
df["price_per_marla"] = df["price"] / df["area_in_marla"]

# Date features
df["date_added"] = pd.to_datetime(df["date_added"], errors="coerce")
df["year"] = df["date_added"].dt.year
df["month"] = df["date_added"].dt.month
df["month_name"] = df["date_added"].dt.month_name()

df[["price", "area_in_sqft", "price_per_sqft", "year", "month_name"]].head()

Explanation:
Most properties cluster around standard residential sizes (5–10 Marla). Extremely large properties exist but are rare, which explains the heavy right tail in the distribution.

plt.figure(figsize=(8,4))
sns.boxplot(x=df["price"])
plt.title("Outliers: Price (PKR)")
plt.show()

plt.figure(figsize=(8,4))
sns.boxplot(x=df["area_in_marla"])
plt.title("Outliers: Area (Marla)")
plt.show()

plt.figure(figsize=(7,5))
sample = df.sample(min(8000, len(df)), random_state=42)
plt.scatter(sample["area_in_marla"], sample["price"], s=5, alpha=0.3)
plt.xlabel("Area (Marla)")
plt.ylabel("Price (PKR)")
plt.title("Price vs Area (Outlier Visual Check)")
plt.show()

print("Unrealistic rows (price<=0 or area<=0):", df[(df["price"]<=0) | (df["area_in_marla"]<=0)].shape[0])

Explanation:
Islamabad typically shows a higher median price compared to Lahore and Karachi, indicating stronger premium property presence. Karachi may show more outliers due to commercial or luxury developments.

plt.figure(figsize=(8,4))
sns.histplot(df["price"], kde=True)
plt.title("Price Distribution")
plt.show()

plt.figure(figsize=(8,4))
sns.histplot(np.log1p(df["price"]), kde=True)
plt.title("Log(Price+1) Distribution")
plt.show()

Explanation:
There is a positive but non-linear relationship between area and price. While larger homes generally cost more, location and city significantly influence pricing.

plt.figure(figsize=(10,4))
df["property_type"].value_counts().head(10).plot(kind="bar")
plt.title("Top Property Types by Count")
plt.ylabel("Listings")
plt.show()

Explanation:
Properties with more bathrooms tend to have higher prices, suggesting that bathroom count acts as a proxy for property size and luxury level.

top5 = df["city"].value_counts().head(5)
plt.figure(figsize=(8,4))
top5.sort_values().plot(kind="barh")
plt.title("Top 5 Cities by Listings")
plt.show()

Explanation:
Listing counts increase over time, reflecting growing real estate activity and digital platform adoption. Any visible drop may correspond to economic slowdown or market shocks.

plt.figure(figsize=(8,4))
sns.histplot(df["area_in_marla"], kde=True)
plt.title("Area Distribution (Marla)")
plt.show()

Explanation:
For the same property size (e.g., 10 Marla), prices differ significantly by city. Islamabad and Lahore often command higher prices compared to other cities, highlighting location-based premium pricing.

top3_cities = df["city"].value_counts().head(3).index.tolist()

plt.figure(figsize=(10,4))
sns.boxplot(data=df[df["city"].isin(top3_cities)], x="city", y="price")
plt.yscale("log")
plt.title("Price by City (Top 3) - Log Scale")
plt.show()

Explanation:
Area shows the strongest positive correlation with price, confirming that property size is the main pricing driver. Bedrooms and baths also correlate positively but to a lesser extent.

samp = df.sample(min(10000, len(df)), random_state=42)
plt.figure(figsize=(7,5))
sns.scatterplot(data=samp, x="area_in_marla", y="price", alpha=0.35)
plt.yscale("log")
plt.title("Price vs Area (sample) - Log scale")
plt.show()

Explanation:
For Sale listings have significantly higher average prices than For Rent. Houses and farmhouses tend to have higher price averages compared to flats.

plt.figure(figsize=(10,4))
sns.boxplot(data=df, x="baths", y="price")
plt.yscale("log")
plt.title("Bathrooms vs Price")
plt.show()

Explanation:
The city with the highest growth in high-value properties indicates expanding luxury development. This suggests increasing investor interest and rising purchasing power in that city.

year_counts = df["year"].value_counts().sort_index()
plt.figure(figsize=(10,4))
year_counts.plot(kind="line", marker="o")
plt.title("Listings per Year")
plt.ylabel("Count")
plt.show()

Explanation:
Houses dominate most cities, while flats are more common in dense urban areas. Over time, flat listings increase in metropolitan regions due to vertical development trends.

samp = df[df["city"].isin(top3_cities)].sample(min(8000, len(df[df["city"].isin(top3_cities)])), random_state=42)

plt.figure(figsize=(8,5))
sns.scatterplot(data=samp, x="area_in_marla", y="price", hue="city", alpha=0.35)
plt.yscale("log")
plt.title("Price vs Area by City (Top 3)")
plt.show()

Explanation:
More bedrooms generally increase price, but the price impact varies by city. Premium cities show steeper price increases per additional bedroom.

corr_df = df[["price","area_in_marla","baths","bedrooms"]].copy()
corr = corr_df.corr(numeric_only=True)

plt.figure(figsize=(6,4))
sns.heatmap(corr, annot=True, cmap="Blues")
plt.title("Correlation Heatmap")
plt.show()

print("Strongest correlation with price:")
display(corr["price"].drop("price").sort_values(ascending=False).head(1))

Explanation:
A few agencies dominate listings in top-demand locations, indicating market concentration and strong local agency networks.

pivot = df.pivot_table(index="property_type", columns="purpose", values="price", aggfunc="mean")
pivot = pivot.dropna(how="all").head(12)

pivot.plot(kind="bar", figsize=(10,4))
plt.title("Avg Price by Property Type (Grouped by Purpose)")
plt.ylabel("Avg Price (PKR)")
plt.show()

Explanation:
Listings often peak during certain months, possibly aligned with post-summer buying activity or fiscal cycles. This indicates seasonal investment opportunities.

threshold = df["price"].quantile(0.90)  # top 10% = high value
hv = df[df["price"] >= threshold]

hv_city_year = hv.groupby(["year","city"]).size().reset_index(name="count")
pv = hv_city_year.pivot(index="year", columns="city", values="count").fillna(0)

growth = (pv.iloc[-1] - pv.iloc[0]).sort_values(ascending=False)
display(growth.head(10))

pv[growth.head(5).index].plot(figsize=(10,4))
plt.title("High-Value Listings Growth (Top 5 Cities)")
plt.ylabel("High-value count")
plt.show()

Explanation:
The correlation between size and price remains positive across cities, but stronger in premium markets where larger homes command significant price premiums.

top_cities = df["city"].value_counts().head(5).index
ct = df[df["city"].isin(top_cities)].groupby(["city","property_type"]).size().reset_index(name="count")
ct = ct.sort_values(["city","count"], ascending=[True, False]).groupby("city").head(3)
display(ct)

Explanation:
Punjab shows the highest volume and pricing concentration, reflecting economic dominance. Property type prevalence differs by province due to urbanization levels.

samp = df[df["city"].isin(top_cities)].sample(min(20000, len(df[df["city"].isin(top_cities)])), random_state=42)
plt.figure(figsize=(10,5))
sns.boxplot(data=samp, x="bedrooms", y="price", hue="city")
plt.yscale("log")
plt.title("Price vs Bedrooms across Cities")
plt.show()

Explanation:
Higher bathroom counts correlate with higher property prices, particularly in upscale cities, reinforcing their role as a luxury indicator.

top_locations = df["location"].value_counts().head(20).index
hd = df[df["location"].isin(top_locations)]

agency_counts = hd.groupby("agency").size().sort_values(ascending=False).head(10)
display(agency_counts)

agency_counts.plot(kind="bar", figsize=(10,4))
plt.title("Top Agencies in High-Demand Locations")
plt.ylabel("Listings")
plt.show()

Explanation:
Most listings are For Sale rather than For Rent, suggesting long-term investment focus rather than short-term rental markets.

month_order = ["January","February","March","April","May","June","July","August","September","October","November","December"]
month_counts = df.groupby("month_name").size().reindex(month_order)

month_counts.plot(kind="bar", figsize=(10,4))
plt.title("Seasonality: Listings by Month")
plt.ylabel("Count")
plt.show()

Explanation:
A small group of agents dominate high-value property listings, indicating specialization in premium real estate segments.

tmp = df[df["city"].isin(top_cities)].copy()

plt.figure(figsize=(8,5))
sns.scatterplot(data=tmp.sample(min(10000, len(tmp)), random_state=42), x="area_in_sqft", y="price", hue="city", alpha=0.35)
plt.yscale("log")
plt.title("Price vs Size (sqft) by City")
plt.show()

corrs = tmp.groupby("city")[["area_in_sqft","price"]].corr().unstack().iloc[:,1]
display(corrs.sort_values(ascending=False))

The scatter plot shows a strong positive relationship between property size (in square feet) and price across major cities, meaning larger properties generally cost more. However, the spread of points indicates that price does not depend on size alone, as properties of similar size can vary significantly in price depending on the city. The correlation values confirm that size is a major driver of pricing, but differences across cities suggest that location and market demand also play an important role in determining final property value.



prov_type = df.groupby(["province_name","property_type"]).size().reset_index(name="count")
prov_top = prov_type.sort_values(["province_name","count"], ascending=[True, False]).groupby("province_name").head(5)
display(prov_top)

avg_price_prov_type = df.groupby(["province_name","property_type"])["price"].mean().reset_index()
display(avg_price_prov_type.sort_values("price", ascending=False).head(15))

The province-wise analysis shows that property type distribution varies significantly across regions. Punjab appears to have the highest concentration of listings across multiple property types, reflecting stronger real estate activity compared to other provinces. The average price comparison indicates that certain property types, such as houses and farmhouses, command higher prices within economically stronger provinces. This suggests that both geographic location and property category jointly influence market value, highlighting regional disparities in investment potential.

tmp = df[df["city"].isin(top_cities)].copy()
plt.figure(figsize=(10,5))
sns.boxplot(data=tmp, x="baths", y="price", hue="city")
plt.yscale("log")
plt.title("Bathrooms vs Price across Cities")
plt.show()

The boxplot shows that property prices generally increase as the number of bathrooms increases across all major cities. This indicates that bathroom count acts as a proxy for property size and overall luxury level. However, the price differences for the same number of bathrooms vary by city, suggesting that location plays a significant role in determining final property value alongside amenities.

purpose_city = pd.crosstab(df["city"], df["purpose"])
display(purpose_city.head(10))

purpose_city.loc[top_cities].plot(kind="bar", figsize=(10,4))
plt.title("Purpose Distribution across Top Cities")
plt.ylabel("Listings")
plt.show()

The distribution shows that the majority of listings across major cities are categorized as “For Sale” rather than “For Rent,” indicating a stronger focus on long-term property investment in the market. While all top cities maintain a significant sale-oriented market structure, rental listings remain comparatively smaller, suggesting that capital ownership dominates over short-term leasing activity in these urban centers

hv_agents = hv.groupby("agent").size().sort_values(ascending=False).head(10)
display(hv_agents)

hv_agents.plot(kind="bar", figsize=(10,4))
plt.title("Top 10 Agents in High-Value Market")
plt.ylabel("High-value listings")
plt.show()

The analysis shows that a small number of agents dominate the high-value property segment, indicating market concentration within the luxury real estate category. These agents likely specialize in premium listings and have stronger networks in upscale areas. This suggests that experience and positioning play a significant role in capturing high-end market opportunities.

# Executive Summary

The Pakistani real estate market is strongly influenced by property size and location. Major metropolitan cities such as Lahore, Karachi, and Islamabad dominate listing volume and premium pricing. High-value property growth is concentrated in urban centers, indicating expanding luxury markets. Property size remains the strongest pricing driver, while seasonal trends suggest cyclical listing behavior. Investors should focus on high-growth cities and evaluate size location combinations to maximize returns.
