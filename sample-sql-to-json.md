__SQL Query__

> LEFT OUTER JOIN lpfg_wrk.vendors vendor ON (regexp_replace(trim(tablename.VENDOR_no),"^0*","")=regexp_replace(trim(vendor.lifnr),"^0*","") AND tablename.source_id=vendor.source_id) 

__Equivalent JSON__

```json
"transformations": [
    {
      "name": "vendor",
      "type": "enrichment",
      "source": "vendor",
      "priority": 1,
      "cache": false,
      "conditions": [
        {
          "condition": "renameallcolumns",
          "aggrcondition": ”vendor_"
        },
        {
          "condition": ”replacecolumns",
          "aggrcondition": "vendors_ lifnr :regexp_replace(trim(vendor_lifnr),\"^0*\",\”\")"
        }
      ]
    },
    {
      "name": ”tablename",
      "type": "enrichment",
      "source": ”tablename",
      "priority": 2,
      "cache": false,
      "conditions": [
        {
          "condition": "renameallcolumns",
          "aggrcondition": ”tablename_"
        },
        {
          "condition": ”replacecolumns",
          "aggrcondition": " tablename_VENDOR_no :regexp_replace(trim(tablename_VENDOR_no),\"^0*\",\”\")
        }
      ]
    }
     ```
  
__SQL Query__
  
> LEFT OUTER JOIN lpfg_wrk.vendors vendor on tablename_VENDOR_no=vendor_lifnr and tablename_source_id=vendor_source_id ) 

__Equivalent JSON__
 
```json
{
      "name": ”tablename",
      "type": "join",
      "source": ”tablename,vendor",
      "priority": 3,
      "cache": false,
      "conditions": [
        {
          "joinType": "left_outer",
          "leftcolumn": "tablename_VENDOR_no, tablename_source_id ",
          "condition": "equal",
          "rightcolumn": "vendor_lifnr,vendor_source_id",
          "dropcolumn": ""
        }
      ]
    }
```

__Now do a left outer join and update tablename to have those joined columns. Do not drop any columns. Nth column is matched with nth column__

