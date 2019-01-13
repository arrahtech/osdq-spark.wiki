## Overview
This document will give an overall understanding of Data Quality and Data Preparation methods.

Important Classes and Methods

`DataFrameProperty`: This class is a pseudo bean class for getting and setting
attributes and context.

`DataQualityUtil`: This class has features for creating Linear Regression model for
Null value replacement. User can pass intercept and weight to replaceNull
methods to use it. This class has other methods for replacing Null values for
categorical fields with default values. Almost all the methods in this class takes

`DataFrameProptery` as input and return a DataFrame. ‘showDataHole’ is a method
which takes epoch time and does diff with previous value. If there is any hole in
data (time series data) it should be displayed as line chart.
It also has additional methods for doing multilinear regression and dropping Null
and duplicate values and replacing null with random values. Input and Output is
same is DataQualityUtil.

`DataPreparationUtil`: This class has primarily methods for normalization like
zscore, 0-1 normalizing, ratio or subtraction based normalization. It also has
saving DataFrames options which is not needed now, as it is supported by
framework itself. This class also has method ‘repalceValue’ which takes key value
pair in hash table and replaces key with value.
FuzzyJoin: This class uses cosine similarity methods to find distance and replace
the value with standard values.

## Transformation Rules Validation:

__Normalization__

a) ZScore –
Functional input - mean and std dev
Return type : dataframe

b) ZeroScore –
Functional input - min and max
Return type : dataframe
c) RatioScore –
Functional input – ratio number
Return type : dataframe

d.) Subtraction Score –
Functional input – Subtraction number
Return type : dataframe

__Replacement__

a) Replacement with key-value pairs –
Functional input – hashtable and columns type
Return type : dataframe

b) Replacement Null with default value –
Functional input – value
Return type : dataframe

c) Replacement using regression value –
Functional input – No of iterations
Return type : dataframe

__Remove__

a) Removing Null Rows –
Functional input – all or any
Return type : dataframe

b) Removing Duplicate Rows –
Functional input – all or any
Return type : dataframe

__Profiling__

Functional input – DataFrame
Return type: Hashtable&lt;Colname,Hashtatable&lt;Key,Value&gt;&gt;
Keys – “count”,”unique”,”nullcount”,”pattern”,”min”,”max”
Below that top x duplicate values will be shown.
Return type :data frame ( value, count)