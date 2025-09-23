# Bank Marketing Campaign Excel Project

# Overview

# Executive Summary

# Key Questions

# Tools and Technologies

# Roadmap

## 1. Data cleaning Pipeline

    1.1. Pandas (Python): full dates recovery
    1.2. Power Query (Excel): data transform and cleaning

## 2. Data Model

    2.1. Power Pivot (Excel): relational model
    2.2. DAX (Excel): essential calculations

## 3. Data Analysis

    3.1. Conditions of the Campaign (contact method, time etc)
    3.2. Previous Experience with customers
    3.3. Customers Analysis
    3.4. Key Campaign Performance Metrics

## 4. Dashboard

# 1. Data cleaning Pipeline

    1.1. Pandas (Python): full dates recovery
    1.2. Power Query (Excel): data transform and cleaning

## 1.1. Pandas (Python): full dates recovery

It was discovered that entries in dataset are in order, it means knowing `day`, `month` and the fact compaign has started in 2008 (from the description) it's possible to extract **full dates**. What is **extremely helpfull** in analysis.

As the result, dataset acquired **two new columnms** (`ContactDate` and `Weekday`) and nothing else were touched, cleaned or transformed intentionally: to leave those tasks purely to **Power Query**. Even final dataset was exported as **.csv**.

[`Pandas full dates extraction`](python/bank_marketing_clean.ipynb)

## 1.2. Power Query (Excel): data transform and cleaning