> LEFT OUTER JOIN lpfg_stg.EXCHANGE_RATES  ER_ACT ON (TRIM(ER_ACT.CURRENCY_FROM) = TRIM(FCUR) AND TRIM(ER_ACT.CURRENCY_TO) = 'EUR’ AND ER_ACT.VALID_FROM_DATE = tablename.FROM_DATE AND TRIM(ER_ACT.EXRT_TYPE) = 'M')

__Equivalent JSON__

```json
{
      "name": "ER_ACT",
      "type": "filter",
      "source": "EXCHANGE_RATES",
      "priority": 4,
      "cache": false,
      "conditions": [
        {
          "condition": "Expression",
          "value": ["constant",”TRIM(ER_ACT.CURRENCY_TO) = 'EUR’ AND TRIM(ER_ACT.EXRT_TYPE) = 'M')"],
          "datatype": "String"
        }
}
```
__It has combinations of filter conditions and join conditions. So first take filter condition then join__

__SQL Query__

> New SQL -- LEFT OUTER JOIN  ER_ACT ON (TRIM(ER_ACT.CURRENCY_FROM) = TRIM(FCUR) AND ER_ACT.VALID_FROM_DATE = tablename.FROM_DATE

__Equivalent JSON__

```json
{
      "name": ”tablename",
      "type": "join",
      "source": ”tablename,ER_ACT",
      "priority": 5,
      "cache": false,
      "conditions": [
        {
          "joinType": "left_outer",
          "leftcolumn": "tablename_FCUR,tablename_FROM_DATE ",
          "condition": "equal",
          "rightcolumn": "ER_ACT_CURRENCY_FROM,ER_ACT_VALID_FROM_DATE",
          "dropcolumn": ""
        }
      ]
    }
```

__SQL Query__

> select distinct INVOICECOUNT , tablename.SOURCE_ID ,tablename.SOURCE_REGION ,POSTING_YEAR .... cast(tablename.CONVERSION_FACTOR as double),'EUR’,  …….

__Equivalent JSON__

```json
{
      "name": ”tablename-simple",
      "type": "filter",
      "source": ”tablename",
      "priority": 3,
      "cache": false,
      "conditions": [
        {
          "condition": "DROPDUPLICATES",
          "value": ["constant",”tablename_INVOICECOUNTtablename"],
          "datatype": "String"
        },
        {
          "condition": "selectexpr",
          "value": ["constant” “tablename_INVOICECOUNT” , “tablename_SOURCE_ID” “tablename_SOURCE_REGION”,”POSTING_YEAR”, cast(tablename.CONVERSION_FACTOR as double),'EUR’,],
          "datatype": "String"
        }
      ]
    }
```

- One of easiest and quickest way is take the select block and put into selectExpr block. However it might have 
- Performance issues as it may need many shuffling inside one dataframe.
- Also if select block has non standard functions ( ANSI SQL)  or UDFs it will not work.  Those columns should be treated separately.
- Other option is take additive select columns together and conditional columns ( case, if etc) together

__SQL Query__

> case when (STOCKING_UOM <> PURCHASING_UOM  and purchase_uom_disp.conversion_factor is not null) then ((RECEIPT_QUANTITY/cast(tablename.CONVERSION_FACTOR as double))*(cast(purchase_uom_disp.conversion_factor as double)))
>	when ((STOCKING_UOM = PURCHASING_UOM  and purchase_uom_disp.conversion_factor is not null) AND PURCHASING_UOM <> purchase_uom_disp.uom_display and tablename.source_id=purchase_uom_disp.source_id) then 
>		(RECEIPT_QUANTITY*(cast(purchase_uom_disp.conversion_factor as double))) else RECEIPT_QUANTITY END as RECEIPT_QUANTITY_REPORTUOM, 

__Equivalent JSON__

```json 
{
      "name": ”tablename",
      "type": "enrichment",
      "source": ”tablename",
      "priority": 6,
      "cache": false,
      "conditions": [
        {
          "condition": "addcolumns",
          "aggrcondition": "RECEIPT_QUANTITY_REPORTUOM : case when (STOCKING_UOM <> PURCHASING_UOM  and purchase_uom_disp_conversion_factor is not null) then ((RECEIPT_QUANTITY/cast(tablename_CONVERSION_FACTOR as double))*(cast(purchase_uom_disp.conversion_factor as double))) when ((STOCKING_UOM = PURCHASING_UOM  and purchase_uom_disp.conversion_factor is not null) AND PURCHASING_UOM <> purchase_uom_disp.uom_display and tablename.source_id=purchase_uom_disp.source_id) then 
(RECEIPT_QUANTITY*(cast(purchase_uom_disp.conversion_factor as double))) else RECEIPT_QUANTITY END “
        }
Or can write you own condition using format
       ]
    }
```

__SQL Query__

> case when (STOCKING_UOM <> PURCHASING_UOM  and purchase_uom_disp.conversion_factor is not null) then ((RECEIPT_QUANTITY/cast(tablename.CONVERSION_FACTOR as double))*(cast(purchase_uom_disp.conversion_factor as double)))
>	when ((STOCKING_UOM = PURCHASING_UOM  and purchase_uom_disp.conversion_factor is not null) AND PURCHASING_UOM <> purchase_uom_disp.uom_display and tablename.source_id=purchase_uom_disp.source_id) then 
>		(RECEIPT_QUANTITY*(cast(purchase_uom_disp.conversion_factor as double))) else RECEIPT_QUANTITY END as RECEIPT_QUANTITY_REPORTUOM, 

__Equivalent JSON__

... Or can write you own condition using  format ( Proprietary)

```json
    {
      "condition": "conditionalcolumn",
      "aggrcondition": "RECEIPT_QUANTITY_REPORTUOM : IF (STOCKING_UOM <> PURCHASING_UOM) THEN ((RECEIPT_QUANTITY/cast(tablename_CONVERSION_FACTOR as double))*(cast(purchase_uom_disp.conversion_factor as double))) ELSEIF (STOCKING_UOM = PURCHASING_UOM ) THEN (RECEIPT_QUANTITY*(cast(purchase_uom_disp.conversion_factor as double))) OTHERWISE RECEIPT_QUANTITY "
    },
--- now() as run_date,   System functions
    {
      "condition": "addcolumns",
      "aggrcondition": " run_date :now()"
    }
    ]
    }
```