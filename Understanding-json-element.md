There are 4 major blocks - sparkconfig, datasources, transformations and outputs.

__sparjconfig__

sparkconfig is optional and it takes the spark parameter. If this block is not there it will take parameter from spark-submit.

```json
"sparkconfig": 
    {
        "appname": "TransformRunner",
        "master":"local[3]",
        "verbose":"true",
        "noexecutor":"3",
        "nocore":"3",
        "executormemory":"3G",
	    "confparam":"spark.speculation,false,spark.hadoop.mapreduce.map.speculative,false,spark.hadoop.mapreduce.reduce.speculative,false"
    }
```

__datasource__

datasources is must and and an array which takes input files or folder to load as dataframe. At present parquet,csv and text format are support. Multiple input files are loaded.

```json
"datasources": [
    {
        "name": "SampleData",
        "location":"/path/to/data.csv",
        "locationType": "static",
        "format": "csv",
        "selectedColumns": ["column1", "column2"]
    },
    {
        "name": "ORIG",
        "location":"/path/to/paqquet.csv",
        "locationType": "static",
        "format": "parquet",
        "selectedColumns": [] // empty means load all columns
    }
]
```

__transformations__

`transformations` is top level key which is array type. It also has “conditions” key which is array type. It takes a dataframe and apply transformation on it and save the output as another dataframe. If the name and source is same it will override the same dataframe.


```json
"transformations": [
    {
        "name": "SampleData", // name of dataframe after transformation
        "type": "sampling",  // which type of transformation is applied
        "source": "SampleData", // input dataframe
        "priority": 1, // first in data pipe line. priority should not be same
        "cache": false, // should the dataframe cached
        "conditions": [ // an array of conditions that needs to be appplied
            {
                "condition": "random", // do random sampling 
                "value": ["0.20"] // sample size 20%
            }
        ]
    }
]
```

Please refer to our [wiki](transformations) page for understanding `transformations` element in detail.

__outputs__

`outputs` saves the dataframe at given location. It is an array so multiple dataframes can be saved.

Following json snippet with save dataframe "UDFData-Filter-newCol" at location “/path/to/save/the/dataframe” inside directory BASE_TABLE in parquet format in append mode.

```json
"outputs": [
    {
      "name": "BASE_TABLE",
      "location": "/path/to/save/the/dataframe",
      "sources": ["UDFData-Filter-newCol"],
      "format": "parquet",
      "savemode": "append",
      "selectedColumns": []
    }
  ]
```

__Examples: complete json__

