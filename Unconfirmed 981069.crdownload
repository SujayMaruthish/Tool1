import pandas as pd
import numpy as np
import streamlit as st
import altair as alt
from datetime import datetime, timedelta

st.set_page_config(page_title="Sales Explorer", layout="wide")
st.title("Sales Explorer")
st.write("Upload a CSV file to visualize your data.")

# ---- Upload CSV ----
uploaded = st.file_uploader("Choose a CSV file", type=["csv"]) 

# Optional: Download sample CSV
with st.expander("No file yet? Download a sample CSV"):
    def generate_sample_data(seed: int = 42, rows: int = 120) -> pd.DataFrame:
        rng = np.random.default_rng(seed)
        start_date = datetime(2025, 1, 1)
        dates = [start_date + timedelta(days=int(x)) for x in rng.integers(0, 365, size=rows)]
        regions = rng.choice(["Nordics", "EMEA", "Americas", "APAC"], size=rows)
        products = rng.choice(["Alpha", "Beta", "Gamma", "Delta"], size=rows)
        units = rng.integers(1, 500, size=rows)
        unit_price = rng.choice([9.9, 19.0, 25.0, 49.0, 99.0], size=rows)
        cost_per_unit = unit_price * rng.uniform(0.4, 0.8, size=rows)
        revenue = units * unit_price
        cost = units * cost_per_unit
        profit = revenue - cost
        csat = np.clip(rng.normal(loc=4.2, scale=0.6, size=rows), 1.0, 5.0)
        channels = rng.choice(["Online", "Retail", "Partner"], size=rows)

        country = []
        for r in regions:
            if r == "Nordics":
                country.append(rng.choice(["Sweden", "Norway", "Denmark", "Finland"]))
            elif r == "EMEA":
                country.append(rng.choice(["Germany", "France", "UK", "Spain"]))
            elif r == "Americas":
                country.append(rng.choice(["USA", "Canada", "Brazil", "Mexico"]))
            else:
                country.append(rng.choice(["Japan", "Australia", "India", "Singapore"]))

        df = pd.DataFrame({
            "date": pd.to_datetime(dates),
            "region": regions,
            "country": country,
            "channel": channels,
            "product": products,
            "units_sold": units,
            "unit_price": unit_price,
            "revenue": revenue.round(2),
            "cost": cost.round(2),
            "profit": profit.round(2),
            "customer_satisfaction": csat.round(2),
        }).sort_values("date")
        return df

    sample = generate_sample_data()
    st.download_button(
        "Download sample CSV",
        data=sample.to_csv(index=False).encode("utf-8"),
        file_name="sales_data.csv",
        mime="text/csv"
    )

# Stop until file is uploaded
if uploaded is None:
    st.info("Upload a CSV to proceed.")
    st.stop()

# ---- Load and validate ----
df = pd.read_csv(uploaded)
if "date" in df.columns:
    try:
        df["date"] = pd.to_datetime(df["date"])
    except Exception:
        pass

# ---- Filters ----
st.sidebar.header("Filters")
regions = sorted(df["region"].dropna().unique()) if "region" in df.columns else []
products = sorted(df["product"].dropna().unique()) if "product" in df.columns else []
channels = sorted(df["channel"].dropna().unique()) if "channel" in df.columns else []

region_sel = st.sidebar.multiselect("Region", regions, default=regions)
product_sel = st.sidebar.multiselect("Product", products, default=products)
channel_sel = st.sidebar.multiselect("Channel", channels, default=channels)

if "date" in df.columns:
    min_d, max_d = pd.to_datetime(df["date"].min()), pd.to_datetime(df["date"].max())
    date_range = st.sidebar.date_input("Date range", value=(min_d, max_d))
else:
    date_range = None

# Apply filters
f = df.copy()
if regions and region_sel:
    f = f[f["region"].isin(region_sel)]
if products and product_sel:
    f = f[f["product"].isin(product_sel)]
if channels and channel_sel:
    f = f[f["channel"].isin(channel_sel)]
if date_range and "date" in f.columns:
    start, end = pd.to_datetime(date_range[0]), pd.to_datetime(date_range[1])
    f = f[(f["date"] >= start) & (f["date"] <= end)]

# Ensure profit if possible
if "profit" not in f.columns and set(["revenue","cost"]).issubset(f.columns):
    f["profit"] = f["revenue"] - f["cost"]

# ---- KPIs ----
k1, k2, k3, k4 = st.columns(4)
with k1:
    st.metric("Total Revenue", f"${f['revenue'].sum():,.0f}" if "revenue" in f.columns else "–")
with k2:
    st.metric("Total Profit", f"${f['profit'].sum():,.0f}" if "profit" in f.columns else "–")
with k3:
    st.metric("Units Sold", int(f["units_sold"].sum()) if "units_sold" in f.columns else "–")
with k4:
    st.metric("Avg. CSAT", round(float(f["customer_satisfaction"].mean()), 2) if "customer_satisfaction" in f.columns else "–")

st.divider()

# ---- Charts ----
left, right = st.columns(2)
if "date" in f.columns and "revenue" in f.columns:
    agg_cols = [c for c in ["revenue","profit"] if c in f.columns]
    by_date = f.groupby("date", as_index=False)[agg_cols].sum()
    line = alt.Chart(by_date).mark_line(point=True).encode(
        x="date:T", y="revenue:Q",
        tooltip=[t for t in ["date:T","revenue:Q","profit:Q"] if t.split(":")[0] in by_date.columns]
    ).properties(title="Revenue over time")
    chart = line
    if "profit" in by_date.columns:
        prof = alt.Chart(by_date).mark_line(color="#2ca02c").encode(x="date:T", y="profit:Q")
        chart = line + prof
    left.altair_chart(chart, use_container_width=True)

if "region" in f.columns and "revenue" in f.columns:
    by_region = f.groupby("region", as_index=False)["revenue"].sum().sort_values("revenue", ascending=False)
    bar = alt.Chart(by_region).mark_bar().encode(
        x="revenue:Q", y=alt.Y("region:N", sort='-x'), tooltip=["region","revenue"]
    ).properties(title="Revenue by region")
    right.altair_chart(bar, use_container_width=True)

st.divider()
st.subheader("Detailed records")
st.dataframe(f, use_container_width=True)

csv_bytes = f.to_csv(index=False).encode("utf-8")
st.download_button("Download filtered CSV", data=csv_bytes, file_name="filtered_sales.csv", mime="text/csv")
