# streamlit_app.py
import pandas as pd
import numpy as np
import streamlit as st
import altair as alt

st.set_page_config(page_title="Sales Explorer", layout="wide")
st.title("📊 Sales Explorer")
st.write("Upload your own CSV or use the bundled sample to explore sales performance.")

@st.cache_data
def load_data(upload):
    if upload is None:
        return pd.read_csv("sales_data.csv", parse_dates=["date"])  # local sample
    else:
        return pd.read_csv(upload, parse_dates=["date"])  # user-provided

# Sidebar controls
with st.sidebar:
    st.header("Filters")
    use_sample = st.toggle("Use bundled sample data", value=True)
    uploaded = None if use_sample else st.file_uploader("Upload a CSV", type=["csv"])    
    df = load_data(uploaded if not use_sample else None)

    # Detect columns robustly
    date_col = "date" if "date" in df.columns else None

    regions = sorted(df["region"].dropna().unique()) if "region" in df.columns else []
    products = sorted(df["product"].dropna().unique()) if "product" in df.columns else []
    channels = sorted(df["channel"].dropna().unique()) if "channel" in df.columns else []

    region_sel = st.multiselect("Region", regions, default=regions)
    product_sel = st.multiselect("Product", products, default=products)
    channel_sel = st.multiselect("Channel", channels, default=channels)

    # Date range
    if date_col:
        min_d, max_d = df[date_col].min(), df[date_col].max()
        date_range = st.date_input("Date range", value=(min_d, max_d))
    else:
        date_range = None

# Apply filters
f = df.copy()
if "region" in f.columns and region_sel:
    f = f[f["region"].isin(region_sel)]
if "product" in f.columns and product_sel:
    f = f[f["product"].isin(product_sel)]
if "channel" in f.columns and channel_sel:
    f = f[f["channel"].isin(channel_sel)]
if date_range and "date" in f.columns:
    start, end = pd.to_datetime(date_range[0]), pd.to_datetime(date_range[1])
    f = f[(f["date"] >= start) & (f["date"] <= end)]

# Derived metrics
if set(["revenue","cost"]).issubset(f.columns) and "profit" not in f.columns:
    f["profit"] = f["revenue"] - f["cost"]

# KPI row
kpi_cols = st.columns(4)
with kpi_cols[0]:
    st.metric("Total Revenue", f"${f['revenue'].sum():,.0f}" if "revenue" in f.columns else "–")
with kpi_cols[1]:
    st.metric("Total Profit", f"${f['profit'].sum():,.0f}" if "profit" in f.columns else "–")
with kpi_cols[2]:
    st.metric("Units Sold", f["units_sold"].sum() if "units_sold" in f.columns else "–")
with kpi_cols[3]:
    st.metric("Avg. CSAT", round(f["customer_satisfaction"].mean(),2) if "customer_satisfaction" in f.columns else "–")

st.divider()

# Charts
left, right = st.columns(2)

if "date" in f.columns and "revenue" in f.columns:
    by_date = f.groupby("date", as_index=False)["revenue","profit"].sum()
    line = alt.Chart(by_date).mark_line(point=True).encode(
        x=alt.X("date:T", title="Date"),
        y=alt.Y("revenue:Q", title="Revenue"),
        tooltip=["date:T","revenue:Q","profit:Q"]
    ).properties(title="Revenue over time")
    prof = alt.Chart(by_date).mark_line(color="#2ca02c").encode(
        x="date:T", y=alt.Y("profit:Q", title="Profit")
    )
    left.altair_chart(line + prof, use_container_width=True)

if "region" in f.columns and "revenue" in f.columns:
    by_region = f.groupby("region", as_index=False)["revenue"].sum().sort_values("revenue", ascending=False)
    bar = alt.Chart(by_region).mark_bar().encode(
        x=alt.X("revenue:Q", title="Revenue"),
        y=alt.Y("region:N", sort='-x', title="Region"),
        tooltip=["region","revenue"]
    ).properties(title="Revenue by region")
    right.altair_chart(bar, use_container_width=True)

st.divider()

# Table
st.subheader("Detailed records")
st.dataframe(f, use_container_width=True)

# Download filtered data
csv = f.to_csv(index=False).encode('utf-8')
st.download_button("Download filtered CSV", csv, file_name="filtered_sales.csv", mime="text/csv")