The files mentioned under `"location"` can be downloaded from [here](https://gist.github.com/arun-y/75fc6018145e4cff00073c1fd63796ad). Click at "Download ZIP" button to save it locally. 
Unzip the downloaded gist and update `"location"` field in below sample accordingly. 

value of "location" field accordingly.

```json
{
  "sparkconfig": 
    {
      "appname": "TransformRunner",
      "master":"local[8]",
      "verbose":"false",
      "noexecutor":"3",
      "nocore":"3",
      "executormemory":"3G",
      "confparam":"spark.speculation,false,spark.hadoop.mapreduce.map.speculative,false,spark.hadoop.mapreduce.reduce.speculative,false"
    },
  "datasources": [
    {
      "name": "mat",
      "location":"/path/to/material.csv",
      "locationType": "static",
      "format": "|",
      "selectedColumns": [],
      "header":"false"
    },
    {
      "name": "PPV",
      "location":"/path/to/ppv.csv",
      "locationType": "static",
      "format": "csv",
      "selectedColumns": [],
      "header":"false"
    },
    {
      "name": "PO",
      "location":"/path/to/po.txt",
      "locationType": "static",
      "format": "|",
      "selectedColumns": [],
      "header":"false"
    },
    {
      "name": "SSE",
      "location":"/path/to/sse.txt",
      "locationType": "static",
      "format": "|",
      "selectedColumns": [],
      "header":"false"
    },
    {
      "name": "ITCST",
      "location":"/path/to/stdcost.dat",
      "locationType": "static",
      "format": "|",
      "selectedColumns": [],
      "header":"false"
    },
    {
      "name": "VD",
      "location":"/path/to/vendor.txt",
      "locationType": "static",
      "format": "|",
      "selectedColumns": [],
      "header":"false"
    },
    {
      "name": "PO_SOURCING",
      "location":"path/to/po.txt",
      "locationType": "static",
      "format": "|",
      "selectedColumns": [],
      "header":"false"
    }
  ],
  "transformations": [
    {
      "name": "mat",
      "type": "filter",
      "source": "mat",
      "priority": 1,
      "cache": false,
      "conditions": [
        {
          "condition": "COLNAMEFROMFILE",
          "value": ["file","PPV_ReconcileMaterial.txt"],
          "datatype": "String"
        }
      ]
    },
    {
    "name": "PPV",
      "type": "filter",
      "source": "PPV",
      "priority": 2,
      "cache": false,
      "conditions": [
        {
          "condition": "COLNAMEFROMFILE",
          "value": ["file","PVC_OUTPUT.txt"],
          "datatype": "String"
        },
        {
          "condition": "expression",
          "value": ["constant","SUBSTRING(cast(period as string),1,4) >= '2015' "],
          "datatype": "Integer"
        }
        
      ]
    },
    {
    "name": "PO",
      "type": "filter",
      "source": "PO",
      "priority": 3,
      "cache": false,
      "conditions": [
        {
          "condition": "COLNAMEFROMFILE",
          "value": ["file","PO_VS_SSE_RECONCILE.txt"],
          "datatype": "String"
        }
      ]
    },
    {
      "name": "PO",
      "type": "aggregate",
      "source": "PO",
      "priority": 4,
      "cache": false,
      "conditions": [
        {
          "condition": "groupby",
          "value": ["region","PO_PLANT","po_number","po_material_number"],
          "aggrcondition": "min,sse_price,min,sse_currency,max,BPVOLUME,MAX,SOURCING_TYPE"
        }
      ]
    },
    {
      "name": "PPV",
      "type": "join",
      "source": "PPV,mat",
      "priority": 5,
      "cache": false,
      "conditions": [
        {
          "joinType": "inner",
          "leftcolumn": "plant,material",
          "condition": "equal",
          "rightcolumn": "env,MATNR",
          "dropcolumn": "",
          "onconflict":"PPV_,mat_"
        }
      ]
    },
    {
      "name": "PPV",
      "type": "enrichment",
      "source": "PPV",
      "priority": 6,
      "cache": false,
      "conditions": [
        {
          "condition": "addcolumns",
          "aggrcondition": "plantcode:substring(plant, 1, 2)"
        }
      ]
    },
    {
      "name": "PO",
      "type": "enrichment",
      "source": "PO",
      "priority": 7,
      "cache": false,
      "conditions": [
        {
          "condition": "addcolumns",
          "aggrcondition": "plantcode:substring(region, 1, 2)"
        }
      ]
    },
    {
      "name": "PPV",
      "type": "join",
      "source": "PPV,PO",
      "priority": 8,
      "cache": false,
      "conditions": [
        {
          "joinType": "left_outer",
          "leftcolumn": "plantcode,plant,material,ponumber",
          "condition": "equal",
          "rightcolumn": "plantcode,PO_PLANT,po_material_number,po_number",
          "dropcolumn": "",
          "onconflict":"PPV_,PO_"
        }
      ]
    },
    {
    "name": "SSE",
    "type": "filter",
    "source": "SSE",
    "priority": 9,
    "cache": false,
    "conditions": [
        {
          "condition": "COLNAMEFROMFILE",
          "value": ["file","sseheader.txt"],
          "datatype": "String"
        }
    ]
    },
    {
      "name": "SSE",
      "type": "query",
      "source": "SSE",
      "priority": 10,
      "cache": false,
      "conditions": [
        {
          "condition": "file,ssegroupbysql.txt",
          "sql": ""
        }
      ]
    },
    {
    "name": "ITCST",
      "type": "filter",
      "source": "ITCST",
      "priority": 11,
      "cache": false,
      "conditions": [
        {
          "condition": "COLNAMEFROMFILE",
          "value": ["file","STDCOST.txt"]
        },
        {
          "condition": "expression",
          "value": ["constant","MATERIAL_COST > 0 "]
        }
      ]
    },
    {
      "name": "PPV",
      "type": "join",
      "source": "PPV,ITCST",
      "priority": 12,
      "cache": false,
      "conditions": [
        {
          "joinType": "left_outer",
          "leftcolumn": "plant,material,period",
          "condition": "equal",
          "rightcolumn": "ITCST_env,MATNR,YEAR",
          "dropcolumn": "",
          "onconflict":"PPV_,ITCST_"
        }
      ]
    },
    {
      "name": "PPV",
      "type": "join",
      "source": "PPV,SSE",
      "priority": 13,
      "cache": false,
      "conditions": [
        {
          "joinType": "left_outer",
          "leftcolumn": "plant,material",
          "condition": "equal",
          "rightcolumn": "SOURCEPLANT,SOURCEMATERIALID",
          "dropcolumn": "",
          "onconflict":"PPV_,SSE_"
        }
      ]
    },
    {
    "name": "VD",
      "type": "filter",
      "source": "VD",
      "priority": 14,
      "cache": false,
      "conditions": [
        {
          "condition": "COLNAMEFROMFILE",
          "value": ["file","vendors.txt"]
        }
      ]
    },
    {
      "name": "PPV",
      "type": "join",
      "source": "PPV,VD",
      "priority": 15,
      "cache": false,
      "conditions": [
        {
          "joinType": "left_outer",
          "leftcolumn": "po_vendornumber,PPV_SOURCE_ID",
          "condition": "equal",
          "rightcolumn": "LIFNR,SOURCE_ID",
          "dropcolumn": "",
          "onconflict":"PPV_,VD_"
        }
      ]
    },
    {
    "name": "PO_SOURCING",
      "type": "filter",
      "source": "PO_SOURCING",
      "priority": 16,
      "cache": false,
      "conditions": [
        {
          "condition": "COLNAMEFROMFILE",
          "value": ["file","PO.txt"]
        }
      ]
    },
    {
      "name": "PO_SOURCING",
      "type": "query",
      "source": "PO_SOURCING",
      "priority": 17,
      "cache": false,
      "conditions": [
        {
          "condition": "file,selectsqlpo.txt",
          "sql": ""
        }
      ]
    },
    {
    "name": "PPV_output",
      "type": "filter",
      "source": "PPV",
      "priority": 18,
      "cache": false,
      "conditions": [
        {
          "condition": "selectexpr",
          "value": ["file","selectexprfile_ppvreconcile.txt"],
          "datatype": "String"
        }
      ]
    }
  ],
  "outputs": [
    {
      "name": "PPV",
      "location": "/Users/vsingh007c/Downloads/",
      "sources": ["PPV"],
      "format": "parquet",
      "savemode": "overwrite",
      "selectedColumns": []
    }
  ]
}
```